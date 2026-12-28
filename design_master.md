# Profile design system

The profile is a GitHub README, not a standalone website. GitHub sanitizes custom CSS and JavaScript in Markdown, so semantic Markdown and image links define the structure, and self-contained SVGs provide visual styling and motion.

## Layout and hierarchy

- Hero: name, product-oriented positioning, one animated statement, credentials.
- Featured SafePrice card spans the available width; the two secondary products share a row on wider containers and wrap at narrower widths.
- No custom layout scripts or external animation services. Native links and details elements remain functional without SVG motion.
- Product descriptions and success hypotheses remain in accessible text or expandable case notes.
- On smaller screens, prioritize left-aligned content, prominent product titles and readable native text. Fixed secondary card widths with GitHub's image max-width allow natural wrapping.

## Visual tokens

| Token | Value | Purpose |
| --- | --- | --- |
| Ink | #113B2C | Primary text on pale glass |
| Muted | #386353 | Secondary copy |
| Forest | #082B21 | Hero surface |
| Mint | #BDF3CF | Hero accent and highlights |
| Accent | #13865A | Product state and directional cues |
| Border | #B9DACA | Subtle outlines |
| Radius | 24 SVG units | Outer card frame |
| Spacing | 12 / 18 / 24 / 30 / 42 | Insets, alignment and component rhythm |

SVG viewBoxes scale proportionally; actual responsive typography and CSS grid cannot be applied to the GitHub page itself. The glass effect uses layered translucent gradients, not a browser backdrop filter.

## Motion

- One-shot stepped hero text reveal, cursor, and line reveal.
- Short card entrance, price-risk indicator, workflow and play-symbol reveals.
- Static defaults remain readable if the renderer disables animation.
- SVG CSS honors `prefers-reduced-motion: reduce` and avoids perpetual motion.

Inspired by the supplied flex-grid-flow design-system guidance: semantic hierarchy, restrained color, consistent spacing, responsive wrapping and reduced-motion support. GitHub profile limitations mean CSS grid/flex tokens and container queries cannot be applied to the host README layout.
