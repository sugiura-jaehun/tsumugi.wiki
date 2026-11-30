# システム構成とストレージ分離

本ページでは、2 つのリポジトリ構成、物理サーバー間のストレージ分離設計、および各アプリケーション内部のモジュール責務を説明します。

---

## 1. ハイブリッドリポジトリ構成

変更頻度と結合度の違いに応じて、**モノレポ**と**マルチレポ**を使い分けています。

- **`tsumugi`（モノレポ）**: API 契約を密に共有する `ito`（フロントエンド）、`hata`（API）、`packages/contracts`（共有型定義）を同一リポジトリで管理し、スキーマ変更を 1 回の変更で整合させます。
- **`weaver`（マルチレポ）**: Rust ツールチェーンと FFmpeg / ImageMagick に依存する変換ワーカーを独立リポジトリに分離し、ビルドサイクルや配備先（macOS）を明確に分けます。

```text
work/
├── tsumugi/                      # モノレポ（TypeScript / Node.js / Expo）
│   ├── packages/contracts/       # hata / ito 間で共有する API 契約型 (.d.ts)
│   ├── apps/hata/                # Fastify API サーバー
│   │   └── src/
│   │       ├── app.ts            # Fastify インスタンス構築・プラグイン登録
│   │       ├── server.ts         # 起動エントリポイント・グレースフルシャットダウン
│   │       ├── config.ts         # 環境変数バリデーション・本番 JWT ガード
│   │       ├── errors.ts         # ZodError / AppError 共通エラーハンドラ
│   │       ├── auth.ts           # scrypt・招待コード・JWT / owner 認可
│   │       ├── storage.ts        # 2 ルート管理・パストラバーサル防御・HMAC 署名 URL
│   │       ├── range.ts          # HTTP Byte Range ヘッダパーサ
│   │       ├── routes/           # ドメイン別 HTTP ルート (auth / family / uploads / media / files / health)
│   │       ├── db/               # DB 接続プール・冪等マイグレーション
│   │       └── reprocess.ts      # 既存メディア再変換メンテナンス CLI
│   ├── apps/ito/                 # Expo / React Native クライアント
│   │   └── src/
│   │       ├── components/       # AuthScreen / MediaCard / LivePhotoPreview / 家族管理 UI 等
│   │       ├── hooks/            # useMediaFeed（ページネーション・処理中ポーリング）
│   │       ├── services/         # API クライアント・端末 / Web ダウンロード
│   │       └── theme/            # デザイントークン（カラーパレット）
│   ├── deploy/nginx/             # Debian ホスト向け Nginx 設定例
│   ├── docs/                     # 配備手順・運用/復旧手順
│   └── tests/                    # Docker E2E 統合テスト・SIGKILL 復旧テスト
│
└── weaver/                       # マルチレポ（Rust / FFmpeg / ImageMagick）
    └── src/
        ├── main.rs               # エントリポイント・ジョブ処理ループ
        ├── config.rs             # 環境変数検証・原本/変換先ディレクトリ分離チェック
        ├── storage.rs            # パストラバーサル防御・キー生成・アトミック配置
        ├── transcode.rs          # MediaKind 型・画像/動画/Live Photo 変換パイプライン
        └── worker.rs             # PostgreSQL 永続キュー・再試行・生存監視
```

---

## 2. ストレージ分離と逆方向 NFS 構成

本番配備では、**「大容量の原本は Mac の外付け SSD に集約し、高頻度で配信される軽量ファイルは API サーバー（Debian 13）のローカルディスクから直接返す」**という分離設計を採用しています。

