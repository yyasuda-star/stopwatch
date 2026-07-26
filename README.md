# ストップウォッチ

シンプルなストップウォッチのWebサイト。依存パッケージなし、`public/index.html` の1ファイルで動きます。

## 機能

- スタート / ストップ / 再開 / リセット
- ラップ計測（ラップタイムと累計を一覧表示）
- キーボード操作: `Space` 開始/停止、`L` ラップ、`R` リセット
- ダークモード自動対応、スマホ対応
- 計測は `performance.now()` ベース（タブが非アクティブでもズレません）

## ローカルで見る

`public/index.html` をブラウザで開くだけです。

## デプロイ

Cloudflare Pages（`public/` を公開ディレクトリとして直接アップロード）。

```
npx wrangler pages deploy public --project-name=stopwatch
```
