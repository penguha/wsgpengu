# wsgpengu bio link

A single static page (no build step). Files:

- `index.html` the page (HTML, CSS and JS in one file)
- `pfp.png`, `favicon.png` your profile picture and tab icon
- `vercel.json` security headers and image caching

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
- Links: the three `href="https://www.tiktok.com/..."` lines in `index.html`.
- Text: search for `4K` and `120` in `index.html`.
- Profile picture: replace `pfp.png` (keep a square image) and `favicon.png`.
- Typewriter words: the `words` array near the bottom of `index.html`.
