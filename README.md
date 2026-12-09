# Minho Jeong

Personal academic website built with Jekyll and the [al-folio](https://github.com/alshedivat/al-folio) theme.

**[chessjeong.github.io](https://chessjeong.github.io/)**

## Local development

Requires Ruby 3.3 and Bundler.

```sh
bundle install
bundle exec jekyll serve --livereload
```

Open [localhost:4000](http://localhost:4000). Restart the server after changing `_config.yml`.
If the build fails with `invalid byte sequence in US-ASCII`, set a UTF-8 locale first
(`export LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8`).

## Editing content

| Content | Location |
| --- | --- |
| Biography, subtitle, and profile photo | `_pages/about.md`, `assets/img/prof_pic.jpg` |
| Publications | `_bibliography/papers.bib` |
| CV (the CV nav item opens this PDF) | `assets/files/minho-jeong-cv.pdf` |
| Social links | `_data/socials.yml` |
| Venue badge colors | `_data/venues.yml` |
| Site settings, name, and theme options | `_config.yml` |

Most of the theme (layouts, styles, scripts) lives in the `al_folio_core` gem and other
`al_*` gems pinned in `Gemfile.lock`. A local file with the same path overrides the gem's copy.
Site-specific CSS goes in `_sass/_custom.scss`. A page's `nav_url` front matter makes its navbar
item link straight to a file; `_pages/cv.html` uses it for the CV PDF. After `bundle update`, run
`bundle exec al-folio upgrade overrides audit` to check the overrides listed in `.al-folio-overrides.yml`.

### Publications

Each BibTeX entry in `_bibliography/papers.bib` becomes one item on the Publications page,
grouped by year.

- `selected = {true}` features the entry on the homepage.
- `abbr` sets the badge (`ICML`, `WSDM`, `Tech Report`, `arXiv`). Badge colors in `_data/venues.yml` mark the
  venue type (conference, preprint, tech report) and feed the legend in `_includes/pub_legend.liquid`;
  give a new conference the `*conference` color.
- Buttons: `arxiv` (an arXiv ID) gives **Paper**, `code` gives **Code**, and `weights` (model
  checkpoints, e.g. Hugging Face) gives **Weights**. These labels come from the local
  `_layouts/bib.liquid` override, which also drops al-folio's Abs and Bib buttons.
- `abstract` is kept as metadata but not shown.
- Append `*` (equal contribution) or `†` (core model development) to an author's last name,
  and spell out the mark in `note`, which appears below the venue line.
- Technical reports use `@techreport`; `_includes/hook/bib.liquid` prints them as "Technical Report".
- No entry sets `month`: the site shows only the year.

## Deployment

Pushes to `main` build and deploy the site to GitHub Pages through
`.github/workflows/pages.yml`. Pull requests run the build without deploying.

To check the build locally:

```sh
bundle exec jekyll build
```

Based on [al-folio](https://github.com/alshedivat/al-folio). See [LICENSE](LICENSE).
