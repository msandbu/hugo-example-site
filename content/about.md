---
title: "About"
---

This repository demonstrates how to host a static Hugo website using **GitHub Pages** and **GitHub Actions**.

### How it works

1. Markdown files in `content/` define the pages and blog posts.
2. HTML templates in `layouts/` control the structure and design.
3. `.github/workflows/hugo.yaml` installs Hugo, runs `hugo --gc --minify`, and deploys the `public/` directory to GitHub Pages.
