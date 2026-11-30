# ListOfNetlify

A minimal static site that hosts one [ListOf](https://github.com/MorZadaNaveh/ListOf) export, full-screen, with no extra branding or chrome. This is the simplest way to put a ListOf-built list on the web.

Live at: https://listof-simple-view.netlify.app

## Files

```
index.html   Full-screen <iframe> wrapper (html/body at 100% height, no margins, no header/footer)
list.html    A self-contained ListOf export (CSS + JS inlined, no external dependencies)
```

`index.html` never needs to change — it just points at `list.html` next to it. `list.html` is the only thing you replace when publishing a new or updated list.

## Publishing a new list

1. In [ListOf](https://github.com/MorZadaNaveh/ListOf), build your list and click **Export** to download the self-contained `.html` file.
2. Replace this folder's `list.html` with that downloaded file (rename it to exactly `list.html`).
3. Deploy:

   ```bash
   netlify deploy --prod --dir=.
   ```

   (First time on a new machine: `netlify link` to connect this folder to the `listof-simple-view` site, or pass `--site <site-id>` explicitly.)

## Why this exists

ListOf exports are plain static HTML — they don't need a backend to run. This repo is just a clean container for one, instead of dragging a single file into a more elaborate hosting template. The exported page posts its real height to the parent window (with a short retry schedule to avoid a load-order race), so if you embed `https://listof-simple-view.netlify.app` via `<iframe>` somewhere else, it can auto-resize there too — see the main ListOf repo's README for the matching listener snippet.
