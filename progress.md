# NepaliFx progress

## 2026-12-31 · Product directory

- Added UK Test Path alongside Sulav Yatra and LenDen Notes. Kept the existing #now anchor and the LenDen Notes privacy URL.
- Added three static product pages with official links, FAQs, breadcrumbs, related products, canonical URLs, social metadata and JSON-LD. Listed all five indexable routes in sitemap.xml. The existing robots.txt already points to it.
- Added 404.html, README.md and AGENTS.md. Kept plain HTML, shared CSS and vanilla JS. Improved reduced-motion support and visibility without JavaScript.
- Checked all four external product destinations (HTTP 200), 75 local URL references, sitemap coverage, JavaScript syntax and JSON-LD. Chrome checks passed at 320, 390, 768, 1000 and 1440 pixels with reduced motion enabled.
- Release checks remaining at commit time include production routing and the host’s 404 response. Replace the LenDen Notes launch link when an official download is available.

## 2026-12-31 · Product styling and deployment checks

- Verified the first deployment of fc9e560. The live HTML, CSS, JS, sitemap, robots.txt and custom 404 matched the release. The www hostname did not resolve.
- Reproduced missing product layout rules with the previous stylesheet. Versioned shared CSS and JS references to refresh cached assets.
- Chrome checks at 390 and 1440 pixels passed for all three products with versioned URLs and stale unversioned files. Checked menu visibility, FAQ keyboard interaction, JSON-LD, canonicals and 75 local references.
- Verify versioned references after the next Coolify deployment.
