# Academic website

A small [Jekyll](https://jekyllrb.com/) site

- `index.md`: the bio on the home page
- `_bibliography/papers.bib`: publications
- `_data/projects.yml`: the projects page. Add, edit or reorder entries there; images go in `assets/projects/`
- `_config.yml`: name, contact links and site address

Preview locally (Ruby 3.3 or newer) at <http://localhost:4000/>:

```bash
bundle install
bundle exec jekyll serve
```

Every push to `main` publishes the site. This needs one setting, once: Settings > Pages > Source > GitHub Actions.

## Attributions

- Academic website template [al-folio](https://github.com/alshedivat/al-folio)
- favicon created by [riajulislam - Flaticon](https://www.flaticon.com/free-icons/desert)
