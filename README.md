# RJ Solutions LLC Website

A lightweight, responsive three-page website for RJ Solutions LLC, built with semantic HTML5 and Bulma CSS.

The visual system is based on the supplied RJ Solutions business cards: deep navy, water teal, leaf green, warm paper tones, rounded lettering, and a handwritten accent. The card logo was isolated into a transparent web asset for use throughout the site.

## Pages

- Home
- Services
- Contact Us

## Technology

- Semantic HTML5 pages
- Bulma 1.0.4 from the official recommended CDN
- Project-local responsive theme CSS
- No JavaScript dependency

## Project structure

```text
.
├── index.html
├── services.html
├── contact.html
└── assets
    ├── css/styles.css
    └── images
        ├── rj-logo.png
        └── og-preview.png
```

## Local preview

Serve the repository root with any static file server, then open the local URL.

For example:

```sh
python3 -m http.server 8080
```

## Release status

Pre-alpha. See `VERSION` and `CHANGELOG.md` for release history.
