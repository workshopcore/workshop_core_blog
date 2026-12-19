# Tu Taller blog (blog.tutaller.com.ar)

Hugo site with the `ananke` theme (a git submodule: never edit `themes/`; override in `layouts/` and `assets/`). Deployed to GitHub Pages by `.github/workflows/` on push to `main`, with Hugo 0.152, so avoid features newer than that. `public/` is gitignored build output.

`marketing/` (Instagram tooling and content) is gitignored and has its own `marketing/CLAUDE.md`.

## Content rules

The product facts and copy rules live in `../workshop_core/CLAUDE.md` (section "Copy rules"). They apply here too:

- **Multi-rubro:** write for talleres, estudios y espacios de clases (cerámica, yoga, pilates, arte, música, idiomas, danza…). Ceramics is only the initial niche, and "gimnasio" is at most one example among several.
- **No unverified numbers:** no market stats, no-show or retention rates, ROI, invented "casos reales". Use examples labeled as examples, or templates where readers fill in their own numbers ("hacé la cuenta con tus números").
- **Only claim features the app has today.** Check the list in `workshop_core/CLAUDE.md` or the API. For example, there are no automatic reminders, no cancel-by-email and no attendance or no-show tracking. General advice ("mandá un recordatorio el día anterior") is fine as long as it doesn't say Tu Taller does it.
- **Real prices only:** free up to 30 students, then $30.000 and $45.000 ARS per month. No "solicitar demo" or "consultoría": the CTA is creating a free space at https://tutaller.com.ar.
- No years in titles ("Guía 2024"), no visible "**Keywords**:" lines.
- When you substantially edit a post, keep its file name, so the URL doesn't change, and add or update `lastmod`.
- In 2026-12 these posts were rewritten under these rules:
  - `insights-01-gimnasios-tradicionales`
  - `insights-02-costo-no-digitalizar`
  - `tips-01-reducir-ausentismo`
  - `blog-01-beneficios-digitalizacion`

  Other posts (e.g. `blog-02-gestionar-turnos-reservas`) were not fully reviewed yet.

## SEO: keep this working

- Every post ends with `layouts/partials/cta-tutaller.html` (included from `layouts/_default/single.html`), and the nav has a "Probá Tu Taller gratis" button. Both link to the landing, which has almost no inbound links, so don't remove them.
- Those buttons use the `.wc-cta-btn` class (white text). The theme's `.white` class is forced dark in `assets/ananke/css/custom.css`.
- Tag and category pages are `noindex` and left out of the sitemap via `cascade` in `content/tags/_index.md` and `content/categories/_index.md`. Search Console had them as "crawled, not indexed". Posts stay indexable.
- `static/robots.txt` allows everything and points to `/sitemap.xml`.

## Verify

The snap-packaged `hugo` can't write to `/tmp`. Build into `public/`:

```
hugo --environment production --cleanDestinationDir -d public
```

Then check the post HTML, `public/sitemap.xml` and `public/robots.txt`.
