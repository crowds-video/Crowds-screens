# CROWDS Screens releases

This repository publishes the releases of **CROWDS Screens**, the CROWDS video
playback app for macOS and Windows. The app's source is in a private repository.

- **Installers** are the assets of this repository's
  [releases](https://github.com/crowds-video/Crowds-screens/releases). Each
  release's description lists the SHA-256 checksums of its files.
- **The files here** are the download page, <https://desktop.crowds.cl>, served by
  GitHub Pages from the root of `main`. There is no build step.

| File | What it is |
|---|---|
| `index.html` | The download page. English, or Spanish for a browser set to it. |
| `appcast.xml` | The update feed. Installed apps read it to find new versions, and so does the page. |
| `release-notes/` | One page per version. |
| `404.html` | The "not found" page. It loads no other file, so it works at any address. |
| `images/`, `fonts/` | The page's own assets. Both fonts are under the SIL Open Font License, `fonts/OFL.txt`. |
| `CNAME`, `.nojekyll` | GitHub Pages settings. |

## Do not edit `appcast.xml` by hand

The release scripts in the app's repository write it, with a signature for each
file. Every installed copy of the app reads it at
`https://desktop.crowds.cl/appcast.xml`, so a mistake there breaks updates for
everyone. That address must keep working too.

## How the page picks the downloads

It reads `appcast.xml` when it opens, so publishing a release needs no change to
the page.

1. For each `<item>` it takes the `<enclosure>` directly inside it. The ones
   inside `<sparkle:deltas>` are updates between two builds and are ignored.
2. `sparkle:os` on that enclosure says `macos` or `windows`. Without it, the
   item is macOS.
3. For each system it shows the item with the highest `sparkle:version`, the
   build number.

A system with no item shows "Not available yet". If the feed cannot be read, or
the browser runs no JavaScript, the buttons lead to the latest release on GitHub.

The visitor's own system comes first. On a phone, a tablet or any other system
both are shown alike.

## Try it locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.
