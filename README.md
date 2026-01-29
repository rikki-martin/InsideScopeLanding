# Insidescope DFW Landing Page

This repo is a simple static HTML landing page for Insidescope DFW.

## Run locally

From the repo root:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

## Deploy (simple options)

- **Netlify**: drag-and-drop this folder (or connect the repo). Publish directory: root.
- **Vercel**: deploy as “Other” / static; output is `index.html` at the repo root.
- **GitHub Pages**: set Pages to deploy from the `main` branch root (or `/docs` if you later move it).

## Accessibility + SEO

- Keep one `<h1>` and use `<h2>` for sections.
- Keep button/link labels descriptive.
- Update the `<title>` and meta description in `index.html` as the copy evolves.
