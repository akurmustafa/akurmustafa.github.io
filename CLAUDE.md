# CLAUDE.md

Personal website of Mustafa Akur, served by GitHub Pages from the `main` branch of
`akurmustafa/akurmustafa.github.io` at https://akurmustafa.github.io. Pushing to `main` publishes.

Plain static HTML (Bootstrap 4.6 from a CDN). There is no build system, package manager, or test
suite; the only tooling is one dependency-free Python script.

## Two kinds of pages

### 1. Templated pages (generated, do not edit the output)

`render_pages/render_pages.py` wraps a content fragment in the shared layout:

    render_pages/base.html + render_pages/<name>_.html  ->  <name>.html

- `base.html` holds the `<head>`, navbar, and Bootstrap column wrapper. Placeholders are `{{home_class}}`,
  `{{nav_items}}`, `{{column_class}}`, `{{content}}`, `{{bottom_spacing}}`.
- `<name>_.html` is a fragment only (no `<html>`/`<body>`), indented 8 spaces to match its position in `base.html`.
- The `PAGES` list in the script decides what is rendered, with per-page column width, highlighted navbar
  entry, and trailing blank space. `NAV_ITEMS` defines the navbar; commented-out entries are hidden on purpose
  (Publications, Blog, About are currently hidden, though their pages still exist).
- Blog posts (`blog_post(...)` in `PAGES`) get the column class `col-12 post` instead of a width-based one. The
  `.post` rules in the `<style>` block of `base.html` give them a narrow, centered reading column with larger
  text and line spacing; change the look of all templated posts there, not in the fragments.
- Generated outputs: `index`, `about`, `blog`, `contact`, `publications`, `recommendations`, `resume`, and
  `blogs/{thinking_outside_the_box,you_gotta_have_steel_in_the_wall,kral_ciplak,maniler,iran_izlenimleri,kucuk_adam,glass_ceiling}.html`.

Render (from the repo root; the script resolves its own paths, so any cwd works):

    python3 render_pages/render_pages.py

Generated files are committed. After changing a template, re-render and commit the fragment and the output
together. The committed outputs are currently in sync with the templates, so a re-render should only produce
diffs for what you changed; an unexpected diff means someone edited an output by hand.

### 2. Standalone posts (exported, self-contained, not templated)

These live under `blogs/` with their own inline CSS and no site navbar. They are not in `PAGES`:

| Post | Produced by |
| --- | --- |
| `blogs/query_optimization_*/` (`.md` source + `.html` + `images/`) | VS Code Markdown Preview Enhanced export |
| `blogs/common_rust_patterns.html` | Markdown Preview Enhanced export (no `.md` kept) |
| `blogs/mel_frequency_generation.html` | Jupyter nbconvert export |
| `blogs/abd_izlenimleri/` (`.html` + `images/`) | Notion export |

Edit the `.md` where one exists and re-export; otherwise make small edits to the HTML directly. Do not try to
reformat these files (they are large, minified exports).

## Adding a blog post

Templated (short prose or poems):
1. Create `render_pages/blogs/<slug>_.html` (start with `<h1>Title</h1>`, 8-space indent).
2. Add `blog_post("<slug>")` to `PAGES` in `render_pages.py`.
3. Link it in both `render_pages/index_.html` (the "Blogs" section, newest first, `<b> YYYY-MM-DD </b>` prefix,
   Turkish posts suffixed `(Turkish)`) and `render_pages/blog_.html` (under the English or Türkçe heading).
4. Re-render.

Standalone: put the export in `blogs/<slug>/` with its images, then do steps 3 and 4.

Talks, publications, and patents are also dated lists in `render_pages/index_.html`, newest first.

## Things to know

- Links: `base.html` uses root-absolute navbar links (`/index.html`) so they work from `blogs/`. Fragments use
  links relative to the output file's location (`./blogs/x.html` from root pages).
- `documents/akurmustafa.pdf` is the CV linked from the home and resume pages. To update the CV, replace that
  file; the dated PDFs next to it are old versions.
- `personal.html` and `render_pages/personal_.html` are legacy: not in `PAGES`, not linked, and not in the
  current layout. Its content moved to `recommendations`. Leave it alone unless asked.
- `render_pages/blogs/*.pages` are Apple Pages drafts of posts (binary). Some are unpublished. Don't modify them.
- The three `query_optimization_*` HTML exports reference KaTeX CSS through a local `file:////Users/...` URL,
  which is dead on the live site (only matters if a post uses math). `common_rust_patterns.html` uses the CDN
  URL and shows the fix.
- `_config.yml` sets a Jekyll theme, but every page is complete HTML, so Jekyll only affects Markdown files.
  This file and `README.md` are listed under `exclude` there, so they are not published on the site (they are
  still visible in the GitHub repo, so keep private notes out of them). Add any new top-level Markdown file to
  that list unless it should be published.
- Content is in English and Turkish. Files are UTF-8; preserve Turkish characters (ç, ğ, ı, İ, ö, ş, ü).
- The local checkout sits in `~/projects/personal_github/github_page`. The sibling `query_engine/` and
  `test_notebook/` directories are separate, unrelated repos.
