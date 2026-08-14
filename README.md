# Abhishek Nallam — Digital Resume

A single-page digital resume, built as a self-contained HTML file.

**Live site:** https://abhi-5090.github.io/Abhishek_Torii_Digital_Resume/

## Structure

| File | Purpose |
| --- | --- |
| `index.html` | The entire resume — markup, styles, and scripts inlined |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is, skipping Jekyll |

## Local preview

Open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Deployment

GitHub Pages serves the `main` branch from the repository root. Pushing to `main`
publishes the change.
