# Quang Manh Hoang: personal website

Built with the [al-folio](https://github.com/alshedivat/al-folio) template (MIT License, see `LICENSE`).

## Where to edit

| To change | Edit |
| --- | --- |
| Biography, photo, address | `_pages/about.md`, `assets/img/prof_pic.jpg` |
| News | add a file to `_news/` (copy an existing one) |
| Publications | `_bibliography/papers.bib` (`selected = {true}` also shows the paper on the home page) |
| Projects | `_projects/` |
| Blog posts | add `YYYY-MM-DD-title.md` files to `_posts/` |
| CV: education, experience, awards | `_data/cv.yml` |
| Email, Google Scholar, GitHub, LinkedIn, ORCID | `_data/socials.yml` |
| Website address, analytics, site options | `_config.yml` |
| Colors | end of `assets/css/main.scss` |

Two theme files are overridden locally: `_includes/news.liquid` (dates show month and year only) and `assets/css/main.scss`.

## Publishing

Every push to `main` builds and publishes the site through `.github/workflows/deploy.yml`. In the repository's **Settings > Pages**, **Source** must be **GitHub Actions**.

## Moving to a new address

After renaming the GitHub account, rename the repository to `<new-username>.github.io`, then update `url` in `_config.yml`, `github_username` in `_data/socials.yml`, and the GitHub links in `_projects/` and `_bibliography/papers.bib`.

## Local preview

```bash
bundle install
bundle exec jekyll serve
```

Needs Ruby 3.3 and ImageMagick.
