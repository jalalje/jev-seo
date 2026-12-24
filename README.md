# StudyKit Atlas

A lightweight, static digital-product business starter: free study tools and printable planners designed to attract useful search traffic and build an audience before introducing any paid product.

## What's included

- **Homepage:** responsive landing page with a target-grade calculator, focus timer, and weekly planner generator.
- **Printable planner and exam prep pack:** four-page pack for goals, subject tracking, active recall, and weekly review; print directly or save as PDF from the browser.
- **Study guide:** an original beginner-friendly guide to active recall.
- **Privacy and terms pages:** explain that the current tools run locally and do not collect user-submitted study information.
- **SEO basics:** page titles, descriptions, canonical URLs, robots.txt, and sitemap.xml.
- **GitHub Pages workflow:** publishes the contents of the `site/` folder after a push to `main`.

## Preview locally

Open a terminal in the repository and run:

```bash
python -m http.server 8000 --directory site
```

Then open http://localhost:8000.

## Publish

1. In GitHub, open **Settings → Pages** for this repository. This one-time step must be done by the repository owner; the connected automation token cannot create the Pages site.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Push a change to the `site/` folder (or run the workflow manually under **Actions**).
4. When the workflow succeeds, the project site should be available at:
   https://jalalje.github.io/jev-seo/

The first deployment may take a few minutes. Check the Pages deployment job for the exact published URL and status.

## Sensible business roadmap

1. **Validate demand:** share the free planner with a small group of students and ask what would make it more useful. Do not collect sensitive personal information.
2. **Publish helpful content:** add original guides that solve specific study-planning questions. Avoid copied articles, fake reviews, or keyword-stuffed pages.
3. **Create a real paid product only after validation:** for example, a carefully designed printable exam-planning bundle. Keep the basic tools free.
4. **Handle sales properly:** because this project may be operated by someone under 18, any payment processor, store account, business registration, tax handling, customer support, and refunds must be set up and supervised by a parent or legal guardian in line with the relevant platform rules and local law. Do not enter a false age or bypass platform requirements.
5. **Measure before spending:** use free search and feedback tools first. Do not buy ads, domains, courses, or inventory until there is evidence people want the product.

## Important expectations

This is a foundation, not an automatic income source. Search traffic and sales can take months and are never guaranteed. Static tools have low maintenance, but the site still needs useful content, testing, updates, and customer support if paid products are added. No payment integration or personal-data collection is included in this version.

## Project structure

- `site/index.html`
- `site/weekly-planner.html`
- `site/guides/active-recall.html`
- `site/privacy.html`
- `site/terms.html`
- `site/robots.txt`
- `site/sitemap.xml`
- `.github/workflows/pages.yml`
