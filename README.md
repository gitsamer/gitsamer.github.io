# balshoo.com

Source of www.balshoo.com (GitHub Pages, custom domain in CNAME).

- `/` Balshoo home, the app family
- `/food/` Balshoo Food (formerly Kado): app page, privacy, terms, support, data deletion, data security, delete account
- `/App/kado/*.html` forward to `/food/` (old store links); `/App/kado/p/` is the product share page used by the app links (keep)
- `/.well-known/` Android and iOS app-link files (keep)
- `config.js` prices and store links; `sitemap.xml`, `robots.txt`, `404.html`

This file and STORE_ASSETS_GUIDE.md are excluded from the site in `_config.yml`.
