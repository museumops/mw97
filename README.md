# MW97 Pure Static HTML Site

This package is configured as a pure static HTML version of the Museums and the Web 1997 archive. It does **not** require Jekyll, Ruby, Bundler, GitHub Actions, or any build step.

## Deploy to GitHub Pages

1. Create or open the GitHub repository: `museumops/mw97`.
2. Upload all files in this folder to the root of the repository.
3. Go to **Settings → Pages**.
4. Set **Source** to **Deploy from a branch**.
5. Set **Branch** to `main` and **Folder** to `/ (root)`.
6. Save.

The site should publish at:

```text
https://museumops.github.io/mw97/
```

## Local preview

Open `index.html` directly in a browser, or run:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000/
```

## Notes

- `.nojekyll` is included so GitHub Pages serves this as plain static HTML.
- Internal links are relative, so the site works under `/mw97/`.
- CSS is located at `assets/css/style.css`.
- `tools/extract_mw97.py` is retained for future extraction work, but it is not needed to publish this static version.
