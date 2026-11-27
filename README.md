# `tyc.github.io` — GitHub user site (root of the domain)

Google's OAuth **authorized domain** `tyc.github.io` must be **owned** in Search Console as the
**host**, not just the `/jobfit-site/` subpath. A GitHub repo named exactly `tyc.github.io` serves
that root URL.

## Deploy

Create an empty **public** repo named `tyc.github.io` on GitHub, then push this folder to it:

```bash
cd site-root
git init
git add .
git commit -m "tyc.github.io root"
git branch -M master
git remote add origin git@github.com:tyc/tyc.github.io.git
git push -u origin master
```

GitHub Pages for a `tyc.github.io` repo is served at `https://tyc.github.io/` automatically
(Settings → Pages → Deploy from `master` / root — this repo's default branch is `master`).

## Verify in Search Console

1. Add a property: **URL prefix** → `https://tyc.github.io/`.
2. Copy the `<meta name="google-site-verification" …>` token into `index.html` (placeholder above),
   push, then **Verify**.
3. Back in Google Auth Platform → **Branding**, re-save. The home-page error should clear.
