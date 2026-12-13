# Cover Preset: Ink Blue × Brand Green (墨蓝 × 品牌绿)

A fixed cover system for the 萤火AI百宝箱 / ATAS wechat covers. Use it when the
user asks for a 微信公众号头图 and gives no other colour or type direction, or
when the user says "用上次那张头图的风格".

Reference implementation: [assets/brand-cover-template.svg](../assets/brand-cover-template.svg).
Brand asset: [assets/brand-logo.png](../assets/brand-logo.png) (640×640, transparent, white mark).

Do not re-derive the palette from scratch. The tokens below are the system.

## Canvas and panels

| Item | Value |
| --- | --- |
| Master ratio | about 3.371:1 |
| Source canvas | `viewBox="0 0 1291 383"`, `width="1291" height="383"` |
| Wide Panel | `data-wide-view="0 0 900 383"` |
| Gutter | x=900–908, 8px, no content |
| Square Panel | `data-square-view="908 0 383 383"` |
| Wide text budget | x=170–850, one or two lines |
| Square text budget | x=934–1265, two to four lines |

The editor check rejects a custom profile without numeric `width` and `height`.
Always write both attributes. Also declare `data-layout-mode="wechat-dual-view"`.

The panels share brand tokens, but they are independent compositions. Keep the
headline wording identical. Change line breaks, scale, alignment, and motif
placement to suit each panel. Do not derive the Square Panel by cropping the
Wide Panel.

## Colour tokens

| Role | Hex | Notes |
| --- | --- | --- |
| Background | `#171F36` | 深墨蓝. Fill the full canvas with one rect. |
| Headline | `#F5F1E8` | 暖白. All visible headline lines share it. |
| Accent | `#42C936` | 品牌绿. At most one stroke and one network node per panel. Never text. |
| Network stroke | `#A7B8CE` | 灰蓝. Motif lines only, always with reduced opacity. |
| Microcopy | `#9BAAC2` | 灰蓝. Motif labels only, opacity 0.42. |

Never add a fourth hue. The green carries the only saturated pixel on the canvas.

## Typography

```css
.zh {
  font-family: "Kaiti SC", "STKaiti", KaiTi, "Songti SC", serif;
  font-kerning: normal;
  text-rendering: geometricPrecision;
}
.en { font-family: "Times New Roman", Times, serif; }

.wide-headline { fill: #F5F1E8; font-size: 54px; font-weight: 600; letter-spacing: 1.2px; }
.square-lead { fill: #F5F1E8; font-size: 43px; font-weight: 500; letter-spacing: 1px; }
.square-main { fill: #F5F1E8; font-size: 52px; font-weight: 600; letter-spacing: 1px; }
.micro { font-family: "Times New Roman", Times, serif; fill: #9BAAC2;
         font-size: 11px; letter-spacing: 2px; opacity: 0.42; }
```

- Two families only: Kaiti for Chinese, Times New Roman for Latin microcopy.
- The Kaiti stack must end in a conservative serif fallback. Do not add a
  handwriting family; the liveliness comes from Kaiti's stroke rhythm.
- Wide headline 54px. Square lead 43px and square assertion lines 52px.
- Use weight 500 or 600, not 700. Bold Kaiti closes the counters and loses the
  brush rhythm.
- Letter-spacing stays at 1–1.2px at this canvas size.

### Baseline grid

| Line | Size | Baseline y |
| --- | --- | --- |
| Wide headline | 54px | 221, or 188/251 for two lines |
| Square lead | 43px | 120 |
| Square main 1 | 52px | 193 |
| Square main 2 | 52px | 258 |
| Green accent stroke | 4px | ~302 in Square Panel |
| Wing microcopy | 11px | 330 in Wide Panel |

Give the Wide Panel and Square Panel separate headline groups. Mark them with
`data-view-essential="wide"` and `data-view-essential="square"`. Each group
needs its own accurate `data-boundary`.

## Headline fitting

Compose the same exact headline twice:

1. In the Wide Panel, prefer one strong line. Use two lines when the rendered
   ink would cross x=170 or x=850.
2. In the Square Panel, split at semantic boundaries into two to four lines.
   Keep at least 26px internal padding.
3. Never copy the Wide Panel text block and scale it down. The square needs its
   own rhythm and optical centring.
4. Never paraphrase to make a line fit. Change the line break, then the size.

Worked example: "下一幕，真的是智能组织吗" can be one line in the Wide Panel.
In the Square Panel it becomes `下一幕，` (lead) + `真的是` (main) +
`智能组织吗` (main).

