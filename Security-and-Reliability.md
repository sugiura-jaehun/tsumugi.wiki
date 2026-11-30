# セキュリティ・耐障害性・テスト戦略

家庭内利用のアプリであっても、家族のプライベートな写真・動画を長期保管する基盤として、プロダクション相当のセキュリティ・耐障害性・検証体制を組み込んでいます。

---

## 1. セキュリティ設計

| 領域 | 実装内容 | 対象ソース |
|---|---|---|
| **パスワード保護** | 16 バイトのランダムソルト + `scrypt`（64 バイト鍵導出）。検証時はハッシュ長チェックのうえ `timingSafeEqual` で定数時間比較。 | `hata/src/auth.ts` |
| **招待コード** | 紛らわしい文字（`0/O`, `1/I`）を除外した 32 文字から 8 文字生成（40 bit エントロピー、下位 5 bit 抽出で剰余バイアスなし）。DB には SHA-256 ハッシュのみ保存。 | `hata/src/auth.ts` |
| **並行登録の整合性** | `/v1/auth/register` を単一トランザクションで実行。`pg_advisory_xact_lock` で「最初の 1 人＝家族管理者」の競合を防ぎ、招待コードは `UPDATE ... WHERE used_at IS NULL AND expires_at > now() RETURNING` で原子的に消費して二重使用を防止。 | `hata/src/routes/auth.ts` |
| **認可とテナント境界** | 全認証 API で JWT 検証を実施し、メディア・カーソル・メンバー操作はすべて `family_id` でスコープ分離。管理者操作は `requireOwner` プリハンドラで統一。 | `hata/src/auth.ts`, `routes/family.ts`, `routes/media.ts` |
| **署名付きファイル URL** | `hata` が HMAC-SHA256 署名付き・15 分有効のダウンロードトークンを発行。`timingSafeEqual` で検証し、署名不正・期限切れ・ファイル不在はすべて 404 に統一して存在推測を防止。 | `hata/src/storage.ts`, `routes/files.ts` |
| **パストラバーサル防御** | `hata`・`weaver` の双方でキーのセグメント数、`..` / 絶対パス、許可カテゴリ、`resolve` 後のルートプレフィックスを検証。 | `hata/src/storage.ts`, `weaver/src/storage.rs` |
| **サイズ超過防御** | ストリーム書込中の `Transform` で受信バイト数を逐次計測し、宣言サイズを超えた瞬間に中断（413）＋一時ファイル削除。 | `hata/src/storage.ts` |
| **本番設定ガード** | `NODE_ENV=production` で開発用デフォルトの `JWT_SECRET` が設定されている場合は起動時に即座にエラー終了。 | `hata/src/config.ts` |
| **エラー境界** | `ZodError` を 400 Bad Request に変換し、想定外の 5xx はサーバーログのみへ記録してクライアントへ内部情報を露出しない。 | `hata/src/errors.ts` |

---

## 2. 耐障害性と運用設計

### PostgreSQL 永続キューとクラッシュ復旧
- `weaver` は `SELECT ... WHERE status = 'processing' AND conversion_next_at <= now() ORDER BY conversion_next_at FOR UPDATE SKIP LOCKED LIMIT 1` で行ロックを確保し、変換・ファイル配置・`ready` 更新までを同一トランザクションで保持します。
- 変換途中でプロセスが `SIGKILL` や電源断で落ちても、DB 接続切断によりトランザクションが自動ロールバックされ、行ロックが解放されます。再起動後は自動的に同じジョブを再処理するため、ジョブのロストが起きません（at-least-once）。

### アトミック配置（`.writing` → `fsync` → `rename`）
- `weaver` はコンテナ内の一時領域（`/tmp/weaver-{mediaId}`）で全成果物（閲覧用ファイル・サムネイル・Live Photo 動画）を生成し、**全変換が成功してから** `hata` の NFS フォルダへ `.writing` 一時ファイルとして書き出し、`sync_all()` 後に正式名へリネームします。
- 処理途中で失敗した場合は一時ファイルを削除し、DB も `ready` にしないため、壊れたファイルが配信されることはありません。

### ヘルスチェックと hard NFS ハング対策
- **Liveness (`/health`)** と **Readiness (`/ready`)** を分離しています。これにより `weaver` の起動が自身のハートビートに循環依存することを防ぎます。
- `/ready` は PostgreSQL・Redis・原本書込/同期/削除・変換先読取・`weaver` の 45 秒以内ハートビートの 5 項目を 2.5 秒タイムアウト付きで並列検査します。
- hard マウントされた NFS が停止した際にプローブが無限増殖しないよう、`hata` 側は single-flight（進行中 Promise の再利用）、`weaver` 側は逐次 `await` で検査を実行します。

### 暴走防止・リソース制限
- `weaver` の外部コマンド（FFmpeg / ImageMagick）は `CONVERSION_TIMEOUT_SECONDS`（既定 1800 秒）と `kill_on_drop(true)` によりタイムアウト時に子プロセスを確実に終了します。
- 本番 Compose ではメモリ 2GiB・CPU 2・PID 256 上限に加え、ImageMagick のメモリ／ディスク／スレッド上限も個別に設定しています。

---

## 3. 3 層の自動テスト戦略

テストは実行速度と検証スコープに応じて 3 層に分け、本番データへ一切触れない独立環境で再現性高く実行できます。

```mermaid
flowchart TB
  L1["Layer 1: 高速ユニットテスト（ローカル 1 秒）<br/>hata: node --test (12 ケース)<br/>認証・暗号 / Byte Range / パス防御・署名 URL・サイズ制限"]
  L2["Layer 2: 変換パイプラインテスト（Docker test ターゲット）<br/>weaver: cargo test --locked (3 ケース)<br/>実 FFmpeg / ImageMagick / libheif で HEIC・PNG・JPEG・動画・Live Photo 検証"]
  L3["Layer 3: E2E 統合 & 障害復旧テスト（compose.test.yml）<br/>media.integration.mjs + recovery.sh<br/>アップロード → 変換 → 206/416 配信 → 署名改ざん拒否 → SIGKILL 強制終了からの全件復旧"]

  L1 --> L2 --> L3
```

### 実行コマンド一覧

```sh
# 1. 型チェックと hata 単体テスト（ローカルで即実行）
cd tsumugi
pnpm typecheck
pnpm test

# 2. weaver 変換テスト（Docker 内で本番同一の FFmpeg / ImageMagick / libheif を使用）
docker build --target test -t tsumugi-weaver-media-test ../weaver
docker run --rm tsumugi-weaver-media-test

# 3. E2E 統合テスト + 強制終了復旧テスト（使い捨てボリューム使用）
docker compose -p tsumugi-media-test -f compose.test.yml up -d --build postgres redis hata weaver fixtures
docker compose -p tsumugi-media-test -f compose.test.yml run --rm --build test
sh tests/recovery.sh
docker compose -p tsumugi-media-test -f compose.test.yml down -v
```
