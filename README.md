# Appletto — company website

One-page website for **APPLETTO (SMC-PRIVATE) LIMITED**, a software company building mobile apps for Android and iOS.

It is a static site — [`index.html`](index.html) plus [`privacy.html`](privacy.html) and [`terms.html`](terms.html) — with no build step, no dependencies and no framework. Open it in a browser to view it, edit it in any text editor, and host it anywhere that serves static files.

## Deploying

### Vercel (primary)

Import the repo once and every push to `main` redeploys automatically:

1. [vercel.com/new](https://vercel.com/new) → **Import Git Repository** → `ABAbdulah/appletto`
2. Framework preset: **Other**. Leave the build command and output directory empty — the site is already static.
3. **Deploy**

Settings live in [`vercel.json`](vercel.json): a few standard security headers. Keep `cleanUrls` off, because it redirects the `.html` file Google Search Console uses for verification.

`googlef22a252c8edf53a6.html` is that verification file. Do not delete or rename it, or the site loses verification.

`app-ads.txt` lets AdMob verify our apps. AdMob looks for it on the website named in each app's Play listing, so if the domain changes, update the listing too.

For a custom domain, add it under **Project → Settings → Domains** and point the DNS at Vercel.

From the CLI instead:

```bash
npx vercel login
npx vercel --prod
```

### GitHub Pages (fallback)

Also enabled, serving the same branch at `https://ababdulah.github.io/appletto/`. Turn it off under **Settings → Pages** if you only want Vercel.

## Editing the content

Each app is one `<article class="app app-wide rv">…</article>` block in `index.html`, with its icon and screenshot in `assets/`. Only list apps that are live, and only use numbers you can show in Play Console.

The contact email is in `index.html`, `privacy.html` and `terms.html`. The site address is in the `canonical` and `og:url` tags.

## Changing the look

The colours and spacing all live in the `:root` block at the top of the `<style>` tag:

```css
--accent:   #00e5a0;   /* primary green */
--accent-2: #5b8cff;   /* secondary blue */
--bg:       #0a0b10;   /* page background */
```

Change those three values and the whole page follows.

## Adding an app

Copy the CardSweep `<article>`, put a 192×192 icon and a phone screenshot in `assets/`, and link the button to the app's own Play listing.
