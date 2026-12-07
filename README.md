# Adriatec Web

Adriatec Web is the digital studio and web-development business line associated with Adriatec Montenegro. It operates as a distinct service line focused on websites, web development, branding and SEO.

**Live website:** https://web.adriatec.me  
**Parent company:** https://adriatec.me  
**Location:** Bar, Montenegro  
**Contact:** info@adriatec.me

## Project overview

This repository contains the multilingual static website for Adriatec Web.

- English: `/en/`
- Montenegrin: `/me/`
- Turkish: `/tr/`
- The root page redirects visitors to the English page.

## Technology

- HTML5
- CSS
- JavaScript
- Static, server-independent language pages

## SEO and discoverability

- Localized page titles and meta descriptions
- Canonical URLs and language alternates (`hreflang`)
- XML sitemap and robots.txt
- Structured data (JSON-LD)
- Open Graph and Twitter metadata
- `llms.txt` business and service information

## Repository structure

```text
.
├── en/
│   └── index.html
├── me/
│   └── index.html
├── tr/
│   └── index.html
├── media/
│   ├── logo-A.png
│   └── logo-long.png
├── index.html
├── llms.txt
├── multilingual-script.js
├── script.js
├── style.css
├── robots.txt
└── sitemap.xml
```

## Deployment

The contents of this repository are deployed to the document root of `web.adriatec.me`. The live website is hosted separately; this repository is the source-code project.

## Business relationship

Adriatec Web is a separate digital-services business line connected to Adriatec Montenegro. The parent company focuses on smart-home and building technology, while Adriatec Web focuses on digital products and online presence.

## Languages

- English
- Montenegrin
- Turkish