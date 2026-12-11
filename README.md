# Sanidhya Anand — academic website

Static HTML/CSS for GitHub Pages. No dependencies or build step.

## Publish
1. Create a public repository named `sanidhyaanand.github.io` under your GitHub account.
2. Upload the contents of this folder (not the enclosing folder) to the `main` branch, including `.nojekyll`.
3. In Settings → Pages, select Deploy from a branch, `main`, `/ (root)`, and Save.
4. Visit https://sanidhyaanand.github.io after deployment.

## Local preview
Run `python3 -m http.server 8000` from this folder, then visit http://localhost:8000.

## Before publishing
- Review biography and proposal summary. The original PDF is intentionally excluded because it contains a student ID.
- Add a verified academic email to `contact/index.html` if desired.
- Review project descriptions; private IMF code is not copied or exposed. Make that repository public only when authorized, then update the Projects page.
- After edits, keep `llms.txt`, `llms-full.txt`, and metadata in sync. If using a different domain, update canonical URLs, sitemap, and text files.
