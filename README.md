# Appletto — company website

One-page website for **APPLETTO (SMC-PRIVATE) LIMITED**, a software company that makes Android apps.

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

The words are in `index.html`, one `<section>` per screen: the opening, what CardSweep shows, your data, free and Pro, and work with us. Only list apps that are live, and only state facts the app or Play Console can back up. The free and Pro table has to match the paywall in the app.

The card statement in the opening is an example. Its eight marked charges are the same eight as in the app screen beside it, and they add up to the same $114.95. Keep them in step if you change the screen.

The contact email is in `index.html`, `privacy.html` and `terms.html`. The site address is in the `canonical` and `og:` tags.

## Changing the look

The colours are at the top of [`site.css`](site.css), next to the few parts that are special to this site. [`legal.css`](legal.css) styles the privacy and terms pages.

`kit/` holds the shared layout, button and motion files. Leave those as they are and override them in `site.css`.

## Screens

`assets/cardsweep-*.webp` are the top parts of the Play Store screenshots, 688 pixels wide. `assets/share.jpg` is the picture shown when someone shares a link to the site.
