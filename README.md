# Dissolve — Audio-Visual Performance

One-pager case study for the **Dissolve** A/V live performance.

## Structure

```
index.html        — main page
assets/           — fonts, photos, backgrounds, cover title
.nojekyll         — disables Jekyll processing on GitHub Pages
```

All asset paths are relative, so the project works as a pure static site.

## Deploy to GitHub Pages

1. Create a new GitHub repository (public).
2. Upload the contents of this folder to the root of the repo (do **not** wrap them in a subfolder).
3. In the repo: **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`. Save.
6. Wait ~1 minute. Your site will be live at:

   `https://<username>.github.io/<repo-name>/`

### Custom domain (optional)

Add a file named `CNAME` at the repo root containing your domain (e.g. `dissolve.live`), then point a CNAME DNS record at `<username>.github.io`.

## Local preview

Open `index.html` directly in a browser, or run a quick local server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Credits

See the Credits section in `index.html`.
