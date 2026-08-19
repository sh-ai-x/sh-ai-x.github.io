# sh-ai-x — Portfolio

Personal portfolio site. Static HTML, CSS, and vanilla JS — no build step or framework required.

## Local preview

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## GitHub Pages deployment

The site is deployed with GitHub Actions from the `main` branch. The workflow uploads the repository root as a Pages artifact, so asset paths remain relative and work from a project-page URL.

After creating the repository:

1. Open **Settings → Pages**.
2. Set **Source** to **GitHub Actions**.
3. Push to `main` or run **Deploy to GitHub Pages** from the Actions tab.

The project-page URL will be:

`https://sh-ai-x.github.io/portfolio-github-pages/`
