# EgoSOS project page

Static project page for *EgoSOS: Benchmarking Streaming Off-Screen Sound Understanding for Proactive Egocentric Assistants*.

## Deploy with GitHub Pages
1. Create a public repository (e.g. `egosos`) and push the contents of this folder to the `main` branch root.
2. In the repository, open **Settings → Pages**, set **Source** to *Deploy from a branch*, and choose `main` / `(root)`.
3. The page will be served at `https://<your-username>.github.io/egosos/` after a minute or two.

## Things to update
- `index.html`: arXiv and benchmark buttons (marked *coming soon*), author links, and the `og:image` / `twitter:image` URLs (use absolute URLs after deploying).
- `static/pdf/EgoSOS.pdf`: the paper PDF linked from the **Paper** button.
- Optional logos: add files under `static/images/logos/` and uncomment the logo row in `index.html`.

## Structure
```
index.html
static/css/style.css
static/js/main.js
static/images/   figures (WebP), social preview (og.png), favicon
static/pdf/      paper PDF
```
