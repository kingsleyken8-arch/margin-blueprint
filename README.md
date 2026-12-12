# Margin Notes Lite, rebuilt by hand

A one-page portfolio for an independent designer, rebuilt from scratch in plain HTML and CSS from the free Margin Notes Lite Framer template by NS. Studio. No framework, no build step: `index.html` is the whole site.

The person, clients and projects are the template's fictional demo content. Project photos go in `img/` as:

- `ordinary-coffee.jpg`
- `lune-skincare.jpg`
- `studio-beton.jpg`
- `form-objects.jpg`

Until a photo is there, its card shows a soft colour panel instead of a broken image.

## Publishing with GitHub Pages

Settings, Pages, Source: Deploy from a branch, Branch: `main`, folder `/ (root)`, Save. The site goes live at https://kingsleyken8-arch.github.io/margin-blueprint/ within a minute or two.

## Before using it for real

- The contact form is not connected to an inbox. Point it at a form service (Formspree, Basin, an n8n webhook) and replace the submit handler at the bottom of `index.html`.
- Fonts load from Google Fonts: Inter (its display optical size stands in for Inter Display) and JetBrains Mono.
