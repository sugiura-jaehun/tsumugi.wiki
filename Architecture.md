# システム構成とファイル配置

このページでは、リポジトリの構成・各モジュールの役割・2 台のサーバー間での保存先の分け方を説明します。

---

## 1. リポジトリとフォルダの分け方

一緒に変更することが多い部分と、独立して動かす部分を切り分けるため、**2 つのリポジトリ**に整理しています。

- **`tsumugi`（アプリ＋API のモノレポ）**: 画面（`ito`）、API（`hata`）、共通の型定義（`packages/contracts`）をまとめ、API の仕様変更を一度に整合させています。
- **`weaver`（変換ワーカー専用リポジトリ）**: Rust と FFmpeg / ImageMagick に依存するため別リポジトリに分け、ビルドや macOS への配置を独立させています。

```text
work/
├── tsumugi/                      # アプリ・API（TypeScript / Node.js / Expo）
│   ├── packages/contracts/       # アプリと API で共有する型定義 (.d.ts)
│   ├── apps/hata/                # Fastify API サーバー
│   │   └── src/
│   │       ├── app.ts            # サーバー設定・プラグイン登録
│   │       ├── server.ts         # 起動・安全な終了処理
│   │       ├── config.ts         # 環境変数の検証
│   │       ├── errors.ts         # 共通エラー処理
│   │       ├── auth.ts           # パスワード・招待コード・権限チェック
│   │       ├── storage.ts        # ファイル保存・署名 URL
│   │       ├── range.ts          # 動画シーク用の範囲指定解析
│   │       ├── routes/           # 機能別エンドポイント (auth / family / uploads / media / files / health)
│   │       ├── db/               # DB 接続・テーブル作成
│   │       └── reprocess.ts      # 既存データの再変換コマンド
│   ├── apps/ito/                 # Expo / React Native アプリ
│   │   └── src/
│   │       ├── components/       # 認証・家族管理・招待・カード・プレビュー・選択バー
│   │       ├── hooks/            # 一覧取得と変換待ちの自動更新
│   │       ├── services/         # API 通信・端末 / Web 保存
│   │       └── theme/            # 色の共通定義
│   ├── deploy/nginx/             # Debian 向け Nginx 設定例
│   ├── docs/                     # 配備手順・運用/復旧手順
│   └── tests/                    # Docker 統合テスト・強制終了復旧テスト
│
└── weaver/                       # 変換ワーカー（Rust）
    └── src/
        ├── main.rs               # 起動・メインループ
        ├── config.rs             # 環境変数と保存先フォルダの検証
        ├── storage.rs            # パス検証・安全なファイル配置
        ├── transcode.rs          # 写真・動画・Live Photo の変換処理
        └── worker.rs             # DB からの仕事取得・再試行・生存報告
```

---

## 2. 原本と閲覧用ファイルを別サーバーに分ける設計

写真や動画の原本はサイズが大きく増え続ける一方、アプリから何度も読み込まれるのは軽い閲覧用ファイルです。  
そこで、**「原本は Mac の外付け SSD に置き、閲覧用ファイルは API サーバー（Debian 13）の手元ディスクに置く」**構成にし、2 台の間を逆方向の NFS でつないでいます。

```mermaid
flowchart TB
  subgraph DebianHost["Debian 13（192.168.1.10）"]
    NGINX["ホスト Nginx :80 / :443"]
    HATA["hata コンテナ<br/>127.0.0.1:3000"]
    MNT_ORIG["/mnt/weaver-originals<br/>（Mac から NFSv3 で接続）"]
    LOCAL_DERIVED["/srv/tsumugi/derived<br/>（手元ディスク / Mac へ NFSv4 公開）"]
  end

  subgraph MacHost["macOS + Docker Desktop（192.168.1.20）"]
    SSD["/Volumes/WeaverSSD/tsumugi<br/>（外付け SSD / Debian へ NFSv3 公開）"]
    WEAVER["weaver コンテナ"]
    NFS_VOL["Docker NFSv4 ボリューム<br/>（Docker 内の Linux から直接接続）"]
  end

  NGINX --> HATA
  HATA -->|"書き込み可 (/storage)"| MNT_ORIG
  HATA -->|"読み取り専用 (/derived)"| LOCAL_DERIVED
  MNT_ORIG -.->|"NFSv3"| SSD
  WEAVER -->|"読み取り専用 (/storage)"| SSD
  WEAVER -->|"書き込み可 (/derived)"| NFS_VOL
  NFS_VOL -.->|"NFSv4"| LOCAL_DERIVED
```

### この配置にしたメリットと工夫

| 工夫 | 具体的な設定 | ねらい |
|---|---|---|
| **表示を速くする** | 閲覧用ファイルを `hata` 側のローカルディスクに保存 | サムネイル表示や動画再生のたびにネットワーク越し（NFS）で読み込まずに済む。 |
| **原本を壊さない** | `weaver` からは原本を読み取り専用でマウント、`hata` からは閲覧用を読み取り専用でマウント | 権限を必要最小限に絞り、プログラムミスで原本を上書き・削除する事故を防ぐ。 |
| **SSD 外れ・接続断での誤保存を防ぐ** | Mac の `-fspath` 指定、Debian のマウント確認、Docker の `create_host_path: false` | 外付け SSD が外れているのに空のローカルフォルダへ書き込んでしまう事故を防ぐ。 |
| **設定ミスを起動時に止める** | `weaver` 起動時に原本フォルダと出力先フォルダが同じでないか確認 | 原本と同じ場所へ変換結果を出力する設定ミスをすぐ検知する。 |

---

## 3. ファイルの保存ルール

ファイルパスはすべて `{家族ID}/{種類}/{ファイル名}` の 3 階層で統一しています。`種類` によって原本側か閲覧用側かが自動的に決まります。

```text
# 原本側（Mac 外付け SSD）
{familyId}/
├── original/{mediaId}.{元の拡張子}    # 写真・動画・Live Photo の静止画
└── live/{mediaId}.{元の動画拡張子}    # Live Photo のペア動画

# 閲覧用側（Debian ローカルディスク）
{familyId}/
├── processed/{mediaId}.jpg            # 閲覧用の写真（静止画）
├── processed/{mediaId}.mp4            # 閲覧用の動画
├── processed/{mediaId}.live.mp4       # Live Photo の閲覧用動画
└── thumbnails/{mediaId}.jpg           # 一覧用のサムネイル
```

---

## 4. 家庭内 LAN での公開ルール

- **外に公開しない前提**: 家族の写真が外部に漏れないよう、家庭内 Wi-Fi の中だけで使う前提です。DB や NFS も対向サーバーの IP だけに通信を絞ります。
- **窓口を Nginx に一本化**: `hata` は Debian の内部（`127.0.0.1:3000`）だけで待ち受け、外からのアクセスはすべてホストの Nginx 経由にします。
- **大きな動画でも詰まらない設定**: Nginx の事前バッファをオフにし、`hata` も受け取ったファイルをメモリに溜めず直接ディスクへ書き出します（上限 500MB）。
- **ログに閲覧トークンを残さない**: 署名付き URL のクエリ文字列がログに残らないよう、Nginx の通常アクセスログをオフにしています。
