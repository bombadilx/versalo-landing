# Versalo landing page

One page for the fictional Versalo Shopify translation product. Built with Astro as a static site and deployed to GitHub Pages.

## Live site

https://bombadilx.github.io/versalo-landing/

## Run locally

```sh
npm install
npm run dev
```

Astro serves the page at `http://localhost:4321`.

## Build for deployment

```sh
npm run build
npm run preview
```

The production files are generated in `dist/`. Pushing to `main` runs the GitHub Actions workflow in `.github/workflows/deploy.yml` and deploys the static build.

## Included

- Responsive landing page and Starter pricing card.
- Client-side name and email validation with an inline success state.
- `generate_lead` data layer event after valid form submission.
- Title, meta description, Open Graph metadata and canonical link.
- Locally authored SVG Open Graph artwork and favicon.
