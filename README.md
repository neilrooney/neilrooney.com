# neilrooney.com

Source code for Neil Rooney's personal website at [neilrooney.com](https://neilrooney.com/).

The site is a minimalist static profile page built with plain HTML and CSS. It requires no package manager, build step, or runtime dependencies, and deploys directly to Cloudflare Pages.

## Key Features

- **Zero dependencies and no build step:** Plain HTML and CSS served directly from the repository root.
- **Fast static assets:** Self-hosted `Inter` WOFF2 fonts with `preload` hints and responsive WebP profile images (`srcset` and `fetchpriority="high"`).
- **Structured metadata:** Aligned canonical URL, Open Graph and Twitter Card tags, `sitemap.xml`, and `ProfilePage` + `Person` JSON-LD structured data.
- **Security and crawl controls:** Cloudflare Pages response headers in [`_headers`](_headers), a custom `noindex` [`404.html`](404.html) page, and an explicit Google- and Apple-only allowlist in [`robots.txt`](robots.txt).

## Getting Started

### Prerequisites

- Git
- Python 3 (or any static HTTP server)

### Preview Locally

Clone the repository and serve it from the repository root:

```bash
git clone https://github.com/neilrooney/neilrooney.com.git
cd neilrooney.com
python3 -m http.server 8000
```

Open `http://localhost:8000/` in a browser. Do not open [`index.html`](index.html) via `file://`, because root-relative asset paths expect an HTTP server.

Check these paths during manual verification:

- `http://localhost:8000/` — home page
- `http://localhost:8000/404.html` — custom 404 page
- `http://localhost:8000/robots.txt` — crawler directives
- `http://localhost:8000/sitemap.xml` — XML sitemap

> Local static servers do not apply Cloudflare Pages [`_headers`](_headers). Verify production headers after deployment.

### Project Structure

| Path | Purpose |
| --- | --- |
| [`index.html`](index.html) | Home page, metadata, and `ProfilePage`/`Person` JSON-LD |
| [`404.html`](404.html) | Custom Cloudflare Pages 404 page (`noindex`) |
| [`css/main.css`](css/main.css) | Shared stylesheet and responsive layout |
| [`_headers`](_headers) | Cloudflare Pages security, preload, and indexing headers |
| [`robots.txt`](robots.txt) | Crawler rules and sitemap pointer |
| [`sitemap.xml`](sitemap.xml) | Canonical URL index for search engines |
| `fonts/` | Self-hosted `Inter` WOFF2 font files |
| `images/` | Responsive WebP profile images |
| [`AGENTS.md`](AGENTS.md) | Repository conventions and change checklist |

### Deployment

Cloudflare Pages deploys the site automatically when changes merge into `main`. Confirm the production branch and zone cache settings in Cloudflare Pages before making release-sensitive changes.

## Getting Help

- Review [`AGENTS.md`](AGENTS.md) for repository conventions and metadata alignment rules.
- Open an issue on [GitHub Issues](https://github.com/neilrooney/neilrooney.com/issues) to report a broken link, layout issue, or header problem.
- See the [Cloudflare Pages documentation](https://developers.cloudflare.com/pages/) for `_headers` syntax and deployment behaviour.

## Maintainer & Contributing

This project is maintained by [Neil Rooney](https://github.com/neilrooney).

To propose a change:

1. Create a feature branch from `main`.
2. Keep public-facing copy in British English and keep metadata aligned across [`index.html`](index.html), [`robots.txt`](robots.txt), and [`sitemap.xml`](sitemap.xml).
3. Open a pull request against `main` for review.

## Acknowledgements

The original version of this site was based on work by [Leah Culver](https://github.com/leah/leah.github.io).
