# wsgpengu bio link

A single static page (no build step). Files:

- `index.html` the page (HTML, CSS and JS in one file)
- `pengu-method.zip` the FPS Method extension people download from the page (replace it when you update the extension)
- `pengu-checker.zip` the standalone checker extension, same checker that's bundled inside the method, packaged on its own (replace it when you update the checker)
- `pfp.png`, `favicon.png` your profile picture and tab icon
- `vercel.json` security headers, image caching and the `/method` redirect to https://pengumethod.vercel.app/

## Deploy on Vercel

**Option A: with GitHub (updates on every push)**
1. Create a new GitHub repository and upload these files to it.
2. Go to https://vercel.com/new and import the repository.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Click **Deploy**.

**Option B: from your computer (needs Node.js)**
```
npm i -g vercel
cd pengu-bio
vercel --prod
```
Log in when it asks, accept the defaults, and it prints your live URL.

## Custom domain
Vercel dashboard > your project > Settings > Domains > Add.

## Editing
- Links: the two `href="https://www.tiktok.com/..."` lines in `index.html`.
- New extension version: replace `pengu-method.zip` and/or `pengu-checker.zip` with the new zip (keep the same names) and redeploy.
- Text: search for `4K` and `120` in `index.html`.
- Profile picture: replace `pfp.png` (keep a square image) and `favicon.png`.
- Typewriter words: the `words` array near the bottom of `index.html`.
