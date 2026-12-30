# meehan.tech verification map

This folder is the maintained source for verifying what a visitor sees on meehan.tech. Read this index before driving the site, then use the matching feature file as the recipe.

## Baseline preconditions

- Run commands from the meehan-tech checkout root. `control` below means `.claude/skills/verify-meehan-tech/control`.
- Start the site with `control launch`. It serves this checkout at `http://127.0.0.1:4103` from a scratch build.
- Require every line of `control doctor` to read `ok`.
- Set `E=$(control evidence)` in each shell that captures proof.
- Drive only an instance this run launched.

## Driving conventions

- Load pages with `control shot <path> <name>`. It records the path and HTTP status in `$E/journal.txt` and saves `$E/<name>.png` and `$E/<name>.html`.
- Assert on visible text and link targets in `$E/<name>.html` with `grep`, and look at `$E/<name>.png`.
- Follow a link by reading its `href` from the DOM and loading it: `control shot` for a path on this site, `curl -sSL` for another domain. With no JavaScript on the site, that is exactly what a click does.
- Fetch `/feed.xml` with `curl`, as a feed reader does, and save the body into `$E`.
- Relaunch with `control cleanup` then `control launch` after any edit. The server never rebuilds on its own.

## Proof and skip reporting

- Name the feature ID and the evidence files with every proof: the journal line, the DOM and the screenshot.
- Report the HTTP status beside the screenshot. A correct-looking page with the wrong status fails.
- Report a failing external destination with its `curl` line and mark it as outside this site.
- Report a sub-feature as unverified, with the missing precondition, when its precondition is missing. Prove an entry point only through that entry point.
- State that production is built by GitHub Pages with its own Jekyll, so a local proof covers this checkout's render only.

## Feature entry contract

Each feature file starts with an H1 title and one paragraph describing the visitor-visible behavior. It then uses exactly four H2 sections in this order.

1. `Sub-features` lists short IDs with one line for each behavior.
2. `How to get to it (user POV)` lists every visitor entry point.
3. `Driving it with control` starts with `Preconditions:` and uses labeled bullets that pair each visitor action with an exact command and observable result.
4. `Gotchas` lists traps that can waste or invalidate a verification run.

Keep implementation details out of the map. Name only visitor paths, stable handles, required state, commands and observable proof.

## Features

- [Home page](./home.md) covers the brand, pitch, product list, footer, head tags and phone layout.
- [Product links](./product-links.md) covers each product's link, its new-tab target and its live destination.
- [Not-found page](./not-found.md) covers the 404 status, the page and the way back home.
- [Atom feed](./feed.md) covers the feed's status, identity and empty entry list.
