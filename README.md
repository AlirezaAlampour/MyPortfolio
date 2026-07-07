# Roadcase — Landing Page

A single-page landing site for **Roadcase**, a one-time desktop app that cleans
up Rekordbox libraries and preps a gig-ready USB.

Built to the **DECK** design system (Rekordbox × Apple × Calligraphy): dark
canvas, one Pioneer-blue accent, amber reserved for the waveform and warnings,
Pinyon Script used only as a flourish, and a multi-band waveform as the
signature element.

## Publishing with GitHub Pages

The site is a static `index.html` at the repository root and is ready to serve.

1. Push this branch and merge it to your default branch (`main`).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*.
4. Choose the `main` branch and the `/ (root)` folder, then **Save**.
5. The site publishes at `https://<username>.github.io/<repo>/`.

A `.nojekyll` file is included so GitHub Pages serves the files as-is without
Jekyll processing.

## Files

- `index.html` — the landing page (self-contained: styles and scripts inline).
- `.nojekyll` — disables Jekyll processing on GitHub Pages.
