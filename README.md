# lifeslice-mirror-web

iPhone アプリ「LifeSlice Mirror」の Web ページです。https://lifeslice-mirror.yuya.im で配信します。

- `web/index.html`: トップページ（App Store のボタンはここに置く）
- `web/privacy/index.html`: プライバシーポリシー（アプリ内のリンクと App Store Connect のプライバシーポリシー URL）

Cloudflare の Worker「lifeslice-mirror」が、`wrangler.jsonc` の設定で `web/` をそのまま配信します。ビルドは不要で、デプロイコマンドは `npx wrangler deploy` です。
