# Landing page — overrides of MASTER.md

Page: `index.html` (HTML/CSS/JS, no build step).

## Deviations from MASTER
- **Colors:** the "Portfolio Grid" pattern asks for a neutral background so the work stands out.
  So the pink is used as a single accent rather than as a background.
  - Background `#FAFAF7`, text `#0B0B0F`, muted text `#4B5563`, borders `#E4E4DE`
  - Accent `#EC4899` (fills, with dark text on top), accent text `#BE185D` (contrast ≥ 4.5:1)
- **Style:** Exaggerated Minimalism (giant type `clamp(3rem, 9.5vw, 9rem)`, weight 900)
  + Motion-Driven (scroll reveal, marquee, hover), everything turned off with `prefers-reduced-motion`.
- **Typography:** unchanged — Archivo (headings) / Space Grotesk (body).

## Sections
Hero → service marquee → Projects (filterable grid) → Services → Method → Offers → FAQ → Contact (form) → Footer
