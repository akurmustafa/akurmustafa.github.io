# akurmustafa.github.io

Source of my personal website, https://akurmustafa.github.io. Pushing to `main` publishes it.

## Layout

- `render_pages/` — templates and the render script
  - `base.html` — shared layout (head, navbar, page column)
  - `<page>_.html`, `blogs/<post>_.html` — content of each page
  - `render_pages.py` — wraps each content file in `base.html`
- `*.html`, `blogs/*.html` at the top level — generated pages
- `blogs/<post>/`, `blogs/common_rust_patterns.html`, `blogs/mel_frequency_generation.html` — standalone posts
  exported from Markdown, Jupyter, or Notion; these are not templated
- `documents/` — CV (`akurmustafa.pdf` is the one linked from the site)

## Note

- Don't edit the generated pages directly. Change the templates under `./render_pages`, or the standalone
  posts under `./blogs`.

## To render pages, run

    python3 render_pages/render_pages.py

Commit the template and the generated page together.

## To add a templated blog post

1. Write the content in `render_pages/blogs/<name>_.html`.
2. Add `blog_post("<name>")` to `PAGES` in `render_pages/render_pages.py`.
3. Add links to it in `render_pages/index_.html` and `render_pages/blog_.html`.
4. Render the pages.

More detail (conventions, known quirks) is in [CLAUDE.md](./CLAUDE.md).
