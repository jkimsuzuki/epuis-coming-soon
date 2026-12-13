# épuis coming soon — epuis.design

A static copy of the épuis & co. coming-soon page (the Shopify theme's
`sections/epuis-password.liquid` + `templates/password.json`), without the
password link and form, for epuis.design on GitHub Pages.

- `index.html`: the page; styles inline, from the theme's
  `snippets/epuis-inner-styles.liquid` and `sections/epuis-password.liquid`.
- `assets/`: logo and favicon (from the store's Files), share image
  (`og-image.png`, 1200×630), self-hosted fonts (see `assets/fonts/README.md`).
- `404.html`: sends any other path (e.g. old BASE links like `/items/…`) to
  the home page.
- `robots.txt`: allows everything.
- `CNAME`: `epuis.design` (GitHub Pages custom domain).

No scripts on the page, no trackers, no cookies, no requests to other sites.
The text matches the theme's password page; if it changes there, change it
here too (and remake the Shippori Mincho subsets).
