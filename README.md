# Minho Jeong

Personal academic website built with Jekyll.

**[chessjeong.github.io](https://chessjeong.github.io/)**

## Local development

Requires Ruby 3.3 and Bundler.

```sh
bundle install
bundle exec jekyll serve --livereload
```

Open [localhost:4000](http://localhost:4000). Restart the server after changing `_config.yml`.

## Editing content

| Content | Location |
| --- | --- |
| Biography, contact details, education, and experience | `_data/profile.yml` |
| Publications | `_publications/` |
| Projects | `_data/projects.yml` |
| Background rows, order, and box colors | `_data/background_sections.yml` |
| Homepage layout | `index.html` |
| Styles | `assets/css/stylesheet.css` |
| CV | `assets/files/minho-jeong-cv.pdf` |

The design follows [Jon Barron's website](https://github.com/jonbarron/website): one
column, no navigation bar. The homepage lists every publication; set `selected: true`
in a publication's front matter to highlight it in yellow.

Publication labels use `pub_type` and `pub_number` in front matter. Types are
`conference` (`C`), `technical_report` (`T`), and `arxiv_preprint` (`P`), defined in
`_data/publication_types.yml`. Assign each new publication the next unused positive
number within its type; keep existing numbers unchanged. Labels appear on the
Publications page; the homepage hides them. Classify technical reports as `T` even when
hosted on arXiv, and conference papers as `C` even when an arXiv version exists.
Venue information appears below the authors. Use `pub` for the venue name,
`pub_date` for the year, and optional `pub_track` for a track such as `Main Conference`.
Append `*` to an author name to mark equal contribution. The note reads
"equal contribution" unless the publication sets `eq_contrib_label`, for example
`Core Model Development`.

## Deployment

Pushes to `main` build and deploy the site to GitHub Pages. Pull requests run the build without deploying.

To check the build locally:

```sh
bundle exec jekyll build
```

Based on [luost26/academic-homepage](https://github.com/luost26/academic-homepage). See [LICENSE](LICENSE).
