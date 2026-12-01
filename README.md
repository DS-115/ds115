# DS 115: Exploring Data Science — course home

This is the course-home website for **DS 115: Exploring Data Science**, a six-lecture course. It links to the six lecture sites:

| # | Lecture | Site | Repository |
|---|---------|------|------------|
| 1 | What is Data Science, and why is it so broad? | https://DS-115.github.io/ds115-lecture-1/ | `DS-115/ds115-lecture-1` |
| 2 | From Observations to Answers | https://DS-115.github.io/ds115-lecture-2/ | `DS-115/ds115-lecture-2` |
| 3 | Data Science in the Workplace | https://DS-115.github.io/ds115-lecture-3/ | `DS-115/ds115-lecture-3` |
| 4 | Academic Pathways | https://DS-115.github.io/ds115-lecture-4/ | `DS-115/ds115-lecture-4` |
| 5 | Building Your BYU Experience | https://DS-115.github.io/ds115-lecture-5/ | `DS-115/ds115-lecture-5` |
| 6 | Where Can Data Science Take Me? | https://DS-115.github.io/ds115-lecture-6/ | `DS-115/ds115-lecture-6` |

## What's in this repository

- `index.qmd` — the course home page (Quarto).
- `site.css` — a little styling for the course home.
- `.github/workflows/quarto-github.yml` — builds and publishes the site.

## View it locally

Install [Quarto](https://quarto.org), then from this directory:

```sh
quarto render
```

Open `docs/index.html` in a browser, or use `quarto preview` to watch changes.

## How it's published

The GitHub Actions workflow renders the site on every push to `main` and deploys the output to the `gh-pages` branch. In the repository's GitHub Pages settings, choose **Deploy from a branch** → `gh-pages` → `/`.

## Taking the course over (handover notes)

1. Each lecture site is an independent Quarto website in its own repository — open the lecture's `README.md` for what's in that repository and how to edit it.
2. Lecture slides are `.qmd` files using Quarto's Reveal.js output. Presenter notes open with `S` while presenting.
3. Shared look: lectures 1–4 and 6 use the same `theme.scss` course theme and `slides/_metadata.yml` deck defaults. Lecture 5 keeps the styling that shipped with it (`site.css`, `slides.css`).
4. Cross-links use the published `DS-115.github.io` URLs. If a lecture number or title changes, update the matching links in the neighboring lectures' `index.qmd` files and in this repository's `index.qmd`.
5. To change the course home, edit `index.qmd` here and push.
