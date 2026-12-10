# Photo Engine — website

Public photographer website built on [Photo Engine](https://github.com/photo-engine). It is the "theme": the design and pages, while all content comes from the [api](https://github.com/photo-engine/api).

> **Status:** work in progress. The repository is being set up; the sections below describe the planned design.

## How it works

- The site is **fully static**. Next.js builds every page in both languages into HTML at build time.
- At build time the site reads published content from the api's public endpoints.
- When the photographer publishes changes in the [admin](https://github.com/photo-engine/admin), the api calls a deploy hook and the site is rebuilt in about a minute or two.
- Photos are not part of the build: pages link to image variants served from Cloudflare R2 through a CDN, with `srcset` for responsive sizes.
- The contact form is a small Cloudflare Worker next to the static files.

## Pages (v1)

- **Home** — one photo, name, one line, menu.
- **About**
- **Portfolio** — photo series by genre, each with its own page.
- **Prices** — fixed packages.
- **Contacts** — contacts, social links and a short message form.
- **Privacy**

Planned later: a gallery of best single works and sales of digital files and prints.

## Languages and SEO

- English and Ukrainian, each at its own URL (`/en/...`, `/uk/...`) with `hreflang` tags; `/` redirects to a language.
- Meta tags and Open Graph images, `sitemap.xml`, `robots.txt`, Schema.org markup.
- Cookie-free analytics, so no cookie banner.

## Tech stack

| Area | Choice |
|---|---|
| Language | TypeScript |
| Framework | Next.js, static export (`output: 'export'`) |
| API client | Types generated from the api's OpenAPI spec (`openapi-typescript`) |
| Hosting | Cloudflare Workers (static assets) |

## Getting started

Setup instructions will be added together with the first code.

## Related repositories

- [api](https://github.com/photo-engine/api) — the engine
- [admin](https://github.com/photo-engine/admin) — admin panel

## License

The **code** in this repository is licensed under [MIT](LICENSE).

The **photographs and texts** shown on the website are not part of this repository and are not covered by the MIT license: © Polina Prokofieva, all rights reserved.
