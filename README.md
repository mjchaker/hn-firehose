# HN Firehose

A live, zero-build Hacker News reader inspired by the firehose feeds of
[hnrss](https://hnrss.github.io/).

**[Try it in your browser](https://mjchaker.github.io/hn-firehose/)** or
[download the Mac app](https://github.com/mjchaker/hn-firehose/releases/latest).

![HN Firehose showing the live front page feed](docs/screenshot.png)

## Feeds

Mirrors the hnrss feed catalog as live in-page streams:

| Tab | hnrss equivalent |
| --- | --- |
| Front Page | `hnrss.org/frontpage` |
| Newest | `hnrss.org/newest` |
| New Comments | `hnrss.org/newcomments` |
| Ask HN / Show HN / Jobs / Polls | `hnrss.org/ask`, `/show`, `/jobs`, `/polls` |

## Features

- **Live streaming** — polls every 60s; new items slide in at the top when you're
  at the top of the page, otherwise queue behind a "Show N new items" button so
  the page never jumps under you. Pausable via the LIVE toggle.
- **hnrss-style filters** — `q=` keyword search, `points=` minimum score,
  `comments=` minimum comment count, `count=` page size.
- **Inline comment threads** — click a story's comment count (or "replies" on
  a comment in the firehose) to read the full nested thread right in the
  stream: collapsible sub-threads, permalinks, refresh, no page hop to HN.
- **Infinite scroll** — older pages load automatically as you approach the
  bottom of the stream.
- **RSS hand-off** — the sidebar always shows the `hnrss.org` URL for the exact
  feed + filters you're looking at (copy as RSS, or open as JSON Feed).
- **Dark/light theme**, responsive layout, no framework, no build step.

## Data source

The [Algolia HN Search API](https://hn.algolia.com/api) (the same data hnrss is
built on), fetched client-side — so the site is three static files.

## Run

```
python3 -m http.server 4173
```

then open <http://localhost:4173>. Any static file server works.

The hosted copy is GitHub Pages serving the root of `main`, so merging to `main`
publishes it.

## Mac app

A native macOS wrapper (AppKit + WKWebView, no Electron) lives in `macos/`:

```
./macos/build.sh
open "dist/HN Firehose.app"
```

The build compiles `macos/main.swift` for Apple Silicon and Intel, renders the app icon, copies the three
web files into the bundle, and ad-hoc signs it. To package a shareable disk
image (`dist/HN-Firehose-<version>.dmg`, with the usual drag-to-Applications
layout):

```
./macos/make-dmg.sh
```

No Mac handy? The **Mac app** GitHub Actions workflow builds the DMG on every
pull request and push to `main` (download it from the run's artifacts), and
attaches it to the release when a `v*` tag is pushed. Running the workflow by
hand with a tag name (e.g. `v1.1.0`) creates that tag and release for you.

Local builds are ad-hoc signed, not notarized, so on first launch macOS says
it "could not verify HN Firehose is free of malware". Click **Done**, then go
to **System Settings → Privacy & Security**, scroll to *Security* and click
**Open Anyway** (or run
`xattr -d com.apple.quarantine "/Applications/HN Firehose.app"`). On macOS 15
and later right-click → Open no longer bypasses this. To ship builds that open
without any warning, add the Apple developer secrets listed at the top of
`.github/workflows/mac-app.yml`; the workflow then signs with Developer ID and
notarizes both the app and the DMG.

Story/comment links open in your default browser; ⌘R reloads; the window
position is remembered. Note the web assets are copied into the bundle at
build time, so re-run `build.sh` after editing them.

## License

[MIT](LICENSE)
