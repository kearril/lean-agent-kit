# Visual Explainer Page

Read this when the user asks to visualize, diagram, or explain a concept, architecture, paper mechanism, diff, or process as a standalone HTML page.

## 1. Ground and structure first

1. Inspect the relevant source material (code, spec, paper, notes, or prior context). Separate verified facts from assumptions; never invent missing behaviour.
2. Decide which relationships actually benefit from visuals (flow, hierarchy, state transition, before-and-after, comparison, or sensitivity) and which belong in short prose.
3. Lead with the core takeaway. Keep a tight set of sections where each section explains one concrete part, using specific names, paths, interfaces, states, or real values rather than generic labels.

## 2. Build a single self-contained HTML file

- **Single offline file**: output one self-contained `.html` file using semantic HTML, inline CSS, and inline SVG. Avoid external CDN scripts, web fonts, or runtime dependencies unless the user explicitly asks for them.
- **Output location**: save where the user specifies; otherwise pick a clear, non-intrusive filename (`<topic>-explainer.html` in the current directory or OS temp directory when inside a clean repo you should not dirty) and report the resolved path.
- **Subject-fitted design**: choose typography, spacing, and a restrained color palette that suit the topic instead of defaulting to a generic dashboard or slide template. Support readable desktop and narrow mobile widths without forcing a fixed desktop aspect ratio.
- **Right medium per visual**:
  - Use inline **SVG** for architectures, flows, causal graphs, geometry, and state machines.
  - Use structured **HTML + CSS** for side-by-side comparisons, timelines, annotated code/formula cards, and worked numerical examples.
  - Keep diagram labels short and place explanatory text beside—not crammed inside—the graphic.
- **Progressive staging**: when a system has three or more interacting components, build the diagram in stages (introduce the core loop first, then layer additional components or failure modes) so the reader never confronts a wall of boxes at once.
- **Purposeful interaction only**: add lightweight vanilla JS controls (e.g., toggling a condition, stepping through stages, tweaking a formula parameter, or switching before/after states) *only* when interacting directly teaches a relationship. Ensure controls are keyboard-accessible with visible focus states, respect `prefers-reduced-motion`, and provide text equivalents for meaningful graphics.
- Skip decorative charts, gratuitous gradients, icons, or animations that do not clarify the source material.

## 3. Verify before handing over

If a browser or rendering tool is available in the current environment, open the generated HTML file and inspect it at both desktop and narrow mobile widths:

- No clipped, overlapping, or overflowing text or SVG labels.
- Clear contrast, legible typography, and intact layout at both widths.
- Interactive controls work via keyboard and produce zero console errors or failed requests.
- Every factual claim, label, and number matches the source material.

Fix any defects found before returning the file. If no browser or renderer is available, state explicitly that layout rendering was not visually verified. Return the resolved file link and a brief summary of what the page covers and what was verified.
