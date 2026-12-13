# Agent Notes

- This is a static single-page site: `index.html` is the app entrypoint and contains the markup plus inline CSS.
- There is no package manifest, lockfile, build step, test runner, formatter, or linter in the repo.
- Assets live in `images/`; `index.html` references paths such as `images/Color%20Badge.svg` and `images/Color%20Tree.png`, so preserve URL encoding for filenames with spaces.
- External styling comes from Bootstrap 5.3.3 via jsDelivr and Libre Bodoni and Merriweather via Google Fonts; there is no local CSS bundle.
- Theme colors are documented in `README.md` and defined as CSS custom properties in `index.html`; prefer semantic variables such as `--color-primary` over raw hex values for site styling. Raw hex values are acceptable for non-theme values such as SRM beer color badges.
- The page contains a hero, Styles Brewed, Awards and Events, and a footer. Beer cards include an SRM badge, description, and brewing specifications; some link to Brewfather recipes.
- Awards and Events cards are maintained directly in `index.html`, in reverse chronological order. Events, awards, and competition entries share this list.
- When adding a competition, follow an existing `event-card` and include the date, competition or organizer, beer entered, and an `Upcoming` or result badge as appropriate. Link the beer to its Brewfather recipe and the BJCP style name and code to the relevant guideline when available.
- Include the brewed recipe PDF in `documents/` and link it from the competition card when available. The competition cards use `beer-specs` for batch-specific ABV, OG, FG, IBU, fermentation, hops, and malts or grains; use the actual entered batch's data rather than copying the general Styles Brewed values. Do not invent missing results, measurements, or links.
- Automated deployment via GitHub Actions (`.github/workflows/deploy.yml`) triggers on push to `main`; uses OIDC to assume an IAM role for S3 + CloudFront.
- `robots.txt`, `sitemap.xml`, `images/`, and `documents/` are deployed alongside `index.html`. The sitemap has no `<lastmod>` dates so they never go stale.
- Manual fallback: `make deploy` still works locally using an AWS CLI profile.
- Deployment documentation and IAM setup instructions are in `DEPLOY.md`.
- For verification, open `index.html` directly or serve the repo root with a simple static server; no repo command exists for local preview. Check any new recipe PDF links resolve to files in `documents/`.
