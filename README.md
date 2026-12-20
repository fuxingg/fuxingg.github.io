# fuxingg.github.io

Personal site of 付兴 (Felix) — AI application engineer. Static, hand-written HTML/CSS, no build step.

Live: https://fuxingg.github.io/

## Files

- `index.html` — the whole site (inline CSS/JS, zh/en toggle)
- `ocean.js` — prebuilt hero background animation (see credits)
- `blog/` — zero-build Markdown blog served by GitHub Pages
  - `posts.json` — article index and chapter metadata
  - `posts/*.md` — article bodies
  - `images/` — diagrams and images referenced by posts
  - `vendor/` — local Markdown rendering libraries

To add a blog post, create `blog/posts/<slug>.md`, add its metadata to
`blog/posts.json`, and put images in `blog/images/`. In Markdown use a path
relative to the blog root: `![description](images/example.svg)`.

Local preview (opening via `file://` will block `fetch`):

```bash
python -m http.server 8080
# open http://127.0.0.1:8080/blog/
```

## Credits

`ocean.js` is an unmodified build of the ocean simulation core from
[character-ocean](https://github.com/jiezi1234/character-ocean),
which in turn derives from [ascii-sharks](https://github.com/stackedlol/ascii-sharks).
All rights to that code remain with its authors; it is bundled here with attribution
and is not claimed as original work.
