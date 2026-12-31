# Academic website

A one-page [Jekyll](https://jekyllrb.com/) site with three tabs: about, publications and CV.

| To change                                | Edit                               |
| ---------------------------------------- | ---------------------------------- |
| Name, email, Google Scholar, web address | `_config.yml`                      |
| Bio, affiliation, photo                  | `index.md` (photo goes in `assets/`) |
| Publications                             | `_bibliography/papers.bib`         |
| CV                                       | replace `assets/cv.pdf`            |
| Colors and spacing                       | `assets/style.css`                 |

Preview locally (Ruby 3.3 or newer) at <http://localhost:4000/website/>:

```bash
bundle install
bundle exec jekyll serve
```

Every push to `main` publishes the site. This needs one setting, once: Settings > Pages > Source > GitHub Actions.
