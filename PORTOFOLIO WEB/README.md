# Damera Joshith — Portfolio

A single-page portfolio site. No build step, no dependencies to install.

## Files

```
portfolio/
├── index.html                  the whole site (HTML + CSS + JS in one file)
├── Damera_Joshith_Resume.pdf   linked from the hero and the contact list
└── assets/
    ├── joshith.png             profile photo, circular, transparent background
    └── joshith-square.jpg      square version, used for link previews (og:image)
```

The CSS lives in the `<style>` block near the top of `index.html`, and the
JavaScript in the `<script>` block at the bottom. They're inlined on purpose —
it keeps the site to one file you can drag anywhere and it loads in a single
request. Keep the folder together: the photo and resume are referenced by
relative path.

## Run it locally

Double-click `index.html`, or serve it:

```bash
cd portfolio
python3 -m http.server 8000
# open http://localhost:8000
```

## Put it online

**Netlify (fastest):** go to https://app.netlify.com/drop and drag the
`portfolio` folder onto the page. You get a live URL in about a minute.

**GitHub Pages:** push the contents of this folder to a repo, then
Settings → Pages → Source: `main` branch, `/ (root)`. Your site appears at
`https://<username>.github.io/<repo>/`.

For a custom domain, both services let you point one at the site from their
dashboard.

## Editing

- **Text** — search `index.html` for the words you want to change.
- **Colours** — the `:root` block at the top defines everything. `--signal`
  (amber) is the accent and the packet; `--wire` (teal) is for topology and
  metadata. Changing those two shifts the whole page.
- **Photo** — replace `assets/joshith.png`, keeping it square and circular.
- **Resume** — overwrite `Damera_Joshith_Resume.pdf`, keeping the filename, or
  update the two links that point at it.

## The hero diagram

The network in the hero is real. Seven nodes, eleven links; every cycle the link
costs are randomized, Dijkstra recomputes the shortest path from `10.0.0.1` to
`10.0.6.1`, and the packet follows the new route while the readout prints the
next hop, path, metric and hop count. The routing code is in the `<script>`
block — `dijkstra()` and `cycle()`. It was checked against brute-force path
enumeration over 200,000 randomized runs with no disagreement, so it can't draw
an invalid or non-optimal route.

Motion is disabled and the packet parks at the destination for anyone browsing
with reduced motion turned on.
