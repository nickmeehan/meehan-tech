# Atom feed

The site publishes an Atom feed at `/feed.xml`. The site has no posts, so the feed carries only the site's title and tagline, and no page links to it.

## Sub-features

- `feed-serve` answers `/feed.xml` with HTTP 200 and an XML content type.
- `feed-identity` titles the feed `meehan.tech` with the subtitle `Crafting micro products that solve real problems.`
- `feed-empty` lists no entries.

## How to get to it (user POV)

- Point a feed reader at `https://meehan.tech/feed.xml`, or open it in a browser.

## Driving it with control

Preconditions:

- `control doctor` reports every line `ok`.
- `E=$(control evidence)` is set.

- **Fetch the feed.** Request it as a feed reader does. Run `curl -sS -o "$E/feed.xml" -w 'feed: GET /feed.xml -> HTTP %{http_code} %{content_type}\n' http://127.0.0.1:4103/feed.xml | tee -a "$E/journal.txt"`. It prints `HTTP 200 application/xml`.
- **Identity.** Run `grep -o '<title type="html">[^<]*</title>' "$E/feed.xml"` and `grep -o '<subtitle>[^<]*</subtitle>' "$E/feed.xml"`. They show the title `meehan.tech` and the subtitle `Crafting micro products that solve real problems.`
- **No entries.** Run `grep -c '<entry>' "$E/feed.xml"`. It prints `0`.
- **Proof.** Keep `$E/feed.xml` and its journal line.

## Gotchas

- Locally the feed's `<id>` and links point at `http://localhost:4103`, while production's point at `https://meehan.tech`. Assert on the title and subtitle.
- `<updated>` is the build time and changes on every launch.
- No page advertises the feed, so a reader can't discover it from the home page. That is the current state.
