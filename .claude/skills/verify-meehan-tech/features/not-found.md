# Not-found page

Any URL with no page behind it answers with HTTP 404 and the site's own not-found page, which offers one way back: `← Back to Home`.

## Sub-features

- `404-status` answers a missing path with HTTP 404.
- `404-page` shows the heading `404`, the line `Page not found` and a short apology.
- `404-home` links `← Back to Home` to the home page.

## How to get to it (user POV)

- Open a mistyped or removed URL, such as `https://meehan.tech/no-such-page`.

## Driving it with control

Preconditions:

- `control doctor` reports every line `ok`.
- `E=$(control evidence)` is set.
- The site has no page at `/no-such-page`.

- **Miss a page.** Open a path that doesn't exist. Run `control shot /no-such-page missing`. The journal line reads `HTTP 404`, and `$E/missing.png` shows `404`, `Page not found` and `← Back to Home`.
- **Read the page.** Run `grep -c '<h1 class="logo">404</h1>' "$E/missing.html"` and `grep -c 'Page not found' "$E/missing.html"`. Each prints `1`.
- **Read the way back.** Run `grep -o '<a href="[^"]*" class="product-link">[^<]*</a>' "$E/missing.html"`. It prints `<a href="/" class="product-link">← Back to Home</a>`.
- **Follow it.** Choose `← Back to Home` by loading its `href`. Run `control shot / back-home`. The journal line reads `HTTP 200`, and `$E/back-home.png` shows the home page.
- **Proof.** Keep `$E/missing.png`, `$E/missing.html`, `$E/back-home.png` and both journal lines.

## Gotchas

- `jekyll serve` and GitHub Pages both answer a miss with this page. Other static servers answer with their own, so drive this only through `control launch`.
- Opening `/404.html` directly answers HTTP 200. Prove `404-status` through a missing path.
- `← Back to Home` renders as a plain underlined browser-blue link at desktop width. That is the current state, not a missing stylesheet.
