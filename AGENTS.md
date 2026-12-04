# jvinodraj.github.io

Static personal portfolio hosted on GitHub Pages. Pure HTML/CSS/JS — no build step, no package manager, no framework, no CI, no tests.

## Site structure
- `index.html`, `about.html`, `projects.html`, `blog.html`, `resume.html`, `contact.html` — main pages
- `the-heart-doesnt-lie.html`, `heat-impact-analysis.html`, `opencode-first-look.html` — blog posts
- `prayer/my-prayer-poster.html` — standalone page
- `assets/site.css`, `assets/site.js`, `assets/analytics.js`, `assets/favicon.svg` — shared assets
- `assets/images/` — images (`medium/` subfolder)
- `sitemap.xml`, `robots.txt` — SEO

## Developer commands
There are none. No `npm`, `make`, build script, or test suite exists.

- **Preview locally**: open any `.html` file in a browser, or serve the folder (e.g. `python -m http.server` or `npx serve`).
- **Deploy**: push to `master`. GitHub Pages serves from the root of `master` — no deploy config to change.
- **Links between pages**: relative (e.g. `href="projects.html"`). Internal anchors use `#id`.

## Conventions
- Theme toggle: `data-theme` on `<html>` (`light`/`dark`), persisted in `localStorage` as `theme`. CSS respects `prefers-color-scheme` when no `data-theme` set. See `assets/site.js`.
- Analytics: Google Analytics property `G-8DNMPT9Z2Q` via `assets/analytics.js` (included on every page with `defer`). Random per-browser `user_id` stored in `localStorage` as `ga_user_id`.
- Resume "Print / Save as PDF" uses `@media print` in `assets/site.css` (hides header/footer/nav, opens `details`).
- Canonical/OG URLs point to `https://jvinodraj.github.io/`. Keep `rel="canonical"` and `og:url` consistent on any new page.
- External links use `target="_blank" rel="noopener noreferrer"`.
- Skip link: `.skip` anchors to `#main`; every page has `<main id="main">`.

## What to avoid
- Don't add a build step, bundler, or package manager — this is a plain static site.
- Don't commit `node_modules`, lockfiles, or dist output (none exist).
- Don't change `theme-color` or canonical URLs without updating all pages.
