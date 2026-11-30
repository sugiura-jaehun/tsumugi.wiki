# データの流れとメディア変換

このページでは、写真や動画がアップロードされてから変換され、家族の画面に表示・再生されるまでの動きを説明します。

---

## 1. アップロードから閲覧までの流れ

大きな動画ファイルを API にそのまま埋め込まず、**①事前登録 → ②ファイル本体送信 → ③完了確定** の 3 ステップに分けてアップロードします。

```mermaid
sequenceDiagram
  autonumber
  actor User as 家族
  participant ITO as ito（アプリ）
  participant HATA as hata（API）
  participant PG as PostgreSQL
  participant ORIG as 原本 SSD
  participant WEAVER as weaver（変換）
  participant DERIVED as 閲覧用ディスク

  User->>ITO: 写真・動画・Live Photo を選択
  ITO->>HATA: POST /v1/uploads（ファイル名・種別・サイズ）
  HATA->>PG: レコード作成（状態: uploading）
  HATA-->>ITO: mediaId と送信先 URL を返却

  ITO->>HATA: PUT /v1/uploads/:id/content（ファイル本体）
  HATA->>ORIG: 一時ファイルへ書込 → サイズ確認 → 正式名へ変更
  HATA-->>ITO: 204 No Content

  opt Live Photo の場合
    ITO->>HATA: PUT /v1/uploads/:id/paired-content（ペア動画）
    HATA->>ORIG: ペア動画を保存
    HATA-->>ITO: 204 No Content
  end

  ITO->>HATA: POST /v1/uploads/:id/complete
  HATA->>ORIG: 保存済みファイルのサイズを再確認
  HATA->>PG: 状態を processing（変換待ち）へ更新
  HATA-->>ITO: 204 No Content

  loop 1 秒ごとに変換待ちを確認
    WEAVER->>PG: 未処理 1 件をロックして取得
  end
  WEAVER->>ORIG: 原本を読み取り
  Note over WEAVER: 一時フォルダで画像・動画を変換
  WEAVER->>DERIVED: 全成果物を安全に配置
  WEAVER->>PG: 状態を ready に更新して確定

  ITO->>HATA: GET /v1/media（一覧取得）
  HATA-->>ITO: ready の項目だけ 15 分有効の閲覧 URL を付与
  ITO->>HATA: GET /v1/files?token=...（動画シーク時は範囲指定）
  HATA->>DERIVED: 必要な範囲だけ読み出し
  HATA-->>ITO: 画像 / 動画データを返却
```

---

## 2. メディアの状態変化

1 件ごとの進み具合は DB の `status`（4 状態）で管理します。  
`hata` は **`ready` になったデータにだけ閲覧用 URL を発行する**ため、変換中の不完全なファイルや失敗時の途中ファイルがアプリに見えることはありません。

```mermaid
stateDiagram-v2
  [*] --> uploading: アップロード開始
  uploading --> processing: 送信完了（原本サイズ一致）
  processing --> ready: 全ファイルの変換・配置が完了
  processing --> processing: 失敗 1〜2 回目（5 秒後に再試行）
  processing --> processing: ワーカー強制終了（再起動後に自動で再処理）
  processing --> failed: 3 回連続で失敗
  ready --> processing: 管理コマンドで再変換を実行
  failed --> processing: 原因解消後に再変換を実行
```

---

## 3. 変換ルール（`weaver`）

スマホの機種による形式の違い（iPhone の HEIC や大きな 4K 動画など）を吸収し、どの端末からでもすぐ見られる形式へ揃えます。原本ファイルは一切変更しません。

| 元の種類 | 閲覧用ファイル | サムネイル | 変換時のポイント |
|---|---|---|---|
| **写真**<br/>(HEIC / JPEG / PNG / WebP) | 長辺 最大 2560px の JPEG（品質 85） | 長辺 最大 640px の JPEG（品質 80） | 縦横の向きを自動補正し、色空間を sRGB に統一。透過部分は白背景にし、不要なメタデータを削除。アニメーション画像は先頭フレームを使用。 |
| **動画** | H.264 / AAC の MP4 | 先頭フレームの JPEG（640×640 以内） | 幅・高さを偶数に調整（再生互換性のため）。MP4 の再生情報を先頭へ寄せる設定（`+faststart`）を付け、途中からのシーク再生を速くする。 |
| **Live Photo** | 静止画 JPEG ＋ ペア動画 MP4 | 静止画から作成した JPEG | 静止画とペア動画の両方が成功したときだけ公開。アプリ側では Apple 固有形式に依存せず、写真と動画をボタンで切り替えて見られるようにしている。 |

---

## 4. 一覧表示と動画再生を快適にする仕組み

### カーソル方式のページネーション（無限スクロール）
- 「何ページ目」と件数で飛ばす方式ではなく、**最後に表示した項目の作成日時と ID** を基準に次を取得します。
- 複合インデックス `(family_id, created_at DESC, id DESC)` を使うため、写真が増えても読み込みが遅くなりにくく、スクロール中に新しい写真が追加されても表示がズレません。
- アプリ側では、変換待ち（`processing`）の写真がある間だけ 3 秒ごとにその項目だけを再確認し、変換が終わった瞬間に画面へ反映します。

### 動画の部分読み込み（HTTP Byte Range 配信）
- 動画プレーヤーが「途中から再生したい」と範囲指定（`Range` ヘッダ）を送ってきた場合、必要なバイト範囲だけを `206 Partial Content` で返します。
- 範囲外のリクエストには `416 Range Not Satisfiable` を返し、複数範囲の指定など対応外の形式は安全にファイル全体を返します。
