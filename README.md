# ALSETLab.github.io

Website for **ALSETLab** — Prof. [Luigi Vanfretti](https://faculty.rpi.edu/luigi-vanfretti)'s research group and laboratory at [Rensselaer Polytechnic Institute](https://www.rpi.edu/) (RPI), Troy, NY.

**Live site:** [https://ALSETLab.github.io](https://ALSETLab.github.io) (also [ALSETLab.com](http://ALSETLab.com))

This site is built with [Jekyll](https://jekyllrb.com/) using the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template, customized for ALSETLab content (lab pages, publications list, recruiting, consulting, software, etc.).

## Editing content

| What | Where |
|------|--------|
| Site-wide settings (title, author sidebar, analytics, URL) | [`_config.yml`](_config.yml) |
| Top navigation links | [`_data/navigation.yml`](_data/navigation.yml) |
| Home page and other static pages | [`_pages/`](_pages/) |
| Teaching entries | [`_teaching/`](_teaching/) |
| Images | [`images/`](images/) |
| Downloadable files | [`files/`](files/) |

After changing `_config.yml`, restart the local Jekyll server if one is running.

## Local preview

Requires Ruby (≈3.1+), Bundler, and Node.js.

```bash
bundle install
npm install -g uglify-js
# main.min.js is not committed; build it the same way CI does:
uglifyjs assets/js/plugins/jquery.greedy-navigation.js assets/js/_main.js assets/js/theme.js -c -m -o assets/js/main.min.js
bundle exec jekyll serve
```

Then open [http://localhost:4000](http://localhost:4000).

Docker is also supported via `Dockerfile` / `docker-compose.yaml` from the Academic Pages template.

## Deployment (GitHub Pages)

Production builds use **GitHub Actions** ([`.github/workflows/jekyll.yml`](.github/workflows/jekyll.yml)), matching current Academic Pages.

In the repository **Settings → Pages**:

1. Set **Source** to **GitHub Actions** (not “Deploy from a branch”).
2. Pushes to `master` build and deploy the site.

The previous “legacy” branch-based Pages build is no longer what Academic Pages expects.

## Template updates

Theme/layout/CSS/JS come from [academicpages/academicpages.github.io](https://github.com/academicpages/academicpages.github.io). ALSETLab-specific Markdown, navigation, images, and `_config.yml` values should be preserved when upgrading the theme again.

A tagged snapshot of the site **before** the 2026 template refresh is available as GitHub Release [`snapshot-pre-template-update-2026-12-12`](https://github.com/ALSETLab/ALSETLab.github.io/releases/tag/snapshot-pre-template-update-2026-12-12).

## License

Theme code follows the Academic Pages / Minimal Mistakes MIT license (see [`LICENSE`](LICENSE)). Site content (pages, images, publications text) remains ALSETLab’s.