```mermaid
flowchart TB
  subgraph DebianHost["Debian 13（192.168.1.10）"]
    NGINX["ホスト Nginx :80 / :443"]
    HATA["hata コンテナ<br/>127.0.0.1:3000"]
    MNT_ORIG["/mnt/weaver-originals<br/>（Mac から NFSv3 マウント）"]
    LOCAL_DERIVED["/srv/tsumugi/derived<br/>（ローカルディスク / NFSv4 公開）"]
  end

  subgraph MacHost["macOS + Docker Desktop（192.168.1.20）"]
    SSD["/Volumes/WeaverSSD/tsumugi<br/>（外付け SSD / nfsd で NFSv3 公開）"]
    WEAVER["weaver コンテナ<br/>/storage (RO) / /derived (RW)"]
    NFS_VOL["Docker NFSv4 ボリューム<br/>（Linux VM が Debian を直接マウント）"]
  end

  NGINX --> HATA
  HATA -->|"/storage (RW)"| MNT_ORIG
  HATA -->|"/derived (RO)"| LOCAL_DERIVED
  MNT_ORIG -.->|"NFSv3 / TCP (hard)"| SSD
  WEAVER -->|"/storage (RO)"| SSD
  WEAVER -->|"/derived (RW)"| NFS_VOL
  NFS_VOL -.->|"NFSv4 / TCP (hard)"| LOCAL_DERIVED
```

### この設計を選んだ理由（トレードオフ）

| 観点 | 設計判断 | 狙い・効果 |
|---|---|---|
| **配信レイテンシ** | 変換済みの実体を `hata` 側ローカルディスクに配置 | 閲覧・サムネイル表示・動画シーク時に NFS 越しの読み取りを発生させない。 |
| **原本保護** | `weaver` からは原本を `read_only` でマウント、`hata` からは変換済みを `read_only` でマウント | 権限を最小限に絞り、誤って原本を上書き・削除する事故を OS / コンテナ層で防止。 |
| **空フォルダ誤書込の防止** | Mac は `-fspath` 指定、Debian は `mountpoint` / `RequiresMountsFor`、Docker は `create_host_path: false` と VM 直接 NFS マウント | SSD 未接続や NFS 断の際にローカルの空ディレクトリへ書き込んでしまう運用事故を防止。 |
| **起動時ディレクトリ分離検証** | `weaver` 起動時に `canonicalize(original_root) == canonicalize(derived_root)` を拒否 | 設定ミスによる原本・変換先の混在をフェイルファストで検知。 |

---

## 3. ディレクトリ・キー規約

論理キーは必ず `{familyId}/{category}/{fileName}` の 3 セグメント構造に統一し、カテゴリによって物理ルートを自動振り分けします。

```text
# 原本ルート（ORIGINAL_STORAGE_ROOT / Mac 外付け SSD）
{familyId}/
├── original/{mediaId}.{元拡張子}      # 写真・動画・Live Photo の静止画原本
└── live/{mediaId}.{元動画拡張子}      # Live Photo のペア動画原本

# 変換済みルート（DERIVED_STORAGE_ROOT / Debian ローカルディスク）
{familyId}/
├── processed/{mediaId}.jpg            # 閲覧用 JPEG（写真・Live Photo 静止画）
├── processed/{mediaId}.mp4            # 閲覧用 H.264/AAC MP4（動画）
├── processed/{mediaId}.live.mp4       # Live Photo の変換済み MP4
└── thumbnails/{mediaId}.jpg           # グリッド一覧用サムネイル
```

---

## 4. ネットワーク・公開境界

- **家庭内 LAN 限定**: 外部クラウドへ家族のメディアを出さない前提とし、NFS・PostgreSQL の公開範囲は LAN 内の対向ホスト IP のみに制限します。
- **リバースプロキシ集約**: `hata` は `127.0.0.1:3000` のみで待ち受け、Debian ホストの Nginx を唯一の公開口とします。
- **大容量ストリーム対応**: Nginx では `client_max_body_size 500m`、`proxy_request_buffering off`、`proxy_buffering off` を設定し、`hata` 側でもカスタム Content-Type パーサでリクエストボディをメモリ展開せずストリームのままディスクへ書き出します。
- **ログからの機密除外**: 署名付きファイル URL のクエリパラメータ（`?token=...`）がアクセスログに平文保存されないよう、Nginx の `access_log` を無効化しています。
