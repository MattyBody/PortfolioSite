# Apollo Data Group — marketing site

Read this before making changes. It's the persistent context for this repo.

## What this is

The public marketing site for Apollo Data Group, at `apollodatagroup.com`. Static site, built with Eleventy (11ty) — Markdown/Nunjucks source, plain HTML output, no server or database.

It is **not** the product. The product — **Strategy Deployment Planner** — is a separate Django app on Railway, at `app.apollodatagroup.com`, with its own repo. This site only markets it and links to it — never merge the two, never add auth, sessions, or a database here.

## Commands

```
npm install     # first time only
npm run dev     # local dev server at localhost:8080, live-reloads
npm run build   # builds to _site/ — this is what Cloudflare Pages runs
```

## Deployment

Push to `main` on GitHub → Cloudflare Pages auto-builds (`npm run build`, output dir `_site`) and deploys to `apollodatagroup.com`. No manual deploy step. Don't push to `main` directly for anything you're not sure about — use a branch and check the Cloudflare preview URL it generates on the PR.

## Structure

```
src/
  _includes/
    base.njk      — shared <head>, wraps every page
    nav.njk        — top nav — the ONLY place nav links live
    footer.njk      — footer — mirrors nav.njk, keep both in sync
  css/styles.css     — all design tokens and styling, single file
  static/            — favicon etc., copied through as-is
  index.njk           — home
  product.njk          — product page
  about.njk             — about page
  contact.njk            — contact page
  docs/
    index.md             — docs landing, lists other docs pages
    getting-started.md     — first docs article
```

Every page's front matter needs `layout: base.njk`, `title`, `description`, `permalink`. Pages with real page-design (home, product) are `.njk` for full markup control. Docs content is `.md` — prose that will grow over time, wrapped in `<div class="prose">...</div>` (see existing docs files for the exact blank-line pattern markdown-it needs around raw HTML — copy it, don't improvise a new one).

## Adding or changing pages

- New top-level page → new file in `src/`, front matter as above, then add the link to **both** `nav.njk` and `footer.njk`.
- New docs page → new `.md` file in `src/docs/`, add a card for it to the list in `src/docs/index.md`.
- Don't create a login/auth form on this site. The nav's "Log in" always links straight to `https://app.apollodatagroup.com` — that's intentional, not a placeholder.

## Design system — read before touching CSS

Direction is a "board-paper" register, not a generic SaaS look — deliberate, because the audience (PMO leads, school governors) reads risk registers and RAG board packs for a living. Tokens live at the top of `src/css/styles.css`:

- `--paper` / `--ink` — cool document-grey background, navy-ink text. Not warm cream, not near-black.
- `--assured` (muted green) / `--amber` (muted clay) — used only where they mean something (a real status, a real distinction), never as decoration.
- `--font-display` (Fraunces, serif, headings) / `--font-body` (DM Sans — same face the app UI uses) / `--font-mono` (IBM Plex Mono — clause numbers, tags, data-ish labels).

**The signature element is the clause rail** — `.clause` sections with a `§ 0N` number in the margin, styled via `.clause__number`. Only use it where sections genuinely run in a real sequence (like the home and product pages do). Don't add it to a page just for visual consistency — that defeats the point of it.

If you're asked to restyle something, stay inside this system rather than introducing new colours/fonts. If a real redesign is wanted, that's a conversation to have explicitly, not a drive-by change.

## Copy and tone

Plain, direct, board-paper register — short sentences, no hype, no filler adjectives. Strategy Deployment Planner is **pre-revenue**: never add customer counts, logos, testimonials, or "trusted by" language that isn't true yet. If asked to add social proof, push back and ask what's actually true to say instead.

**Product name:** Strategy Deployment Planner. The company is Apollo Data Group — keep those distinct. Don't call the product "Apollo" or refer to a "portfolio governance platform" or "governance layer" — that was the previous product framing and has been wound back. If you find leftover copy using that framing anywhere, flag it, don't leave it.

**Tagline:** "Efficiency through Simplicity" — the site doesn't try to be a full project-management tool; it stays at the portfolio level.

**The two headline capabilities**, in order of emphasis:
1. **Canvas view** — the whole portfolio laid out visually, phased over time. Close in spirit to a Gantt chart, so never claim "no Gantt charts" as a differentiator — that line is retired. Describe it as a portfolio-level visual layout instead.
2. **Resource loading** — team-level capacity, not individual time tracking. Never describe it as timesheets, individual hours, or per-person tracking — that's a real distinction to hold, not just a phrasing preference.

**Still true and still worth saying:** no task management — no subtasks, no assignees, no due-date chasing. That line survives the repositioning even though "no Gantt charts" doesn't.

## Known open items

- `src/contact.njk` — the form posts to a Formspree placeholder (`YOUR_FORM_ID`). Needs a real Formspree form ID, and the `mailto:hello@apollodatagroup.com` fallback needs to be a real inbox.
- `src/static/favicon.svg` — placeholder mark, swap when there's a real logo.
- `docs/getting-started.md` is a stub outline, rewritten for the Canvas View / Resource Loading positioning but not confirmed against the actual product UI or workflow — check it against how setup really works before treating it as accurate, not just before expanding it.
- The `.grid` / `.tag` feature-card component (colour-dot cards) in `styles.css` was originally built to represent real RAG status (self-reported vs validated) — that distinction no longer applies. Don't reuse it decoratively for arbitrary content; either give it a new meaning that's actually true, or leave it unused.

## Guardrails

- Don't touch anything under the `app.` subdomain or the Django app's repo from here — different codebase, different deploy.
- Don't add analytics, tracking scripts, or third-party embeds without asking first.
- Don't change the Cloudflare Pages build settings (build command / output directory) without asking — that's infrastructure, not content.
