# Tybers Media — Deploy to Vercel via GitHub

This folder is a complete, ready-to-deploy static site. It's a single
self-contained `index.html` (fonts, images, and the results video are all
inlined) — the only thing that loads live over the network is the Calendly
booking widget, which has to stay live anyway.

## 1. Push this folder to GitHub

If you don't already have a repo:

1. Go to https://github.com/new and create a new repository (e.g. `tybers-media-site`). Keep it empty — no README/license.
2. On your computer, in this `deploy` folder, run:

   ```
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/tybers-media-site.git
   git push -u origin main
   ```

   (No git installed, or don't want the command line? On the GitHub repo
   page, click "uploading an existing file" and drag `index.html` in
   directly — that works too.)

## 2. Import into Vercel

1. Go to https://vercel.com/new and sign in with your GitHub account.
2. Click **Import** next to the `tybers-media-site` repo.
3. Framework preset: choose **Other** (it's a plain static HTML file — no
   build step needed). Leave build command and output directory blank.
4. Click **Deploy**. Vercel gives you a live URL in under a minute
   (something like `tybers-media-site.vercel.app`) — open it and click
   around, especially the booking widget, before going further.

## 3. Connect tybersmedia.com

1. In the Vercel project → **Settings → Domains**, type `tybersmedia.com`
   and click **Add**.
2. Vercel shows you either:
   - an **A record** to point your domain's root at, or
   - **nameservers** to switch to Vercel's, if you'd rather Vercel manage DNS
     entirely.
3. Go to whichever registrar you bought the domain from (Namecheap,
   GoDaddy, Google Domains, etc.), open its DNS settings, and add the
   record(s) Vercel gave you.
4. DNS changes usually take a few minutes, sometimes up to 24 hours.
   Vercel's domain settings page will show a green check once it's live —
   your site will auto-serve over HTTPS.

## Updating the site later

Any time you want to change something: edit `index.html` (or come back here
for a new export), commit, and push to `main` — Vercel redeploys
automatically on every push. No manual redeploy step needed.
