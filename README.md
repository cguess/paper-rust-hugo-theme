# Paper and rust theme (PaperMod overrides)

Drop these into your Hugo site root on top of PaperMod.

- assets/css/extended/custom.css: palette (light/dark), system fonts, 680px measure, pull quote under "## What you heard", Q1/Q2 callout under "## Questions to ask".
- layouts/single.html: PaperMod's single.html with one change: the deck under the title falls back to front-matter `summary`.
- archetypes/posts.md: explainer skeleton. The callout styling keys off those exact headings.
