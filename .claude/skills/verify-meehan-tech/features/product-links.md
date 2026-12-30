# Product links

Each product name on the home page is a link that opens that product's own site in a new tab, leaving meehan.tech open behind it. These links are the site's only route to the products.

## Sub-features

- `link-next-meeting` links `Next Meeting` to `https://nextmeet.ing/`.
- `link-frontmatter` links `Frontmatter` to `https://frontmatter.news/`.
- `link-new-tab` opens every product link in a new tab.
- `link-destination` lands on a live page at each destination.

## How to get to it (user POV)

- Choose a product name in the home page's product list.

## Driving it with control

Preconditions:

- `control doctor` reports every line `ok`.
- `E=$(control evidence)` is set.
- The network reaches `nextmeet.ing` and `frontmatter.news`.

- **Load the list.** Open `/`. Run `control shot / home`. The journal line reads `HTTP 200`, and `$E/home.png` shows both product names as headings.
- **Count the products.** Run `grep -c '<div class="product">' "$E/home.html"`. It prints `2`.
- **Read the links.** Run `grep -o '<a href="[^"]*" target="_blank">[^<]*</a>' "$E/home.html"`. It prints exactly two lines, `<a href="https://nextmeet.ing/" target="_blank">Next Meeting</a>` and `<a href="https://frontmatter.news/" target="_blank">Frontmatter</a>`, one per product counted above.
- **Follow each link.** Load each `href` as the new tab would. Run `curl -sSL -o /dev/null -w '%{http_code} %{url_effective}\n' https://nextmeet.ing/ | tee -a "$E/journal.txt"`, then the same for `https://frontmatter.news/`. Each prints `200` and a URL on that product's own domain.
- **Proof.** Keep `$E/home.png`, `$E/home.html` and the journal lines for the shot and both `curl` calls.

## Gotchas

- `link-destination` depends on each product's own hosting. A non-200 there is a product outage rather than a meehan.tech regression, so report it with its `curl` line.
- A product link without the new-tab target drops out of the `grep` above. Compare the product count with the link count to catch it.
- The hover color can't be shown in a headless screenshot, so report it as unverified when a change touches it.
