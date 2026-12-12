# India Day Seoul 2026

Source of the India Day Seoul 2026 pages, live under
**https://ayushpatel.com/india-day-seoul-2026/**.

© Ayush Patel. All rights reserved — see [LICENSE](LICENSE).

## Pages

| Path | URL | Contents |
|---|---|---|
| `vfx/index.html` | `/india-day-seoul-2026/vfx/` | Fun Cinema & VFX Booth |
| `css/bootstrap.min.css` | — | Bootstrap 4 stylesheet used by the page (MIT licence) |

## How it is published

GitHub Pages serves this repository as a *project site*. The account's main
site (`ayush21298.github.io`) owns the `ayushpatel.com` domain, so this
repository is published at `ayushpatel.com/india-day-seoul-2026/` automatically
on every push to `main`.

- The repository must stay named **`india-day-seoul-2026`** — the name is the
  URL path, and the page links to its stylesheet under that path.
- Pages settings: *Deploy from a branch* → `main` → `/ (root)`.
- `robots.txt` lives in the main site repository (crawlers only read the one at
  the domain root). It lists this site's sitemap,
  `/india-day-seoul-2026/sitemap.xml`, which is regenerated on every build.

## Run it locally

With Docker (no local Ruby needed), from the repository root:

```sh
docker run --rm -it -v "$PWD":/site -w /site -p 4000:4000 ruby:3.3 \
  bash -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

Then open http://localhost:4000/india-day-seoul-2026/vfx/.
