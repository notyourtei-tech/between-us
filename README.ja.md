# Between Us｜次に会う日まで

[English](README.md)  ·  **日本語**  ·  [简体中文](README.zh-CN.md)

一人は円で、もう一人はドルで、次に会うための旅費を積み立てる。Between Us は再会までの日数、二人の思い出、旅費の積立を一か所にまとめます。入金時の金額と通貨を残しながら、共通の目標までの進み具合を確認できます。

**[アプリを開く](https://between-us-vercel.vercel.app)**　·　React 19 · TypeScript · Vite · Supabase

## 積立を試す

1. ローカルのデモで、次に会う日と目標金額を設定します。
2. 円と米ドルで 1 件ずつ入金を記録し、各自の小計と二人の達成率を比べます。
3. 為替レートを更新します。換算額が変わっても、元の金額はそのまま残ります。

## 二人の記録を共有する仕組み

- [通貨換算](src/lib/exchange-rates.ts) では人民元を基準に、CNY・JPY・USD・BYN を扱います。保存済みのレートか初期値で表示し、ExchangeRate-API から最新のレートを取得します。合計額は目安です。
- [データアクセス層](src/lib/data-gateway.ts) がブラウザ内のデモと Supabase の共有スペースを切り替えます。デモの変更は端末内に保存され、招待コードは使えません。
- [PostgreSQL の定義](supabase/schema.sql) にはメンバー管理、招待コード、行レベルセキュリティの設定があります。二人が積立や思い出を追記すると、[Realtime の購読処理](src/App.tsx) が共有画面を更新します。

## デモを起動する

Node.js 22.12 以上と npm を使います。Supabase の環境変数を設定しなければ、サンプルデータで試せます。

```sh
git clone https://github.com/notyourtei-tech/between-us.git
cd between-us
npm ci
npm run dev
```

Vite が表示した URL を開きます。フロントエンドの確認には `npm run lint` と `npm run build` を使います。

## 共有スペースを使う

新しい Supabase プロジェクトで [schema.sql](supabase/schema.sql) を実行し、メール認証を有効にしてリダイレクト先を登録します。[.env.example](.env.example) を `.env.local` にコピーし、`VITE_SUPABASE_URL` と `VITE_SUPABASE_ANON_KEY` に URL とブラウザ用の公開キーを設定します。Vite を再起動し、別のアカウントから招待コードで参加します。

[デプロイ手順](DEPLOYMENT.md) · [任意の Render サービス](render.yaml)
