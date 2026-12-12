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
| **Publications list** | **Google Doc only** — see [Updating publications](#updating-publications) below. Do **not** hand-edit [`_pages/publications.md`](_pages/publications.md). |
| Teaching entries | [`_teaching/`](_teaching/) or [`_pages/teaching.md`](_pages/teaching.md) |
| Images | [`images/`](images/) |
| Downloadable files | [`files/`](files/) |

After changing `_config.yml`, restart the local Jekyll server if one is running.

## Updating publications

**Audience:** humans and AI coding agents (Cursor, Codex, Claude, Copilot, etc.).

### Source of truth

| Role | Location |
|------|----------|
| **Only file humans edit** | Google Doc: [LV_publication_list](https://docs.google.com/document/d/1ez02sR4cy6iYLs9GYb5zmpRQGEMCD2KV2b54JQH5fF0/edit) (id `1ez02sR4cy6iYLs9GYb5zmpRQGEMCD2KV2b54JQH5fF0`) |
| Toolchain (private) | [`lvanfretti/publications-toolchain`](https://github.com/lvanfretti/publications-toolchain) |
| Generated site page | [`_pages/publications.md`](_pages/publications.md) in **this** repo (opened via PR — never the place to add new papers by hand) |
| Generated LaTeX / BibTeX | `generated/` inside the private toolchain repo |

Do **not** use Docs-to-Markdown. Do **not** maintain a separate BibTeX/BibBase list as a second source of truth. Optional `.bib` output is generated from the Doc.

Supported link kinds on each entry (as labeled in the Doc): publisher / DOI, author’s copy on the university server, ResearchGate, arXiv, pre-print, SSRN, download, code.

### Procedure for an AI agent (or human)

1. Confirm the user has already updated the Google Doc (or update it only if they asked you to and you have Doc access).
2. Trigger sync in the **private** toolchain repo (not this website repo):
   - Open https://github.com/lvanfretti/publications-toolchain/actions/workflows/sync-publications.yml
   - **Run workflow** on branch `main`
   - Leave **Open/update a PR on ALSETLab.github.io with publications.md** enabled (`true`)
3. Wait for the workflow to finish. It should:
   - Export the Google Doc via a service account
   - Commit refreshed `generated/publications.{tex,bib,json}` on the toolchain `main`
   - Push a branch and open (or update) a PR on **this** repo that changes only `_pages/publications.md`
4. Review that PR on https://github.com/ALSETLab/ALSETLab.github.io/pulls — spot-check newest entries and link labels — then merge into `master`.
5. After Pages deploy, verify https://alsetlab.github.io/publications/

If the workflow pushes a website branch but PR creation fails (transient GitHub API errors), open a PR from the sync branch to `master` yourself (branch names may look like `chore/publications-sync-YYYYMMDD` or `cursor/publications-sync-*`).

### Required secrets (toolchain repo only)

Configured under https://github.com/lvanfretti/publications-toolchain/settings/secrets/actions — **not** in this website repo:

| Secret | Purpose |
|--------|---------|
| `GOOGLE_SERVICE_ACCOUNT_JSON` | Full Google Cloud service-account JSON; Drive API enabled; Doc shared with the service-account email as **Viewer** |
| `WEBSITE_REPO_TOKEN` | Fine-grained PAT (or equivalent) with **Contents: read/write** and **Pull requests: read/write** on `ALSETLab/ALSETLab.github.io` |

Optional variables on the toolchain repo: `PUBLICATIONS_DOC_ID`, `WEBSITE_REPO` (defaults are the Doc id above and `ALSETLab/ALSETLab.github.io`).

### Agent constraints

- Do **not** copy the publications toolchain into this website repository.
- Do **not** rewrite `_pages/publications.md` from memory or Scholar scrapes; always regenerate from the Google Doc via the toolchain.
- Do **not** paste service-account keys or PATs into git, issues, or chat logs.
- Local dry-run (if you have the toolchain clone): `pip install -e .` then `python -m pubsync.cli --html path/to/export.html --out out` or `--document-id …` with Google credentials.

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
