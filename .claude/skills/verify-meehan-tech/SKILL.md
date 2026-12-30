---
name: verify-meehan-tech
description: Serve the meehan.tech Jekyll site from this checkout on port 4103 and drive it in headless Chrome, capturing screenshots, DOM dumps and HTTP statuses as proof. Use to verify, run or screenshot any change to meehan-tech's pages, layout, config or links.
---

# Verify meehan-tech

meehan.tech is a static Jekyll site: a home page listing Nick's products, a custom 404 page and an Atom feed. It ships no JavaScript, so a visitor's whole surface is loading a URL, reading it and following plain links. One helper, `control` in this folder, launches the site, checks it, drives it and tears it down.

Run every command from the meehan-tech checkout root. The helper finds mise itself, so a bare PATH works. It needs mise with Ruby 3.4.4 (pinned by `.ruby-version`), Google Chrome, `curl` and `lsof`. It has been proven on Nick's Mac only.

## Launch

```sh
.claude/skills/verify-meehan-tech/control launch
```

Launch installs any missing gems from the frozen lockfile, builds into the scratch folder `$TMPDIR/verify-meehan-tech/4103/site` (the committed `_site/` is untouched), and serves it at `http://127.0.0.1:4103` with file watching and livereload off. It is ready when it prints `ready: http://127.0.0.1:4103 (pid N)`, which waits for the rendered `meehan.tech` heading; Jekyll answers only after the full build. The next line names this run's evidence folder.

The server never rebuilds. After any edit to the site, run cleanup, then launch again.

`PORT=4110 .claude/skills/verify-meehan-tech/control <command>` runs a second instance beside the first; each port gets its own instance folder. Launch refuses a port held by a process it didn't start. Pick a free port and leave that process alone.

## Doctor

```sh
.claude/skills/verify-meehan-tech/control doctor
```

Read-only. A healthy instance prints six `ok` lines: the recorded pid is alive, that pid holds the port, the home page renders, the server log shows this checkout as its source, no site file changed since launch, and Chrome is present. Run it first whenever anything looks off. On any `FAIL`, run cleanup, then launch.

## Drive

```sh
.claude/skills/verify-meehan-tech/control shot <path> <name> [width,height]
```

`shot` loads `http://127.0.0.1:4103<path>` once in a fresh headless Chrome (default window `1280,900`) and saves `<name>.png`, the viewport screenshot, and `<name>.html`, the DOM after load, into the evidence folder. It appends the path and HTTP status to `journal.txt` there and prints the same line. `control evidence` prints the folder, so recipes start with `E=$(.claude/skills/verify-meehan-tech/control evidence)`, then assert on `$E/<name>.html` with `grep` and view `$E/<name>.png`.

A click is a navigation: read the link's `href` from the DOM, then load it with `shot` for a path on this site or `curl -sSL` for another domain. Fetch `/feed.xml` with `curl`, the way a feed reader does.

Chrome lays out at least 500px wide whatever the window size, so a narrower window crops a 500px layout. Use `600,900` for the phone layout, which starts at `max-width: 768px`.

The recipes live in `features/`. Start at [features/README.md](features/README.md) and follow the feature file that matches the change. A proof covers every entry point its feature file lists.

## Evidence

Each launch opens `$TMPDIR/verify-meehan-tech/evidence/<YYYYmmdd-HHMMSS>-<commit>/` holding `server.log`, `journal.txt` and a png and html pair per shot. Cleanup leaves it in place. Proof standards:

- Drive the served build the way a visitor's browser loads it, and assert on the rendered DOM and the screenshot rather than on the templates.
- Capture each action and its result: the journal line with path and status, then the DOM and the screenshot it produced.
- Check the effects beside the visible page: the HTTP status (404 for a missing page), the generated feed, an external destination answering.
- Production is built by GitHub Pages' legacy build, with its own pinned Jekyll 3.x rather than the Gemfile's 4.4.1. A local proof covers this checkout's render. Say so in the report, and after a merge check `https://meehan.tech` with `curl`.

## Cleanup

```sh
.claude/skills/verify-meehan-tech/control cleanup
```

Cleanup stops the pid that launch recorded, but only while that pid is still `jekyll serve` on this port, then deletes the instance folder: scratch build, Chrome profile and pidfile. It prints the evidence folder, which survives. Run it after every failed attempt too.

## Helpers

`control` is the only helper. Run it with no argument for usage. It reads two variables: `PORT` (default `4103`) and `CHROME` (default `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`).
