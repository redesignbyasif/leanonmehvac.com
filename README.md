# Lean On Me HVAC — Premium Homepage Redesign (Demo)

A custom, conversion-focused homepage redesign for **Lean On Me HVAC** — an owner-led
heating & cooling company (phone **817-240-5239**,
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
- The demo palette is a visual approximation; original brand color codes could not be verified.
- The original logo could not be fetched from the live CDN inside this environment, so the
  brand mark (house + snowflake + flame, per the original logo) was approximated as
  an SVG and the wordmark is rendered with brand typography.
- Photography was generated to match the brand and depicts HVAC work; workers wear a
  "LEAN ON ME HVAC" uniform patch. These are AI-generated illustrations, not actual photographs of the owner or customer projects.
- The service area should be confirmed directly with the business; it is not inferred from the phone area code.

## Local preview
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy (GitHub Pages)
In the repository’s **Settings → Pages**, select **Deploy from a branch**, choose `arena/f77bd320-leanonmehvac-com` and `/ (root)`, then save. Wait for the Pages deployment and open the URL shown in Settings. This demo uses `noindex`.
