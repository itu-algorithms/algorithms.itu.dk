# ITU Algorithms group web pages

The [live version](https://algorithms.itu.dk/) is visible to the world.

## Local development

Use Ruby 3.3 or later and Bundler:

```sh
bundle install
bundle exec jekyll serve
```

Open <http://127.0.0.1:4000/>. Restart Jekyll after editing `_config.yml`.
To check a production build, run `JEKYLL_ENV=production bundle exec jekyll build`.

## Structure

- `index.html` contains the group homepage.
- `_layouts/default.html` contains the document structure, metadata, and page heading.
- `_layouts/redirect.html` serves the seminar and student-project redirects.
- `assets/style.css` handles typography and responsive layout, without Bootstrap or jQuery.
- `font: montserrat` in page front matter loads `assets/montserrat.css`, matching ITU's `--Montserrat` stack. The variable WOFF2 fonts in `assets/fonts/` are copied from `https://itu.dk/fonts/` and distributed under the included SIL Open Font License.
- `_includes/members.html` renders both member lists from `_data/members.yml` and `_data/previous-members.yml`.
- `_data/links.yml` holds the seminar and student-project destinations used by both the homepage and redirects.
- `manuscripts/` contains manuscript files and its existing landing page.
- `url` and `baseurl` in `_config.yml` control production URLs. Internal links use `relative_url`; canonical and sitemap URLs use `absolute_url`.

Generated `_site` directories are ignored. The `github-pages` dependency is retained for compatibility with GitHub Pages builds.

## Adding pages

Create an HTML or Markdown file with front matter:

```yaml
---
layout: default
title: Page title
---
```

The optional `bundle exec rake page name=about.md` command creates a page without overwriting an existing file. `bundle exec rake preview` starts the development server.

## License

[MIT](https://opensource.org/licenses/MIT)
