# emanueleiaccarino.github.io

Source code of my **personal website and portfolio**, built with [Quarto](https://quarto.org/) and published on GitHub Pages through GitHub Actions.

🌐 **Live site:** <https://emanueleiacca.github.io/emanueleiaccarino.github.io/>

---

## Stack

| Layer | Tool |
|---|---|
| Static site generator | Quarto (`project: type: website`) |
| Computation in pages | R (knitr), only in `academic/sapienza/index.qmd` |
| Theme | Bootstrap via Quarto, customised in `styles.scss` |
| Icons | `quarto-ext/fontawesome` extension (`_extensions/`) |
| CI / hosting | GitHub Actions → GitHub Pages (`.github/workflows/publish.yml`) |

## Repository structure

```
.
├── _quarto.yml                 # site config: navbar, footer, theme, SEO
├── styles.scss                 # custom theme (palette, fonts, components)
├── index.qmd                   # home (about "jolla" template)
├── about.qmd                   # personal background and artwork
├── cv.qmd  + CV_Iaccarino_*.pdf  # CV page; PDFs compiled from the LaTeX source (industry and research versions)
├── competitions.qmd  certifications.qmd
├── academic/                   # one folder per institution, one .qmd per course
├── projects.qmd                # grid listing of projects/
├── projects/<slug>/index.qmd   # one folder per project (kebab-case slug)
├── research.qmd                # grid listing of research/ (old URL publications.html redirects)
├── research/<slug>/index.qmd
├── images/                     # shared images
├── _extensions/                # Quarto extensions
└── .github/workflows/          # build & deploy pipeline
```

Build output (`_site/`) and Quarto caches (`.quarto/`, `*_files/`) are **not** versioned.

## Local development

Requirements: [Quarto](https://quarto.org/docs/get-started/) ≥ 1.5 and R with `rmarkdown`, `knitr`, `tibble`.

```bash
quarto preview      # live-reload dev server
quarto render       # full build into _site/
```

## Deployment

Every push to `main` triggers `.github/workflows/publish.yml`, which renders the site and deploys `_site/` to GitHub Pages.
Pull requests run the same build without deploying, so a broken render is caught before merge.

> One-time setting: **Settings → Pages → Build and deployment → Source: _GitHub Actions_**.

## Adding content

- **New project / research write-up:** create `projects/<slug>/index.qmd` (or `research/<slug>/`) with `title`, `description`, `date`, `categories`, `image` in the front matter, and put the image next to it. The listing pages pick it up automatically.
- **Use kebab-case folder names** (no spaces): they become the page URLs.
- **Internal links:** link to the `.qmd` file with a relative path (e.g. `../../projects/snake-curriculum-learning/index.qmd`); Quarto rewrites it to the right URL.

## Credits

- [mcanouil/awesome-quarto](https://github.com/mcanouil/awesome-quarto) for inspiration
- UCSB MEDS — ["Creating Quarto Websites"](https://ucsb-meds.github.io/creating-quarto-websites/)
- **New page:** add it inside one of the navbar menus (`portfolio` or `education`) in `_quarto.yml` rather than as a new top-level item, so the navbar stays short.
