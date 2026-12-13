# Fonts

Self-hosted, so the page makes no requests to other sites.

| File | Font | Notes |
|---|---|---|
| `cormorant-garamond-italic-latin.woff2` | Cormorant Garamond 400 italic | Google Fonts, Latin subset |
| `shippori-mincho-400-subset.woff2` | Shippori Mincho 400 | only the Japanese characters on the page |
| `shippori-mincho-600-subset.woff2` | Shippori Mincho 600 | only the Japanese characters on the page |

Both families are under the SIL Open Font License 1.1
(https://openfontlicense.org), which allows self-hosting.

The Shippori Mincho files hold only the Japanese characters on the page
(plus digits, space and ·). If the Japanese text changes, make new ones:
request `https://fonts.googleapis.com/css2?family=Shippori+Mincho:wght@400&text=<all characters, URL-encoded>`
(and `wght@600`) with a current browser's User-Agent, and download the
woff2 URL in the response.
