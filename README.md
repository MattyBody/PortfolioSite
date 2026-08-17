# Apollo Data Group — marketing site

Static site built with Eleventy (11ty). Markdown/Nunjucks in, plain HTML out — no framework, no server needed to run it.

## 1. Run it locally (optional, but worth doing once)

You need Node.js installed. Then, from this folder:

```
npm install
npm run dev
```

This opens the site at `http://localhost:8080` and rebuilds automatically as you edit files.

## 2. Push it to GitHub

```
git init
git add .
git commit -m "Initial site"
```

Create a new empty repo on GitHub (no README/gitignore — you already have files), then:

```
git remote add origin https://github.com/YOUR_USERNAME/apollo-site.git
git branch -M main
git push -u origin main
```

## 3. Connect it to Cloudflare Pages

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Pick this repo.
3. Build settings:
   - **Framework preset:** Eleventy
   - **Build command:** `npm run build`
   - **Build output directory:** `_site`
4. Deploy. You'll get a `something.pages.dev` URL immediately — check it loads properly before the next step.
5. In the Pages project → **Custom domains** → add `apollodatagroup.com` (and `www.apollodatagroup.com` if you want that to work too — redirect one to the other, don't run both as live).

From here on, every `git push` to `main` redeploys the live site automatically.

## 4. Turn the contact form on

The form on `/contact/` posts to Formspree, a free service that handles static-site form submissions without you needing a backend.

1. Sign up at [formspree.io](https://formspree.io) (free tier is fine).
2. Create a form, point it at the inbox you want submissions to land in.
3. Copy the form ID it gives you.
4. In `src/contact.njk`, replace `YOUR_FORM_ID` in the `action="https://formspree.io/f/YOUR_FORM_ID"` line with it.
5. Commit and push — the live form updates on the next deploy.

Until you do this, the form won't submit anywhere — use the `mailto:` link on that page in the meantime, and update it to your real address.

## Maintaining the site

**Editing a page:** each page is one file in `src/` — `index.njk` (home), `product.njk`, `about.njk`, `contact.njk`, and `docs/index.md` + `docs/getting-started.md`. Edit the text, commit, push. Live in under a minute.

**Adding a new page:** create a new `.njk` or `.md` file in `src/`, give it front matter like the others (`layout: base.njk`, `title`, `permalink`), then add a link to it in `src/_includes/nav.njk` and `src/_includes/footer.njk` — those two files are the only place navigation is defined, so every page picks it up automatically.

**Adding a new docs page:** drop a new `.md` file in `src/docs/`, and add a card for it in the list in `src/docs/index.md`.

**Changing colours/fonts/spacing:** all in `src/css/styles.css`, under `:root` at the top for colours and fonts.

**Favicon:** `src/static/favicon.svg` — a placeholder mark, swap it for a proper logo whenever you have one.
