# Allington Lab website

Source for the Allington Lab website (Cornell University), built with [Quarto](https://quarto.org) and published with GitHub Pages at <https://labbington.github.io>.

## How it works

- Every page is a plain-text `.qmd` (Markdown) file.
- When anything is pushed to `main`, a GitHub Action (`.github/workflows/publish.yml`) rebuilds the site and publishes it to GitHub Pages. Changes go live in about 1–2 minutes (see the **Actions** tab).
- One-time setup: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
- You do **not** need R or RStudio to make small edits — you can edit files directly on github.com. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Layout

| File / folder | What it is |
|---|---|
| `_quarto.yml` | Site settings and navigation bar |
| `styles.scss` | Colors and fonts |
| `index.qmd` | Home page |
| `people.qmd`, `people/current/`, `people/alumni/` | People page (one file per person) |
| `research.qmd` | Research themes and projects |
| `field-sites.qmd`, `data/field-sites.csv` | Interactive map of field sites |
| `publications.qmd` | Publications |
| `news.qmd`, `news/posts/` | Lab news (one folder per post) |
| `equity.qmd` | Equity & inclusion statement |
| `join.qmd` | Opportunities |
| `images/` | Photos (keep each under ~500 KB) |

## Working locally in RStudio

1. Clone this repo **outside of Box/Dropbox/OneDrive** (e.g. `~/GitHub/`); sync services can corrupt git folders.
2. Open `labbington.github.io.Rproj`.
3. Preview the site: **Build → Render Website**, or in the Terminal run `quarto preview`.
4. Commit and push from the Git pane. The site rebuilds automatically.

## Custom domain (when ready)

To serve the site at allingtonlab.com: in **Settings → Pages**, enter the custom domain, then update the domain's DNS records as GitHub describes. Do this only once the new site is ready to replace the old one.
