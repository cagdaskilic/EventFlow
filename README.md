# EventFlow — Website

Landing page for the EventFlow desktop app, hosted via GitHub Pages.

## Setup

1. Push this repo to GitHub
2. Go to **Settings → Pages → Source: Deploy from branch → `main` / `/ (root)`**
3. Your site will be live at `https://YOUR-USERNAME.github.io/YOUR-REPO`

## Updating the download link

The download button in `index.html` points to a GitHub Release asset.
Search for `YOUR-USERNAME` and `YOUR-REPO` and replace with your actual values.

To publish a new release:

1. Go to your app repo on GitHub → **Releases → Draft a new release**
2. Tag it `v0.1.0` (or whatever version)
3. Attach `EventFlow-0.1.0-universal.dmg` as a release asset
4. Publish the release
5. The download URL will be:
   `https://github.com/YOUR-USERNAME/YOUR-REPO/releases/download/v0.1.0/EventFlow-0.1.0-universal.dmg`
6. Paste that URL into the `href` of the download button in `index.html`
