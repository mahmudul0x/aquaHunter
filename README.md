# AquaHunter — Privacy Policy site

A single static page (`index.html`) for the AquaHunter Google Play privacy
policy URL. No build, no dependencies.

## Deploy to Netlify (auto-publish on push)

1. Put this folder's contents in a GitHub repo (e.g. `aquahunter-privacy`).
2. In Netlify: **Add new site → Import from Git → pick the repo.**
3. Build settings: leave **build command empty**, **publish directory `.`**
   (Netlify also reads `netlify.toml` here, so defaults are fine).
4. Deploy. Every `git push` to the repo re-publishes automatically.

Your policy URL will be:

- `https://<your-site>.netlify.app/`  (or your custom domain)
- `https://<your-site>.netlify.app/privacy`  (alias, same page)

Use that URL in the Google Play Console → App content → Privacy policy.

## Updating

Edit `index.html`, bump the “Last updated” date, commit, push. Netlify
redeploys on its own.

> The in-app privacy screen (`src/routes/privacy.tsx`) in the game is separate
> and unchanged — keep both in sync if you edit the policy text.
