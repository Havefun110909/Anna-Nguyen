# Anna Nguyen

A small static personal website, deployed automatically to GitHub Pages via GitHub Actions.

## Stack

Plain HTML, CSS, and JavaScript — no build step required.

## Local preview

Open `index.html` directly in a browser, or serve the folder with any static file server:

```
python3 -m http.server 8000
```

## Deployment

Every push to `claude/website-creation-deploy-prvwod` triggers the workflow in
`.github/workflows/deploy.yml`, which publishes the site to GitHub Pages.
