# Alain Garcia

Licensed cruise travel advisor and independent builder of the **Sail From** cruise sites: port guides, sailing schedules, cruise news, and free quote requests for travelers leaving from Florida, Texas, and the Pacific Northwest.

## Sail From cruise sites

- [Sail From Florida](https://sailfromflorida.com) — hub for Florida departures
- [Sail From Miami](https://sailfrommiami.com) — Miami and Fort Lauderdale
- [Sail From Orlando](https://sailfromorlando.com) — Port Canaveral
- [Sail From Tampa](https://sailfromtampa.com) — Tampa
- [Sail From Texas](https://sailfromtexas.com) — Galveston
- [Sail From Seattle](https://sailfromseattle.com) — Seattle, Vancouver, and Alaska sailings

## How I build

- **Static multi-site architecture on Cloudflare Pages.** Each port site is generated from shared templates and structured sailing data with small Python build scripts, then deployed as static pages. Cloudflare Pages Functions handle quote requests, newsletter signups, and reviews.
- **One workflow, many sites.** Shared components (navigation, guides, SEO metadata, sitemaps) are rolled out across all six sites so each port keeps its own content while the experience stays consistent.
- **Grok Bot multi-agent workflows.** A team of AI agents handles research, writing, site updates, publishing checks, and YouTube production, with review steps before anything goes live.

## Public projects

- [cloudflare-pages-multisite-starter](https://github.com/alainsailfrom/cloudflare-pages-multisite-starter) — a generic starter for running several related static sites on Cloudflare Pages from one repository, with SEO, sitemap, and deployment checklists.
