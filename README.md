# Versalo landing page

One page for the fictional Versalo Shopify translation product. Built with Astro as a static site.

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

The production files are generated in `dist/`. The planned host is Netlify. Update the canonical URL and Open Graph image URL in `src/pages/index.astro` if the final Netlify site name differs from `versalo.netlify.app`.

## Included

- Responsive landing page and Starter pricing card.
- Client-side name and email validation with an inline success state.
- `generate_lead` data layer event after valid form submission.
- Title, meta description, Open Graph metadata and canonical link.
- Locally authored SVG Open Graph artwork and favicon.
