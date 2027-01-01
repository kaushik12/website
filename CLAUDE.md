# CLAUDE.md

Small Jekyll site: a home page and a projects page. `README.md` says which file holds what. Keep it small: no theme gem, no JavaScript, no new plugin without a clear need.

- `_layouts/default.html` is the frame every page shares (head, menu, footer); `_layouts/home.html` is the home page; `_layouts/publication.html` renders one BibTeX entry.
- `projects.html` lists the entries in `_data/projects.yml`.
- The site is served at the root of https://kaushikmohan.org; still pass asset links through `relative_url`.
- Never invent personal details, publications or CV content. Leave a placeholder and ask.
- Check a change with `bundle exec jekyll build`.
