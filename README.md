# Strategie Workshop 2025 — GitHub Pages Deployment

This repo is configured to auto-deploy the static site to GitHub Pages using GitHub Actions.

- Entry file: `index.html`
- Static assets: served from repository root (e.g., `styles.css`)

## How it works

A workflow at `.github/workflows/deploy.yml` publishes the repository contents to GitHub Pages on:

- Push to the `main` branch
- Manual trigger via the "Run workflow" button

## One-time setup

1. Push this repo to GitHub and ensure your default branch is `main`.
2. In GitHub: Settings → Pages
   - Build and deployment → Source: "GitHub Actions".
3. Actions permissions (if needed): Settings → Actions → General
   - Enable workflows for this repo (allow GitHub Actions to run).

After the first successful run, Pages will provide a URL like:

```
https://<your-username>.github.io/<repository-name>/
```

The workflow also exposes the URL in the job summary once deployed.

## Usage

- Commit changes, then push to `main`:
  ```bash
  git add .
  git commit -m "Update site"
  git push origin main
  ```
- GitHub Actions will build and deploy automatically.
- Track progress under: Actions → "Deploy static site to GitHub Pages".

## Custom domain (optional)

If you have a custom domain:

1. Settings → Pages → Custom domain → enter your domain.
2. Create DNS records at your DNS provider:
   - Apex: `A` records to the GitHub IPs (see GitHub docs)
   - Subdomain: `CNAME` to `<your-username>.github.io`
3. Ensure a `CNAME` file is created automatically by GitHub or add one manually at repo root if needed.

## Notes

- The workflow uploads the entire repository root. Keep only site files in the repo, or adjust the `path` in `.github/workflows/deploy.yml` to a subfolder if you restructure later (e.g., `dist`).
- Private repos work with GitHub Pages for user/org sites on paid plans; public repos work on all plans.
