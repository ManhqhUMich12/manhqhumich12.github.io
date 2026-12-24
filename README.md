# Quang Manh Hoang: personal website

Built with the [al-folio](https://github.com/alshedivat/al-folio) template (MIT License, see `LICENSE`).

## Where to edit

| To change | Edit |
| --- | --- |
| Biography, photo, address | `_pages/about.md`, `assets/img/prof_pic.jpg` |
| News | add a file to `_news/` (copy an existing one) |
| Publications | `_bibliography/papers.bib` (`selected = {true}` also shows the paper on the home page) |
| Projects | `_projects/` |
| Hobbies | `_data/hobbies.yml`; put photos (`.jpg`, `.png`) in `assets/img/photography/` |
| Blog posts | add `YYYY-MM-DD-title.md` files to `_posts/` |
| CV: education, experience, awards | `_data/cv.yml` |
| CV PDF, linked at the end of the CV page | `assets/pdf/Quang_Manh_Hoang_CV.pdf` (replace it, keep the name) |
| Email, Google Scholar, GitHub, LinkedIn, ORCID | `_data/socials.yml` |
| Website address, analytics, site options | `_config.yml` |
| Colors | end of `assets/css/main.scss` |

Two theme files are overridden locally: `_includes/news.liquid` (dates show month and year only) and `assets/css/main.scss`.

## Publishing

Every push to `main` builds and publishes the site through `.github/workflows/deploy.yml`. In the repository's **Settings > Pages**, **Source** must be **GitHub Actions**.

## Moving to a new address

Update `url` in `_config.yml`, `github_username` in `_data/socials.yml`, and the GitHub links in `_projects/` and `_bibliography/papers.bib`.

## Local preview

```bash
bundle install
bundle exec jekyll serve
```

Needs Ruby 3.3 and ImageMagick.
