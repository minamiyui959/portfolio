# アプリ概要
Next.jsとSupabaseを用いた事務業務引き継ぎアプリです。

# サイトイメージ
![アプリ画像](https://github.com/minamiyui959/portfolio/blob/519619e1c3f673c473ccd88e5f1f4b88c3fd568d/docs/%E3%82%B5%E3%82%A4%E3%83%88%E3%82%A4%E3%83%A1%E3%83%BC%E3%82%B8.png?raw=true)

# サイトURL

[- https://github.com/minamiyui959/portfolio/tree/main](https://handoverapp-opal.vercel.app/dashboard)

# 使用技術
- フロントエンド：Next.js 15.3
- バックエンド：Next.js 15.3、Python 3.13.3（FastAPI0.115.12）
- データベース：Supabase
- デプロイ：Vercel
- バージョン管理：Git、GitHub
- テスト・デバッグ：DevTools（Chrome）
- CI/CD：GitHub Actions（ESLint）
  
# 設計ドキュメント

-[要件定義・基本設計・詳細設計の一覧_Googleスプレッドシート](https://docs.google.com/spreadsheets/d/1vRKoKrAcxf1QpRwYa4J9Jx8krBftEiZI_xIRUOdiAFU/edit?gid=983827669#gid=983827669)

詳細設計時のワイヤーフレーム、ER図、ワークフロー図の画像はdocsディレクトリに格納しています。[（こちらからアクセス)](https://github.com/minamiyui959/portfolio/tree/5040329bfe021b89d056b72d87e72943dc1d903d/docs)

# 機能一覧

- ログイン機能  
- タスク作成、追加、編集、削除機能  
- タスク検索、絞り込み機能  
- ダッシュボード表示  

# テスト・修正の設計及び実施書
# アプリの改善案
# 備考  

-活用した生成AIとその用途

- ChatGPT：要件定義、設計、各種リサーチ
- v0：アプリのモック作成
- GitHub Copilot Chat：ローカル環境でのコードの修正相談

-リファクタリングの規則

- 2つ以上のファイルで使う、行数が10以上のUIコンポーネントはcomponentsフォルダに移行
- 2つ以上のファイルで使う、行数が10以上の関数はlibフォルダに移行
- 変数名で2つ以上の単語が入る場合は、「isPublished」のように二つ目以降の単語の頭を大文字とする
