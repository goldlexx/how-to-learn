# How to Learn

**An illustrated guide to practical learning techniques, memory and working with information.**

[Open the website](https://goldlexx.github.io/how-to-learn/) · [Русская документация](README.md)

![Project preview](docs/interface.jpg)

## About

How to Learn is a single-page educational project about effective ways to study new topics. It combines concise explanations, illustrations, facts, videos and links to further resources.

## Topics

- Focused and diffuse modes of thinking.
- Active recall and interleaving.
- Common learning illusions and how to check actual understanding.
- The Feynman technique: explaining complex ideas in simple language.
- Books, talks and additional learning resources.

## Technology and structure

- HTML5 and CSS3.
- CSS Grid, Flexbox and media queries for responsive layouts.
- BEM for component and stylesheet organization.
- CSS animations for decorative elements.
- Local images, SVG assets and fonts.

Section styles are stored in `blocks/`; the shared page styles are imported from `pages/index.css`.

## Run locally

No build step or npm dependencies are required.

```sh
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

## Deployment

The static page is published through GitHub Pages. The workflow is located in `.github/workflows/deploy.yml`.

Embedded video content requires access to the external video service.

## Project status

A static educational frontend project. It does not include a backend or user accounts.