Worked example with a mixed Latin headline: "Demo只是花架子，打磨才是真功夫"
can use `Demo只是花架子，打磨才是真功夫` in one or two Wide Panel lines. In the
Square Panel it becomes `Demo只是` (lead) + `花架子，打磨` (main) +
`才是真功夫` (main).

A trailing full-width comma shifts visible ink about 14 units left of the
geometric centre, because the comma's advance is a full em but its ink sits on
the left of that em box. Measure the rendered ink, not the anchor point. Either
move the line's `x` right by that amount, or break the line so it does not end in
`，` or `。`.

## Motifs

Motifs are quiet. They read as texture at list-view size and carry no claim.
Keep each motif inside its own panel and mark it `aria-hidden="true"`.

Geometry grammar:

- Wide Panel: use one short chain or one open mesh. Keep it away from the Logo
  and headline.
- Square Panel: use at most one smaller motif. It must not compete with the
  compact headline.
- Add a thin halo ring (r = 11–14, same class as the lines) behind a main node.
  The ring is what makes the network read as a diagram rather than a dot field.

```css
.motif-line   { fill: none; stroke: #A7B8CE; stroke-width: 1.4;
               opacity: 0.24; vector-effect: non-scaling-stroke; }
.motif-node   { fill: #A7B8CE; opacity: 0.34; }
.motif-accent { fill: #42C936; opacity: 0.52; }
```

- One `.motif-accent` node per panel, maximum.
- Node radius 3–5. Keep it subordinate to the headline.
- Microcopy is one short uppercase Latin phrase per panel, in Times New Roman
  11px. Two ideas, no verbs, no punctuation beyond a middle dot:
  `HUMAN · AGENT · SYSTEM`, `COORDINATION`.
- Never let a motif cross the gutter, imitate the logo, or raise its opacity
  above 0.6.

## Green accent stroke

One hand-drawn underline can appear under the final Square Panel line:

```svg
<g id="square-accent" aria-hidden="true" data-view-role="square"
   data-boundary="1067 294 66 10">
  <path d="M 1067 299 C 1086 296, 1116 302, 1133 298" fill="none" stroke="#42C936"
        stroke-width="4" stroke-linecap="round" vector-effect="non-scaling-stroke"/>
</g>
```

Vary the control points so the curve is not symmetrical; the small wobble is what
reads as hand-drawn. Keep it at least 14px below the last baseline.

## Logo

- Place in the Wide Panel at `x="32" y="22"`, `width="108" height="108"`,
  `preserveAspectRatio="xMidYMid meet"`.
- Use the original white mark. Never recolour, redraw, crop, or separate the mark
  from the wordmark.
- The source is a transparent PNG. Embed it as a base64 data URI so the file stays
  portable and the renderer cannot drop a linked local path.
- Mark the group `data-view-role="wide"` with
  `data-boundary="32 22 108 108"`. Do not repeat it in the Square Panel unless
  the user asks for that treatment.
- Add `aria-label` with the brand name so the asset is not an unlabelled image.

## Deliverables

1. `<name>.svg` — editable 1291×383 Dual-view Master.
2. `<name>.png` — exact 1291×383 master.
3. `<name>.preview.png` — 2582×766 review render.
4. `<name>.wide.png` — exact 900×383 Wide Panel.
5. `<name>.square.png` — exact 383×383 Square Panel.

Render every PNG from the same SVG. Inspect both panel exports on their own at
mobile width.

## Acceptance checks

- Background is exactly `#171F36` and covers the canvas edge to edge.
- No hue outside the five tokens.
- Headline wording matches the approved text character for character in both
  panels.
- Wide headline fits inside x=170–850. Square headline fits inside x=934–1265.
- The 8px gutter contains no text, Logo, or motif.
- Confirm headline bounds by measuring rendered ink. The SVG attribute is not
  the measurement.
- Kaiti rendered, not a silent serif fallback. Confirm by comparing the render
  against a Songti-substituted copy; identical output means fallback.
- At most one green stroke and one green node per panel.
- Logo proportions unchanged and white mark preserved.
- Each panel remains understandable when viewed alone.

## Anti-patterns

- Recolouring the logo green to "match" the accent.
- Making the headline sans-serif "for readability" on a Kaiti cover.
- Weight 700+ on Kaiti, which flattens the brush strokes into a slab.
- Filling both panels with dense mesh. One quiet shape family per panel is the
  limit.
- Green as a body-text or subtitle colour.
- Reusing one text block in both panels by scaling or clipping it.
- A gradient or glow behind the headline. The preset is flat by construction.
