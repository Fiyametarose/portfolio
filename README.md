# Fiyametarose Portfolio

Static HTML and shared CSS for the portfolio of Fiyori Zemicheal Teklu.

## Local review

Open `index.html` for the recommended Modern Research Engineer homepage. The Academic Editorial and Technical Midnight previews are in `previews/academic/` and `previews/midnight/`. The five flagship case studies live in `work/`, with additional work in `archive/` and a web CV draft in `cv/`.

For a local HTTP preview that matches the project-site base path, run `python -m http.server 8000` from the parent directory and open the checkout folder at `http://localhost:8000/`. The site requires no JavaScript or build step. Shared layout and palette live in `assets/site.css`; preview-only styles live in `assets/alternatives.css`.

## Deploy after visual and CV approval

Review the local `redesign/research-portfolio` branch, then merge the accepted changes into `main` and push. GitHub Pages publishes the root of `main` at https://fiyametarose.github.io/portfolio/. Leave the preview pages out of the release if they are only needed for review. Confirm the homepage, five case studies, archive, CV, assets, and `sitemap.xml` return HTTP 200.

## Search Console

Add a URL-prefix property for `https://fiyametarose.github.io/portfolio/`. Use the exact HTML verification tag or file supplied by Google, publish it, and verify ownership. Submit `sitemap.xml`, inspect the homepage, request indexing, and monitor Page indexing. The GitHub account page is outside the portfolio property. Host-level robots rules are served at `https://fiyametarose.github.io/robots.txt`.
