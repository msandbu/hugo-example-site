# Hugo Example Site

An example static website built with [Hugo](https://gohugo.io/) and deployed automatically to **GitHub Pages** via GitHub Actions.

- **Live site:** https://msandbu.github.io/hugo-example-site/
- **Deployment workflow:** `.github/workflows/hugo.yaml`

## Project Structure

- `hugo.toml` — Site configuration and navigation menus
- `content/` — Markdown content (`_index.md`, `about.md`, and `posts/`)
- `layouts/` — Minimal custom Hugo HTML templates
- `static/css/style.css` — Light/dark responsive stylesheet
- `.github/workflows/hugo.yaml` — Builds with Hugo and publishes to GitHub Pages on push to `main`

## Local Development

Install [Hugo](https://gohugo.io/installation/) and run:

```bash
hugo server -D
```
