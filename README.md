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

For a custom domain, add it under **Project → Settings → Domains** and point the DNS at Vercel.

From the CLI instead:

```bash
npx vercel login
npx vercel --prod
```

### GitHub Pages (fallback)

Also enabled, serving the same branch at `https://ababdulah.github.io/appletto/`. Turn it off under **Settings → Pages** if you only want Vercel.

## Things to fill in

Everything below is placeholder content. Search `index.html` for the text and replace it.

| What | Find | Replace with |
| --- | --- | --- |
| App cards | `App One`, `App Two`, `App Three`, `App Four` | Real app names + descriptions from your Play Store listings |
| Play Store links | `play.google.com/store/apps/developer?id=Appletto` | Your developer page URL, or each app's own listing URL |
| Email | `hello@appletto.com` | Your real contact address (also in `privacy.html` and `terms.html`) |
| Stats | `8+`, `100K+`, `4.5★`, `2025` | Your real numbers — or delete the whole `<div class="stats">` block |
| Site URL | `https://appletto.vercel.app/` | Your domain, in the `canonical` and `og:url` tags |

Add or remove app cards by copying or deleting a whole `<article class="app rv">…</article>` block — the grid reflows on its own.

## Changing the look

The colours and spacing all live in the `:root` block at the top of the `<style>` tag:

```css
--accent:   #00e5a0;   /* primary green */
--accent-2: #5b8cff;   /* secondary blue */
--bg:       #0a0b10;   /* page background */
```

Change those three values and the whole page follows.

## Adding real app icons

Each card uses an inline SVG placeholder. To use a real icon, drop the image into an `assets/` folder and swap the icon block:

```html
<div class="app-icon"><img src="assets/app-one.png" alt="" style="width:100%;height:100%;border-radius:14px"></div>
```

512×512 PNG (the same file you uploaded to Play Console) works well.
