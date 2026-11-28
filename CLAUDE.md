# tristangabl.com

Tristan Gabl's CV in Typst. Content lives in YAML, layout in `.typ`. The short one-page variant was deleted on Tristan's request (it is in git history).

| Variant | Template | Content | Output |
|---|---|---|---|
| default (detailed, multi-page) | `typst/default.typ` | `typst/configuration_default.yml` | `default/cv_tristan_gabl.pdf` |
| HTML (site main page) | `site/build_html.py` | `typst/configuration_default.yml` | `index.html` (CI only) |

Font sizes: `typst/settings.yml`. Headshot: `typst/images/headshot.jpeg`.

## Build

Always rebuild the PDF after any content or layout edit (run from `typst/`):

```sh
typst compile default.typ ../default/cv_tristan_gabl.pdf
```

- "unknown font family: poppins" is expected locally (Poppins not installed); CI installs it from `fonts/`.
- Pass `--font-path ../fonts` to use Poppins locally. On the Pi, typst is the release binary in `~/.local/bin`.

## Deploy

`.github/workflows` builds the PDF on push and deploys to GitHub Pages (`gh-pages`) as
`default/cv_tristan_gabl.pdf`. CI also runs `python3 site/build_html.py cv`, which renders the default YAML as `index.html` (the site's main page, Tristan's choice "for now") plus the headshot. `site/pdf.html` (PDF.js view of the default PDF) and `site/CNAME` (custom domain `tristangabl.com`) are copied to the site root.
- When a YAML field is added or renamed, update `site/build_html.py` too, so the HTML CV keeps matching the PDF. Test locally: `uv run --no-project --with pyyaml python site/build_html.py <scratch dir>`. Commits go directly to `main`.

## Writing CV bullets

- Only claim what the source (repos, reports) supports; flag unverifiable claims (e.g. comparisons or metrics without saved results) instead of writing them.
- Prefer concrete methods and numbers over generic phrases ("good coding practices").
- The HTML site follows `configuration_default.yml` by itself. After a content change, rebuild the PDF and check with `pdftotext` that the change shows.

