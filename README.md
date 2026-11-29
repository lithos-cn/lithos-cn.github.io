# lithos-cn.github.io

Personal site of Li Lushi — BEng student at UESTC and the University of Glasgow.
Bilingual: English at `/`, Chinese at `/zh/`. Built with Jekyll and the Minimal
Mistakes theme, published to GitHub Pages by GitHub Actions on every push to `main`.

## Layout

| Path | Contents |
| --- | --- |
| `index.html` | Home page; the text itself lives in the pages below |
| `_pages/` | Posts and projects pages, one file per language |
| `about.md`, `about-en.md` | About page (Chinese and English) |
| `_posts/` | Blog posts; each post has a Chinese and an `-en` English file sharing one `permalink` and `page_id` |
| `_data/en/`, `_data/zh/` | Navigation and site strings per language |
| `_layouts/`, `_includes/` | Theme overrides, including the language switcher and SEO tags |
| `assets/`, `images/` | Stylesheets and images (`assets/synth-demo.html` is the playable synth) |
| `_config.yml` | Site settings, theme, plugins, polyglot language list |

To add a post, create `_posts/YYYY-MM-DD-slug.md` and `_posts/YYYY-MM-DD-slug-en.md`
with the same `permalink` and `page_id`, `lang: zh` and `lang: en` respectively.

## Local preview

Needs Ruby 3.2+ and Bundler (the CI build uses Ruby 3.2; no Ruby is installed on
the current Windows machine, so a local preview has not been verified there).

```bash
bundle install
bundle exec jekyll serve
```

The site is then served at http://localhost:4000.

## Deployment

`.github/workflows/jekyll-gh-pages.yml` builds with `JEKYLL_ENV=production` and
deploys to GitHub Pages on every push to `main`. Build output (`_site/`) is never
committed.
