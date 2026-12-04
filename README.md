# sy-skyline

An interactive 3D architectural skyline, built as a single self-contained HTML page with [three.js](https://threejs.org/).

**Live demo:** https://2600th.github.io/sy-skyline/

## Run locally

No build step. Open `square-yards-skyline.html` in a modern browser, or serve the folder:

```sh
npx serve .
```

three.js (v0.168.0) and its font are loaded from the jsDelivr CDN, so an internet connection is needed.

## Files

- `square-yards-skyline.html` — the whole app (markup, styles and scene code)
- `index.html` — redirects the GitHub Pages root to the app
