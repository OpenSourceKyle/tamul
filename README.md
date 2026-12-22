# Tamul

A single-file card game in the Tamalou / Cabo / Dutch family. Open `index.html` in a browser, or play at https://opensourcekyle.github.io/tamul/.

The default language is Spanish. English and Portuguese are also available. Settings, including Mariel's Rules, are saved in the browser. Mariel's Rules start on.

## Play locally

```bash
python3 -m http.server 8765
```

Then open `http://127.0.0.1:8765`.

## Deploy

Pushes to `main` publish the site with GitHub Pages. In the repository settings, set Pages to deploy from GitHub Actions if it is not already.
