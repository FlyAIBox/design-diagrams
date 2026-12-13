# SVG and PNG Production

Read this reference before creating or substantially revising a Source SVG.

## Canvas Profiles

Use a stable viewBox and export the PNG Preview directly from it.

| Profile | Recommended viewBox | 2× PNG |
| --- | --- | --- |
| 16:9 | `0 0 1600 900` | `3200×1800` |
| 4:3 | `0 0 1200 900` | `2400×1800` |
| 3:4 | `0 0 900 1200` | `1800×2400` |
| 1:1 | `0 0 1200 1200` | `2400×2400` |

The validator checks the aspect ratio, not the absolute numbers, so a proportional viewBox is also valid. For mobile-readable 3:4 variants, `0 0 1200 1600` (PNG `2400×3200`) gives more room for the 15–20% larger type those variants need.

For an exact platform Canvas Profile, use the requested pixel dimensions as the viewBox. Declare `data-canvas-profile="custom"` on the root so strict validation accepts the non-standard ratio. For an Editorial Cover, also declare `data-output-kind="editorial-cover"`. Render the review preview at 2×, then export the delivery PNG at the exact requested size. The default WeChat Dual-view Master uses `0 0 1291 383`: a `900×383` wide panel at x=0, an 8px gutter, and a `383×383` square panel at x=908.

Keep the SVG responsive with `width="100%"`, `height="auto"`, and `preserveAspectRatio="xMidYMid meet"` when it is embedded. Do not rasterize and reinsert the diagram into an SVG shell.

### Platform crop-safe areas

For a WeChat Dual-view Master, declare both independently composed panels:

```xml
<svg viewBox="0 0 1291 383"
     width="1291" height="383"
     data-canvas-profile="custom"
     data-output-kind="editorial-cover"
     data-layout-mode="wechat-dual-view"
     data-headline="Approved headline"
     data-wide-view="0 0 900 383"
     data-square-view="908 0 383 383">
```

Mark meaning-bearing groups with `data-view-essential="wide"` or `data-view-essential="square"` and an accurate `data-boundary`. Mark the visible headline groups with matching `data-headline-role` values. The validator checks panel boundaries and verifies that both visible headline strings match root `data-headline`. The 8px gutter remains empty.

Use `data-safe-crop` only for the legacy mode in which one wide source must survive a central square crop.

When a platform derives another aspect ratio, declare the retained rectangle on the root SVG:

```xml
<svg viewBox="0 0 1600 681"
     data-canvas-profile="custom"
     data-output-kind="editorial-cover"
     data-safe-crop="460 0 681 681">
```

Mark every meaning-bearing group with an auditable boundary:

```xml
<g id="cover-headline"
   data-crop-essential="true"
   data-boundary="500 190 600 310">...</g>
```

The strict validator checks that each essential boundary is contained by the declared crop. The boundary is a review contract; size it to the real rendered extent, including necessary padding.

Elements designed only for the wide source can declare their role without becoming crop-essential:

```xml
<g id="cover-brand-logo"
   data-crop-role="wide-only"
   data-boundary="58 38 190 190">...</g>
```

Use `data-crop-role="wide-only"` for a user-approved top-left Brand Logo and for quiet side-wing decoration. Do not use it to move headline words, subtitles needed for meaning, or other essential content outside the Crop-safe Area.

## Structure

The root SVG should include:

```xml
<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 1600 900"
     role="img"
     aria-labelledby="diagram-title diagram-desc">
  <title id="diagram-title">...</title>
  <desc id="diagram-desc">...</desc>
  <defs>...</defs>
  <g id="diagram-background">...</g>
  <g id="diagram-groups">...</g>
  <g id="diagram-relations">...</g>
  <g id="diagram-nodes">...</g>
  <g id="diagram-labels">...</g>
</svg>
```

