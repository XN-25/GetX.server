# GetX website

Static website for GetX. The built site is in [`site/`](site/).

## Local preview

From the repository root, run:

```sh
python -m http.server 8000 --directory site
```

Then open http://localhost:8000.

The GitHub Pages workflow publishes `site/` when changes are pushed to `main`.
