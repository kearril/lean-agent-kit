# Visual Explainer Page

Read this when the user asks to visualize, diagram, or explain a concept, mechanism, paper, diff, or process as a standalone HTML page.

## 1. Ground and structure first

1. Inspect the relevant source material. Separate verified facts from assumptions; never invent missing behaviour.
2. Put spatial relationships (flow, hierarchy, state transition, before/after, sensitivity) into visuals and keep prose short beside them.
3. Lead with the core takeaway. Use concrete titles, real names, interfaces, states, or values instead of generic placeholder labels.

## 2. Build one self-contained HTML file

- **Zero external dependencies**: output a single offline `.html` file using semantic HTML, inline CSS, and inline SVG (no CDN scripts or remote fonts unless explicitly requested).
- **Output location**: save where the user specifies; otherwise resolve and save to the OS temporary directory (Windows `$env:TEMP` / Unix `${TMPDIR:-/tmp}`) as `<topic>-explainer.html` so repositories stay clean.
- **Subject-fitted responsive design**: pick typography, spacing, and a restrained palette suited to the topic rather than a generic dashboard template. Support desktop and narrow mobile widths cleanly without forcing a fixed desktop aspect ratio.
- **Medium & SVG hygiene**:
  - Use inline **SVG** for flows, causal graphs, geometry, and state machines; always set an explicit `viewBox`, generous padding, and short labels (keep long explanations in HTML beside the graphic) so text never clips or overlaps across widths.
  - Use structured **HTML + CSS** for comparisons, timelines, annotated formula/code cards, and worked numerical examples.
- **Progressive staging**: for three or more interacting components, introduce the core loop first and layer additional components or failure modes in stages rather than dumping a wall of boxes.
- **Purposeful interaction only**: add lightweight vanilla JS controls (toggling a condition, stepping stages, adjusting a formula input) *only* when interacting directly teaches a relationship. Ensure keyboard accessibility, visible focus states, `prefers-reduced-motion` support, and text equivalents for key graphics.

## 3. Verify and report

If a browser or rendering tool is available, open the file and inspect both desktop and narrow mobile widths for clipped/overlapping text, contrast, keyboard controls, zero console errors, and factual fidelity—fixing defects before finishing. If no renderer is available, state explicitly that layout rendering was not visually verified.

Return the resolved absolute file path plus a brief note on what the page covers and what was verified.
