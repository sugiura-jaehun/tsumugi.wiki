# Tsumugi（つむぎ）プロジェクト Wiki

**Tsumugi** は、家庭内ネットワーク（LAN）限定で家族の写真・動画・Live Photo を安全に共有するためのセルフホスト型メディア共有システムです。  
端末の原本ファイルは無劣化のまま保存し、バックグラウンドワーカーで軽量な閲覧用ファイルとサムネイルを自動生成することで、**「原本の保全」と「軽快な閲覧体験」**を両立しています。

---

## システム全体像

「紡ぎ」をテーマに 3 つのアプリケーションで構成し、密に連携するフロントエンド・API はモノレポ（`tsumugi`）、独立稼働する Rust ワーカーは別リポジトリ（`weaver`）とする**ハイブリッド構成**を採用しています。

```mermaid
flowchart LR
  subgraph Client["家族の端末（家庭内 Wi-Fi）"]
    ITO["ito<br/>Expo / React Native<br/>Web・iOS・Android"]
  end

  subgraph Debian["Debian 13 サーバー（hata 側）"]
    NGINX["Nginx<br/>リバースプロキシ"]
    HATA["hata<br/>Fastify API<br/>127.0.0.1:3000"]
    PG[("PostgreSQL 17<br/>ユーザー・メディア・永続キュー")]
    REDIS[("Redis 7.4<br/>疎通監視")]
    DERIVED[("ローカルディスク<br/>変換済み JPEG / MP4・サムネイル")]
  end

  subgraph Mac["macOS + Docker Desktop（weaver 側）"]
    WEAVER["weaver<br/>Rust / FFmpeg / ImageMagick"]
    SSD[("外付け SSD<br/>原本・Live Photo 原動画")]
  end

  ITO -->|"HTTPS / HTTP<br/>JWT 認証・署名 URL"| NGINX
  NGINX --> HATA
  HATA --> PG
  HATA --> REDIS
  HATA -->|"原本書込（NFSv3）"| SSD
  HATA -.->|"変換済み読取（RO）"| DERIVED
  WEAVER -->|"FOR UPDATE SKIP LOCKED<br/>ジョブ取得・生存報告"| PG
  WEAVER -.->|"原本読取（RO）"| SSD
  WEAVER -->|"変換済み書込（NFSv4）<br/>.writing → fsync → rename"| DERIVED
```

---

## 技術スタックと選定理由

| コンポーネント | リポジトリ | 主な技術 | 選定理由 |
|---|---|---|---|
| **ito**（糸） | `tsumugi/apps/ito` | Expo / React Native, TypeScript, FlashList, expo-image, expo-video | iOS・Android・Web を単一コードベースで提供。大量メディアを滑らかに表示するため `FlashList` と `expo-image` を採用し、重い動画変換はクライアントに持たせない。 |
| **hata**（機） | `tsumugi/apps/hata` | Node.js 24, Fastify 5, TypeScript, Zod 4, `postgres` | ストリーミング PUT アップロード・HTTP Byte Range 配信・型安全なスキーマ検証を軽量に実装。 |
| **contracts** | `tsumugi/packages/contracts` | TypeScript 型宣言（`.d.ts`） | `hata` と `ito` で API 契約型を単一ソース化し、ビルド出力やランタイム依存を増やさずに型不整合を検出。 |
| **weaver**（織り手） | `weaver` | Rust (Edition 2024), Tokio, SQLx, FFmpeg, ImageMagick / libheif | CPU 負荷の高いメディア変換と長時間稼働の安全性を重視。`kill_on_drop` によるタイムアウト制御と明確なエラーハンドリングを実現。 |
| **インフラ・永続化** | 両リポジトリ | PostgreSQL 17, Nginx, NFSv3 / NFSv4, Docker Compose | DB テーブル自体を永続キューにすることで、別キュー基盤の障害やプロセス強制終了でもジョブを失わない構成に統一。 |

---

## この Wiki の歩き方（技術面接向け）

本プロジェクトの設計意図・品質担保・AI 活用プロセスを、以下の 4 ページに整理しています。

1. **[システム構成とストレージ分離（Architecture）](Architecture)**  
   ハイブリッドリポジトリの狙い、Mac SSD（原本）と Debian ディスク（変換済み）を逆方向 NFS で分離した設計判断、ディレクトリ構成。
2. **[データ・メディア処理フロー（Data-and-Media-Flow）](Data-and-Media-Flow)**  
   3 段階アップロード、状態遷移、`FOR UPDATE SKIP LOCKED` による変換パイプライン、HTTP Range 配信、カーソルページネーション。
3. **[セキュリティ・耐障害性・テスト戦略（Security-and-Reliability）](Security-and-Reliability)**  
   認証・認可・並行登録のレース対策、パストラバーサル防御、アトミック配置、単体テスト＋Docker E2E＋SIGKILL 復旧テスト。
4. **[AI 駆動開発と人間によるレビュー観点（AI-Driven-Development）](AI-Driven-Development)**  
   AI を活用して開発するうえで意識した設計制約、人間が責任を持つ確認領域、実コードに基づくレビュー観点と改善実例。
