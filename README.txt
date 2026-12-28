Redlight Redlight Brewpub
https://red-light-brewpub.webflow.io/
Webflow publication date 28 December 2026 at 20:10:28 UTC

Extract the whole ZIP. Open index.html to preview the site. To share age verification across pages, use VS Code Live Server or run python -m http.server 8000 in the Redlight folder and visit http://localhost:8000/.

The six HTML pages in this folder use relative links and local assets. The local copy removes integrity and crossorigin attributes for local file previews. Custom code, including the age gate, is embedded in the HTML. Site styles are in assets under the filename containing webflow.shared.

original/ contains the unchanged staging HTML, CSS, sitemap and robots file. The Elfsight loader is also backed up there. The preview retains the hosted Elfsight integration. sources.json maps CDN addresses to downloaded assets.

External widgets, social feeds and ordering require their online services. This is the public front end. It does not include a Webflow Designer project, unpublished assets, CMS database or server-side services.
The local Webflow script uses saved badge images. Its unchanged copy is in original/.
