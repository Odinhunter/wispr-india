# ishankabra.com

Ishan Kabra's personal site. Static site on Vercel; push to `main` to deploy.

The story page (`/wisprflow`, Wispr Flow hiring challenge) was taken off the site on
13 Dec 2026: Vercel no longer builds it and `/wisprflow` redirects to the home page.
Its source is still in `src/index.html` and `scripts/build.mjs`; the notes below
describe how it was built.

## Editing the page

1. Edit `src/index.html`, or replace it with a fresh export of the Claude artifact.
2. `node scripts/build.mjs` builds `public/wisprflow/index.html` (Vercel runs this on every deploy).
3. Preview: `cd public && python3 -m http.server 4173`, then open http://localhost:4173/wisprflow/
4. Push to `main` to deploy.

The build moves the inlined fonts into `public/fonts/`, points three.js and Lenis at
`public/vendor/`, and adds share-preview, icon and analytics tags.

## Layout

- `src/index.html`: page source
- `scripts/build.mjs`: build step
- `public/`: everything served (OG image, icons, 404, vendored scripts)
- `public/shutterspeed/index.html`: the Shutterspeed game at `/shutterspeed`. Multiplayer runs on the race server in the `shutterspeed` repo (Render); the server address is the `window.SS_WS` line near the top
- `public/index.html`: the home page at `/`, with links to everything else
- `vercel.json`: redirects (`www` to apex), headers, caching
- `design/`: icon sources and `qa/` browser checks (`cd design/qa && npm i && node shot.mjs <url>`)
