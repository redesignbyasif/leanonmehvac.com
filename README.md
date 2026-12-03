# Lean On Me HVAC — Premium Homepage Redesign (Demo)

A custom, conversion-focused homepage redesign for **Lean On Me HVAC** — an owner-led
heating & cooling company serving the Dallas–Fort Worth Metroplex (phone **817-240-5239**,
owner **Joshua Wilcoxson**).

This is a **static demo redesign** built directly from the existing business website.
It is intentionally set to `noindex` so it does not compete with the live production site
in search results.

## Tech stack
- HTML5 · CSS3 · Vanilla JavaScript (no frameworks, no build step)
- Mobile-first, fully responsive (360 → 1440px+)
- Static assets only — GitHub Pages ready
- Brand fonts: **Montserrat** (headings) + **Manrope** (body)

## Structure
```
.
├── index.html
├── assets/
│   ├── css/style.css
│   ├── js/script.js
│   ├── images/        (hero, about, work photography)
│   └── logo/logo.svg  (recreated brand mark: house + snowflake + flame)
├── README.md
└── .nojekyll
```

## Sections
Sticky nav · Hero · Trust bar · About (owner-led) · Services · Why choose us ·
Featured work · Process · Service area · Reviews · FAQ · Final CTA · Footer ·
floating call button + back-to-top.

## Notes on assets
- The original logo could not be fetched from the live CDN inside this environment, so the
  brand mark (house + snowflake + flame, per the original logo) was faithfully recreated as
  an SVG and the wordmark is rendered with brand typography.
- Photography was generated to match the brand and depicts HVAC work; workers wear a
  "LEAN ON ME HVAC" uniform patch. These are illustrative for the demo, not claimed as
  specific customer projects.

## Local preview
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy (GitHub Pages)
Push to the repository; enable **Pages** from the branch root (`/`) and open the published URL.
