# Tsumugi（つむぎ）プロジェクト Wiki

**Tsumugi** は、家庭内の Wi-Fi だけで家族の写真・動画・Live Photo を共有できる自前運用のアルバムシステムです。  
スマホで撮った元のファイルは画質を落とさず保存しつつ、普段の閲覧用に軽い画像・動画を裏側で自動作成することで、**「思い出の原本を守ること」と「サクサク見られる使いやすさ」**を両立しています。

---

## 全体構成図

「紡ぎ」をテーマにした 3 つのアプリを、2 台のマシン（Debian 13 と macOS）に分けて動かしています。

```mermaid
flowchart LR
  subgraph Client["家族のスマホ・PC（家庭内 Wi-Fi）"]
    ITO["ito（糸）<br/>アプリ画面<br/>Expo / React Native"]
  end

  subgraph Debian["Debian 13 サーバー"]
    NGINX["Nginx<br/>窓口（リバースプロキシ）"]
    HATA["hata（機）<br/>API サーバー<br/>Fastify / Node.js"]
    PG[("PostgreSQL 17<br/>ユーザー・写真情報・変換待ち一覧")]
    REDIS[("Redis 7.4<br/>稼働チェック用")]
    DERIVED[("ローカルディスク<br/>閲覧用の軽い画像・動画")]
  end

  subgraph Mac["macOS + Docker Desktop"]
    WEAVER["weaver（織り手）<br/>変換ワーカー<br/>Rust / FFmpeg / ImageMagick"]
    SSD[("外付け SSD<br/>無劣化の原本ファイル")]
  end

  ITO -->|"閲覧・アップロード"| NGINX
  NGINX --> HATA
  HATA --> PG
  HATA --> REDIS
  HATA -->|"原本を保存（NFS）"| SSD
  HATA -.->|"閲覧用を読み取り"| DERIVED
  WEAVER -->|"変換待ちを取得・結果更新"| PG
  WEAVER -.->|"原本を読み取り"| SSD
  WEAVER -->|"変換結果を保存（NFS）"| DERIVED
```

---

## 使っている技術と選んだ理由

| 役割 | 場所 | 主な技術 | 選んだ理由 |
|---|---|---|---|
| **ito**（アプリ） | `tsumugi/apps/ito` | Expo / React Native, TypeScript, FlashList | iOS・Android・Web を 1 つのコードで開発でき、大量の写真一覧も滑らかにスクロールできるため。 |
| **hata**（API） | `tsumugi/apps/hata` | Node.js 24, Fastify 5, TypeScript, Zod | 大きな動画ファイルもメモリを圧迫せずそのまま受け渡しでき、入力チェックを型安全に書けるため。 |
| **contracts**（共有型） | `tsumugi/packages/contracts` | TypeScript 型定義（`.d.ts`） | アプリと API のやり取りの型を 1 か所にまとめ、仕様のズレをビルド前に見つけるため。 |
| **weaver**（変換ワーカー） | `weaver` | Rust, Tokio, SQLx, FFmpeg, ImageMagick | 重い動画・HEIC 変換を安定して動かし続けやすく、タイムアウトやエラー処理を厳密に書けるため。 |
| **基盤** | 両リポジトリ | PostgreSQL 17, Nginx, NFS, Docker Compose | 家庭内サーバーでも構築・復旧がしやすく、DB 自体を変換待ちリストにすることで仕組みをシンプルに保てるため。 |

---

## 各ページの案内

内容が重複しないよう、テーマごとにページを分けています。

1. **[システム構成とファイル配置（Architecture）](Architecture)**  
   リポジトリの分け方、2 台のサーバー間のストレージ設計、フォルダ構成、ネットワークの守り方。
2. **[データの流れとメディア変換（Data-and-Media-Flow）](Data-and-Media-Flow)**  
   アップロードから変換・表示までの流れ、状態の変化、写真・動画・Live Photo の変換ルール、一覧取得と動画シークの仕組み。
3. **[セキュリティ・障害対策・テスト（Security-and-Reliability）](Security-and-Reliability)**  
   認証・権限・ファイル保護の対策、途中で止まっても壊れない仕組み、3 段階の自動テストと実行手順。
4. **[AI 活用と人間による設計・レビュー（AI-Driven-Development）](AI-Driven-Development)**  
   人間が担当したアーキテクチャ設計やフロント UI/UX 修正、AI の活かし方、ソースコード上で人間が確認しているレビュー観点。
