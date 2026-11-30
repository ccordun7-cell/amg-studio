# AMG Studio — amgstudio.md

Presentation website for **AMG Studio**, a custom furniture workshop in Chișinău, Moldova (kitchens, wardrobes, living rooms, full-home furnishing, delivery across Europe).

**Live:** https://amgstudio.md · Russian version: https://amgstudio.md/ru/

## Features

- Bilingual site: Romanian (default) and Russian, with an RO / RU switch and `hreflang` tags
- Hero slideshow that changes the photo every 4 seconds with a "cabinet doors" transition
- Gallery with 92 projects, category filters, "show more", and a swipeable lightbox
- Phone-only contact flow: call buttons across the page and a sticky call bar on mobile
- Cookie notice and legal pages (Terms, Privacy Policy) in both languages
- SEO: meta and Open Graph tags, `FurnitureStore` structured data with opening hours, `sitemap.xml`, `robots.txt`
- Performance: self-hosted fonts, WebP images with JPG fallback, lazy loading; Lighthouse 97–100 on mobile

## Tech stack

Plain HTML, CSS and vanilla JavaScript — no framework and no build step. Hosted on Netlify (`_headers` sets caching and security headers).

## Structure

```
index.html                  Romanian homepage
ru/index.html               Russian homepage
termeni.html                Terms (RO)        ru/termeni.html           Terms (RU)
confidentialitate.html      Privacy (RO)      ru/confidentialitate.html Privacy (RU)
404.html                    Not-found page
img/full/  img/thumb/       Gallery photos (large and thumbnail, WebP + JPG)
fonts/                      Bodoni Moda and Manrope (self-hosted)
_headers  robots.txt  sitemap.xml
```

## Editing content

- **Contact details, opening hours, offer, reviews:** the `CONFIG` object near the bottom of `index.html` (and `ru/index.html`).
- **Gallery photos:** add the image to `img/full/` (and optionally `img/thumb/`), then add a line to the `GALLERY` list.
- **Hero slideshow:** the `HERO_SLIDES` list.

## Deploy

Drag the folder into Netlify (**Deploys**) or connect this repository; the publish directory is the repository root.

---

Built by **WebHub** (Cristian Cordun).
