# Établi website

Source of <https://etabli-dev.github.io/website/>: a static Hugo site with its
own templates and stylesheet and no theme module. The only script is the
cookie-free Plausible statistics snippet served from the maintainer's own
analytics server; there are no third-party requests.

## Build locally

Requires Hugo extended ≥ 0.146 (CI pins 0.169.0) and Python 3.

```sh
hugo server                                  # preview at http://localhost:1313/website/
hugo --gc --minify --panicOnWarning          # production build into public/
python3 tools/check_links.py public /website/
```

Pushes to `main` build, check internal links and deploy to GitHub Pages
(`.github/workflows/pages.yaml`). Pull requests build and check without
deploying.

## Layout

```
content/outils/       one page per tool; every tool is shown as coming soon
content/privacy/      one privacy page per app, served at /privacy/<slug>/
content/bientot.md    the "coming soon" page; entries come from site-data/bientot.yaml
site-data/familles.yaml   the four tool families and their order
site-data/bientot.yaml     earlier-stage tools without a page (name and summary only)
site-data/principes.yaml   short principles on the home page
layouts/              templates (home, section, page, outils/page, 404)
assets/css/main.css   the only stylesheet; light and dark follow the system
static/icons/         app tiles: the one-line icon family of the Établi
                      design repository; the coming-soon tiles are drawn with
                      the same generator
static/images/        mark, favicons and the social preview image
tools/check_links.py  internal link and anchor check for the built site
```

A tool's front matter sets `family`, `icon`, `summary`, `etymology`,
`platforms`, `stack` and `licence`. Every tool is labelled coming soon; the
site links to no source repositories, release pages or app documentation sites.
A privacy page sets `app`, `tool` (the tool page), `summary`, `lede` and
`checked` (the date it was checked against the app's source code).

When a tool from `site-data/bientot.yaml` gets a page, remove it there and add
the page under `content/outils/`.

`content/impressum.md` and `content/datenschutz.md` hold the Impressum and
privacy notice.

## Licence

Proprietary, all rights reserved. See [LICENSE](LICENSE). Third-party
components keep their own licences. Versions published before 22 November 2026
remain available under their earlier licence (MIT).
