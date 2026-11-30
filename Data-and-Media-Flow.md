# データ・メディア処理フロー

本ページでは、端末からのアップロード開始から `weaver` による非同期変換、アプリでの閲覧・シーク再生・ダウンロードまでの一連のフローを解説します。

---

## 1. エンドツーエンド処理シーケンス

大容量ファイルを JSON API に載せず、**メタデータ登録 → ストリーム PUT → 完了確定** の 3 段階でアップロードします。変換ジョブの正本を PostgreSQL に置くことで、キュー専用の別基盤への二重書き込み問題を排除しています。

```mermaid
sequenceDiagram
  autonumber
  actor User as 家族メンバー
  participant ITO as ito (Expo)
  participant HATA as hata (Fastify)
  participant PG as PostgreSQL
  participant ORIG as 原本 SSD (NFS)
  participant WEAVER as weaver (Rust)
  participant DERIVED as 変換済み Disk

  User->>ITO: 写真 / 動画 / Live Photo を選択
  ITO->>HATA: POST /v1/uploads（メタデータ・byteSize）
  HATA->>PG: INSERT media (status = 'uploading')
  HATA-->>ITO: mediaId, uploadUrl (, pairedVideoUploadUrl)

  ITO->>HATA: PUT /v1/uploads/:id/content（バイナリストリーム）
  HATA->>ORIG: 一時ファイルへストリーム書込・サイズ検証 → rename
  HATA-->>ITO: 204 No Content

  opt Live Photo の場合
    ITO->>HATA: PUT /v1/uploads/:id/paired-content
    HATA->>ORIG: ペア動画を保存
    HATA-->>ITO: 204 No Content
  end

  ITO->>HATA: POST /v1/uploads/:id/complete
  HATA->>ORIG: 実ファイルサイズを stat で照合
  HATA->>PG: UPDATE media SET status = 'processing'
  HATA-->>ITO: 204 No Content

  loop 1 秒間隔ポーリング
    WEAVER->>PG: SELECT ... WHERE status='processing' FOR UPDATE SKIP LOCKED
  end
  WEAVER->>ORIG: 原本を読み取り専用で参照
  Note over WEAVER: /tmp/weaver-{id} で<br/>ImageMagick / FFmpeg 変換
  WEAVER->>DERIVED: .writing へコピー → fsync → rename（全成果物）
  WEAVER->>PG: UPDATE media SET status='ready', processed_key=... & COMMIT

  ITO->>HATA: GET /v1/media（カーソルベース一覧）
  HATA-->>ITO: MediaDto（ready のみ 15 分有効の署名 URL を付与）
  ITO->>HATA: GET /v1/files?token=...（Range: bytes=...）
  HATA->>DERIVED: 該当バイト範囲のみストリーム読込
  HATA-->>ITO: 206 Partial Content
```

---

## 2. メディア状態遷移とリトライ設計

DB の `media.status` は以下の 4 状態で厳密に管理されます。`hata` は **`ready` 以外のレコードに対して閲覧用 URL を一切発行しない**ため、変換途中のファイルや失敗時の途中成果物がクライアントへ露出することはありません。

```mermaid
stateDiagram-v2
  [*] --> uploading: POST /v1/uploads
  uploading --> processing: POST /v1/uploads/:id/complete<br/>（原本サイズ照合成功）
  processing --> ready: 全変換＋全ファイル配置成功<br/>（トランザクション COMMIT）
  processing --> processing: 変換エラー（試行 1〜2 回目）<br/>5 秒後に再試行予約
  processing --> processing: ワーカー強制終了（SIGKILL）<br/>行ロック自動解放 → 再起動後再処理
  processing --> failed: 変換エラー（3 回失敗到達）
  ready --> processing: 運用 CLI（reprocess.js --apply）
  failed --> processing: 原因解消後（reprocess.js --apply）
```

---

## 3. メディア変換仕様（`weaver`）

| 入力種別 | 閲覧用出力 | サムネイル | 主な変換オプション・狙い |
|---|---|---|---|
| **写真**<br/>(HEIC / JPEG / PNG / WebP) | 長辺最大 2560px JPEG（品質 85） | 長辺最大 640px JPEG（品質 80） | ImageMagick + libheif で HEIC をデコード。`-auto-orient` で EXIF 回転補正、sRGB 変換、透過部は白背景化、`-strip` で不要メタデータ除去。アニメーション画像は先頭フレーム `[0]` を抽出。 |
| **動画** | H.264 / AAC MP4 | 先頭フレーム JPEG（640×640 内） | `libx264` / `yuv420p` / `CRF 24` / `veryfast` / `AAC 128k`。偶数解像度補正（`trunc(iw/2)*2`）と **`-movflags +faststart`** により、動画再生・Range シーク開始を高速化。 |
| **Live Photo** | 閲覧用 JPEG ＋ ペア動画 MP4 (`*.live.mp4`) | 静止画から生成した JPEG | 静止画とペア動画の両方が成功した場合のみ公開。変換後は Apple 固有メタデータに依存せず、`ito` 側で写真／動画の切替表示に対応。 |

---

## 4. 一覧取得と配信の最適化

### カーソルベースページネーション
- `GET /v1/media?cursor=<uuid>&limit=20` はオフセット方式ではなく、`(created_at DESC, id DESC)` のタプル比較によるカーソル方式を採用しています。
- 複合インデックス `media_family_created_idx (family_id, created_at DESC, id DESC)` により、データ件数が増えても一定コストで次ページを取得でき、新規投稿による重複・抜け落ちを防ぎます。
- カーソルに指定された ID も必ず `family_id` で絞り込み、他家族のレコードをアンカーにできないよう保護しています。

### HTTP Byte Range 配信（`206 Partial Content` / `416`）
- 動画プレーヤーのシークや分割読み込みに対応するため、純粋関数 `parseByteRange` で単一バイトレンジ（`bytes=start-end` / `bytes=start-` / `bytes=-suffix`）を解析します。
- 範囲外・逆転レンジには RFC 9110 に沿って `416 Range Not Satisfiable` + `Content-Range: bytes */{size}` を返し、複数レンジや `If-Range` 付きリクエストは安全側として全体配信にフォールバックします。
