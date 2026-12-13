# cranius.net

This repository contains the Quarto website for cranius.net, with pages for Home and About.

## Local preview

Install Quarto, then run:

```sh
quarto preview
```

The preview is available in your browser at the local address printed by Quarto.

## Deployment

Every push to `main` triggers the GitHub Actions workflow in `.github/workflows/deploy.yml`. The workflow renders the Quarto site and deploys `_site` to the Cloudflare Pages project `cranius-site`.
