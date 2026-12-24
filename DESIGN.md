---
name: Tariq Dwekat portfolio
colors:
  white: "#ffffff"
  ink: "#111a16"
  muted: "#526059"
  line: "#dbe2de"
  green: "#0b5d41"
  green-deep: "#08452f"
  green-wash: "#e8f2ed"
  on-green: "#cfe5da"
typography:
  family: Schibsted Grotesk (variable, self-hosted in assets/fonts)
rounded:
  control: 8px
  photo: 12px
---

# Design

The conventional engineer portfolio, chosen on purpose and executed cleanly: white ground, one green, a portrait, a short pitch, then work in reverse chronological order.

- **Colour:** green is the only accent. It marks the job title, links, buttons and bullets, and fills the contact section that closes the page. Secondary text is `muted` on white and `on-green` on green.
- **Type:** one family. Hierarchy comes from size and weight. Large headings are tightened to at most -0.035em. Body text stays within 44rem.
- **Layout:** 1120px page. Work rows put dates and place in a side column, which moves above the company name below 640px. Skills are a definition list, not tags.
- **Motion:** the portrait opens once on load. Nothing else animates in, and reduced-motion settings are respected.
- **Avoid:** a second accent, card grids for work, labels above headings, large standalone statistics.