- Keep all IDs unique within an HTML document, including marker IDs.
- Prefix reusable IDs with the diagram name.
- Keep visible words as `<text>` and `<tspan>`; do not convert them to paths.
- Avoid `<foreignObject>` for final diagrams because layout and font rendering vary across viewers.
- In an Editorial Cover, an embedded raster Brand Logo is permitted when the supplied source is raster-only. Embed it as a data URI and set `data-asset-role="brand-logo"`; do not leave the final SVG dependent on a neighboring local file.
- Add `vector-effect="non-scaling-stroke"` to important strokes when the SVG will be resized.
- Put relations behind nodes unless a deliberate overlay is required.

## Typography

For Diagram Mode, use classes for the stable script-aware defaults:

```css
.zh { font-family: "Songti SC", SimSun, STSong, serif; }
.en { font-family: "Times New Roman", Times, serif; }
.math { font-family: "STIX Two Math", "Cambria Math", serif; }
```

Editorial Cover Mode can select another installed CJK family when the requested tone requires it. Keep a conservative fallback stack and follow [editorial-cover.md](editorial-cover.md). Verify the actual rendered glyphs; CSS font-family text alone cannot prove that a font loaded.

SVG does not perform reliable automatic word wrapping. Write each line explicitly with `<tspan x="..." dy="...">`. For each text block:

- define a maximum width in the layout notes;
- keep at least 20–28 units of horizontal padding at 1600×900;
- prefer 1.25–1.4 line height;
- align text from a stable anchor rather than eyeballing each line;
- inspect the actual installed-font rendering before approving.

If a node requires more than four lines, shorten the copy, enlarge the node, or split the diagram.

### Visual-mass alignment in wide cards

Treat a wide note, warning, conclusion, or handoff card differently from a dense information card:

- When a short title plus one or two short lines occupies less than about two-thirds of a wide card, center the text block horizontally and balance it vertically. Use one stable center x-coordinate on every line, for example `<text x="800" text-anchor="middle">` in a 1600-unit canvas.
- Keep dense lists, comparison cards, and label-plus-content grids left-aligned because their shared edge carries structure. Mark an intentional label-plus-content composition with `data-text-layout="columns"` on the card group so the validator can distinguish structure from accidental imbalance.
- Center the block as a whole. Do not center one line while leaving related lines on unrelated anchors.
- If centered text would become a long, hard-to-scan paragraph, wrap or narrow the card instead of forcing centering.

## Layout sequence

1. Mark outer safe area and title/legend zones.
2. Allocate group bounds and whitespace.
3. Place nodes on a grid with consistent alignment anchors.
4. Reserve connector corridors and loop-back lanes.
5. Route relations and place relation labels.
6. Add secondary notes last.
7. Remove temporary guides before delivery.

Use `data-boundary="x y width height"` on text-heavy groups when it helps review. Use `data-from`, `data-to`, and `data-relation` on connector paths so the validator can check references and reviewers can trace intent.

For a process with defined traversal order, wrap its nodes, relations, and badges in a group with `data-ordered-flow="true"`. Give every ordered connector a positive integer `data-sequence` and add a visible badge group with the matching `data-sequence-label`.

## Connector construction

- Markers and connector strokes use the same color.
- Use `markerUnits="strokeWidth"` or test marker scaling explicitly.
- **Arrowheads must touch the target boundary at its exact edge, not inside the node or floating away from it.** Compute the endpoint from the node's rect (`x`, `x + width`, `y`, `y + height`); do not eyeball it.
- **Source paths must begin precisely at the source boundary edge, not behind the fill or floating away from it.**
- Curved paths (`Q`, `C`) are the usual culprit: the start and end points must sit on node edges even when the control points do not.
- Keep strokes thin: at 1600×900 use 1.5–2 for node outlines and 2–2.5 for relations. Heavier lines make small gaps and overshoots more visible, not less.
- Orthogonal routes use deliberate bends; avoid 1–3 unit accidental gaps at segment joins.
- Give long loop-back paths a dedicated outer lane and a clear return point.
- If several relations converge, draw a semantic junction; otherwise route them separately.
- For an Ordered Flow, show `1, 2, 3, 4…` on the connectors without gaps or duplicates. Position each Sequence Badge away from the arrowhead, relation label, and node boundary. The final badge in a loop belongs to the return connector.

