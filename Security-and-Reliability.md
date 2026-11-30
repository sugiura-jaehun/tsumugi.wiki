# セキュリティ・障害対策・テスト

家族の大切な写真や動画を長く安心して預けられるよう、安全面・障害時の復旧・自動テストの 3 つを仕組みとして組み込んでいます。

---

## 1. セキュリティ対策

| 項目 | どう守っているか | 主な実装場所 |
|---|---|---|
| **パスワード管理** | ランダムなソルトを付けて `scrypt` でハッシュ化。照合時は長さチェックのうえで処理時間から推測されない比較（`timingSafeEqual`）を使用。 | `hata/src/auth.ts` |
| **使い捨て招待コード** | 見間違いやすい文字（`0/O`, `1/I`）を除いた 32 文字から 8 文字を生成し、DB にはハッシュ値のみ保存。期限切れ・使用済みは自動で拒否。 | `hata/src/auth.ts` |
| **同時登録でのズレ防止** | 新規登録を 1 つの DB トランザクションで実行。最初の 1 人（管理者）の判定は DB ロックで直列化し、招待コードは 1 本の `UPDATE ... RETURNING` で消費して同じコードの二重使用を防止。 | `hata/src/routes/auth.ts` |
| **家族ごとのアクセス分離** | ログイン済みか（JWT）に加え、すべてのデータ取得・カーソル指定・メンバー編集に `family_id` 条件を必須化。管理機能は管理者チェックを共通化。 | `hata/src/auth.ts`, `routes/family.ts`, `routes/media.ts` |
| **期限付きの閲覧 URL** | 画像・動画の URL には 15 分で切れる署名付きトークンを付与。改ざん・期限切れ・ファイル不在はすべて 404 に統一し、ファイルの有無を推測させない。 | `hata/src/storage.ts`, `routes/files.ts` |
| **不正パスのブロック** | `hata`・`weaver` の両方で `..` や絶対パス、許可外フォルダ名を拒否し、保存先フォルダの外へアクセスできないように制限。 | `hata/src/storage.ts`, `weaver/src/storage.rs` |
| **サイズ超過の途中遮断** | アップロード受信中にバイト数を数え、事前申告サイズを超えた瞬間に 413 エラーで中断し、書きかけの一時ファイルを自動削除。 | `hata/src/storage.ts` |
| **本番設定の安全装置** | 本番モードで開発用デフォルトの `JWT_SECRET` が使われていた場合は起動時にエラー終了。入力不備（`ZodError`）は 400 に変換し、500 エラーの詳細を外部へ出さない。 | `hata/src/config.ts`, `hata/src/errors.ts` |

---

## 2. 障害が起きても壊れない・復旧できる仕組み

### 変換待ちを DB に保存（プロセスが落ちても消えない）
- 変換待ちのリストを専用の別キューではなく PostgreSQL のテーブル自体で管理しています。
- `weaver` は `FOR UPDATE SKIP LOCKED` で 1 件を行ロックしたまま変換と配置を行い、最後まで成功した時点で確定（コミット）します。
- 変換の途中でワーカーが強制終了したり電源が落ちたりしても、ロックが自動解除されて元の「変換待ち」に戻るため、再起動後に自動でやり直されます。

### 書きかけファイルを公開しない安全な配置
- `weaver` はまずコンテナ内の一時フォルダで全ファイルの変換を終え、**すべて成功してから**出力先へ `.writing` という仮名で書き込みます。
- ディスクへの書き込み完了を保証（`sync_all`）したうえで正式なファイル名へリネームするため、ネットワーク越し（NFS）の途中で切れても壊れた画像が配信されません。

### 状態チェックとハング対策
- **生きているか（`/health`）** と **仕事をさばけるか（`/ready`）** を分けています。
- `/ready` は DB・Redis・原本の読み書き・閲覧用フォルダの読み取り・`weaver` の 45 秒以内の生存報告を 2.5 秒タイムアウト付きでまとめて確認します。
- NFS が応答不能になっても確認処理が無限に増えないよう、`hata` 側では実行中の検査を共有し、`weaver` 側では前の検査が終わってから次を動かす設計にしています。

### リソース暴走の防止
- 変換コマンドにはタイムアウト（既定 30 分）を付け、時間超過時は子プロセスごと確実に終了させます。
- 本番の `weaver` コンテナにはメモリ 2GB・CPU 2・プロセス数 256 の上限を設定し、ImageMagick 側にも個別のメモリ・ディスク上限を入れています。

---

## 3. 3 段階の自動テスト

変更のたびに素早く確認できるテストから、実物と同じ構成での結合テスト・強制終了テストまで 3 段階を用意しています。テストは独立した使い捨てボリュームを使うため、普段のデータには一切触れません。

```mermaid
flowchart TB
  L1["1. 高速な単体テスト（約 1 秒 / ローカル）<br/>hata: 12 件（node --test）<br/>パスワード・招待コード / 動画の範囲配信 / パス防御・署名 URL・サイズ制限"]
  L2["2. 実ツールでの変換テスト（Docker）<br/>weaver: 3 件（cargo test）<br/>実物の FFmpeg / ImageMagick で HEIC・PNG・JPEG・動画・Live Photo を変換検証"]
  L3["3. 全体の結合 & 強制終了復旧テスト（Docker Compose）<br/>アップロード → 変換 → 206/416 配信 → 署名改ざん拒否 → 処理中 SIGKILL からの全件復旧"]

  L1 --> L2 --> L3
```

### 実行コマンド

```sh
# 1. 型チェック + hata 単体テスト
cd tsumugi
pnpm typecheck
pnpm test

# 2. weaver 変換テスト
docker build --target test -t tsumugi-weaver-media-test ../weaver
docker run --rm tsumugi-weaver-media-test

# 3. 全体の結合テスト + ワーカー強制終了からの復旧テスト
docker compose -p tsumugi-media-test -f compose.test.yml up -d --build postgres redis hata weaver fixtures
docker compose -p tsumugi-media-test -f compose.test.yml run --rm --build test
sh tests/recovery.sh
docker compose -p tsumugi-media-test -f compose.test.yml down -v
```
