# Firas – personal academic website

Built on the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme and served by GitHub Pages at <https://firaspn.github.io>.

## Where things live

| What | File |
| --- | --- |
| Name, site URL, blog title | `_config.yml` |
| About me + research interests | `_pages/about.md` |
| Profile photo | `assets/img/prof_pic.jpg` |
| Publications | `_bibliography/papers.bib` |
| Research projects | `_projects/*.md` |
| Blog posts | `_posts/YYYY-MM-DD-title.md` |
| Email / GitHub / LinkedIn / X | `_data/socials.yml` |

Search for `TODO` and `PLACEHOLDER` to find everything that still needs your real details.

## Deploying

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds the site and pushes it to the `gh-pages` branch.
One-time setup in the GitHub repo: **Settings → Actions → General → Workflow permissions → Read and write**, then after the first run **Settings → Pages → Source: Deploy from a branch → `gh-pages` / root**.

## Local preview (optional)

Needs Docker: `docker compose up`, then open <http://localhost:8080>.
Or with Ruby 3.3: `bundle install` then `bundle exec jekyll serve` and open <http://localhost:4000>.