**Text overflow prevention:**

- Estimate text width before placing it in a node. At font-size N, assume about N units per CJK character and 0.5–0.6 N per Latin character; bold adds ~6%.
- Keep at least 20 units of padding on each side inside the node rectangle at 1600×900 (the validator warns below 20 and flags any overshoot).
- Text with no enclosing node rectangle is judged against the canvas instead: the validator flags a single unwrapped line that spans more than 45% of the canvas width and reads as a run-on (>24 CJK characters or >55 characters), or more than 75% of the width in any case. Wrap free text with `<tspan x="…" dy="…">` or shorten it.
- If estimated width plus padding exceeds the node width, widen the node, wrap onto another `<tspan>`, or shorten the sentence — never shrink the font.
- Shorten by rewriting as a natural sentence, not by clipping words into slogans; see "Natural wording" in [diagram-language.md](diagram-language.md).

The Source SVG must remain understandable in grayscale. Color supplements labels, shapes, and line styles.

## Default visual restrictions

Avoid gradients, filters, shadows, glow, texture, `foreignObject`, ornamental imagery, and animation. An explicitly requested Conceptual Diagram may depart from these restrictions only when the Project Style DNA supports it and readability improves.

Use external icons sparingly. Place the text label first, then decide whether an icon adds recognition. Do not use emoji as diagram icons.

## Formula Inset

Omit formulas by default. If explicitly requested and essential:

- use a small, clearly separated inset;
- use math fonts and real mathematical symbols;
- define every variable or use established domain notation;
- do not let the formula interrupt the primary reading path;
- keep it editable as text where possible.

## PNG rendering

Render with a standards-based browser from the final SVG:

```bash
node <skill-dir>/scripts/render_svg.mjs diagram.svg --scale 2
```

For a WeChat Dual-view Master, render the master and both panel exports from the same SVG:

```bash
node <skill-dir>/scripts/render_svg.mjs cover.svg --scale 1 --output cover.png
node <skill-dir>/scripts/render_svg.mjs cover.svg --scale 2 --output cover.preview.png
node <skill-dir>/scripts/render_svg.mjs cover.svg --scale 1 --clip 0,0,900,383 --output cover.wide.png
node <skill-dir>/scripts/render_svg.mjs cover.svg --scale 1 --clip 908,0,383,383 --output cover.square.png
```

The default output is `diagram.preview.png`. Do not use Finder thumbnails, Quick Look captures, or screenshots that are later enlarged. Do not crop or stretch the PNG after rendering.

If the target viewer substitutes a font, either embed a permitted font, choose an installed fallback, or document the difference. Never hide a font substitution that changes wrapping.

The renderer places the SVG inline in a temporary HTML page so local subresources can resolve during review. Final Editorial Covers should still embed raster Brand Logos because the Source SVG must remain portable.

## Required review

Run static validation first:

```bash
python3 <skill-dir>/scripts/validate_svg.py diagram.svg --strict
```

The validator checks structure, ordered-flow numbering, connector endpoints against their `data-from`/`data-to` node rectangles, and estimated text width against node bounds. Fix every connector and overflow warning before rendering; do not silence them by removing `data-from`/`data-to`.

Then inspect the SVG and PNG side by side at the intended display size:

- title, group, node, and note hierarchy;
- actual font identity and fallback behavior when typography is a design decision;
- every declared Crop-safe Area and its essential groups;
- text wrapping and baseline alignment;
- minimum padding and sibling gaps;
- clipping at every viewBox edge;
- each connector from source boundary to target boundary;
- ordered connectors have contiguous visible Sequence Badges attached to the correct lines;
- marker position and size;
- consistent palette roles;
- whitespace balance and reading order;
- visual-mass balance in wide callouts: short copy is centered or the card is narrowed; intentional grids retain their alignment;
- PNG dimensions and aspect ratio.

For an edited diagram embedded in HTML or documentation, also inspect the final page and its responsive or fixed target viewport. A valid isolated SVG can still overflow its container.
