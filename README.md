# Sanidhya Anand

[Academic website](https://sanidhyaanand.github.io/) built with static HTML and CSS.

## Preview locally

Run `python3 -m http.server 8000 --bind 127.0.0.1` from the repository root
and open [the local site](http://127.0.0.1:8000/). Links and styles use root-relative paths.

## Editing

Edit `index.html` for the homepage or the corresponding folder’s `index.html`
for Research, Projects or Contact. All pages share `style.css`.

Keep page descriptions and the text summaries in `llms.txt` and `llms-full.txt`
in sync with content changes. Update navigation and `sitemap.xml` when adding
or moving a page.

## Publishing

The GitHub Pages source is intended to be the root of `main` in
`sanidhyaanand/sanidhyaanand.github.io`. Keep `.nojekyll` in the root.
No build step is required.
