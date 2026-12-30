# Home page

The home page introduces meehan.tech with its brand heading, a one-line pitch, the product list with a description for each product, and a Seattle footer. Its tab title and meta description carry the site's name and tagline.

## Sub-features

- `home-brand` shows the heading `meehan.tech`.
- `home-pitch` shows `We build products.` under the heading.
- `home-products` lists `Next Meeting` then `Frontmatter`, each with its one-line description.
- `home-footer` shows `Built with ❤️ in Seattle, WA`.
- `home-head` sets the tab title `meehan.tech` and the meta description `Crafting micro products that solve real problems.`
- `home-phone` switches to the narrow layout at widths up to 768px, with a smaller heading and tighter margins.

## How to get to it (user POV)

- Open `https://meehan.tech/`, locally `http://127.0.0.1:4103/`.
- Choose `← Back to Home` on the not-found page.

## Driving it with control

Preconditions:

- `control doctor` reports every line `ok`.
- `E=$(control evidence)` is set.

- **Load the page.** Open `/` at desktop width. Run `control shot / home`. The journal line reads `HTTP 200`, and `$E/home.png` shows the heading, the pitch, both products and the footer.
- **Brand and pitch.** Run `grep -c '<h1 class="logo">meehan.tech</h1>' "$E/home.html"` and `grep -c 'We build products.' "$E/home.html"`. Each prints `1`.
- **Products.** Run `grep -o '<h3><a [^>]*>[^<]*</a></h3>' "$E/home.html"`, then `grep -c 'Jump to your next meeting right from Zoom. No calendar clicking required.' "$E/home.html"` and `grep -c 'Compare real-time coding agent configurations side by side.' "$E/home.html"`. The first prints two linked headings, `Next Meeting` then `Frontmatter`, and each count prints `1`.
- **Footer.** Run `grep -c 'Built with ❤️ in Seattle, WA' "$E/home.html"`. It prints `1`.
- **Head.** Run `grep -o '<title>[^<]*</title>' "$E/home.html"` and `grep -o '<meta name="description" content="[^"]*">' "$E/home.html"`. They show the title `meehan.tech` and the description `Crafting micro products that solve real problems.`
- **Phone layout.** Reload at phone width. Run `control shot / home-phone 600,900`. `$E/home-phone.png` shows a visibly smaller heading than `$E/home.png`, with the products stacked under the pitch.
- **Proof.** Keep `$E/home.png`, `$E/home-phone.png`, `$E/home.html` and the two journal lines. Together they show the page at both widths with every sub-feature's text.

## Gotchas

- A window narrower than 500px still lays out at 500px and crops, which looks like overflow. Use `600,900` for the phone layout.
- In the phone layout each product block is centered and only as wide as its text, so `Frontmatter` sits indented under `Next Meeting`. The live site does the same as of 2026-12-29, so it is the current state, not a harness artifact.
- The fonts load from Google Fonts. Offline, the screenshot falls back to system fonts while the DOM assertions still pass, so report a font-dependent proof as unverified.
- The title and description come from `_config.yml`, which Jekyll reads only at launch. Relaunch after changing it.
