# Editorial Cover Mode

Use this mode for a text-led article cover or social header. The output must remain editable and brand-safe. It is not a route for photo editing or free-form illustration.

## Quick invocation contract

The user does not need to write the cover brief. A minimal request contains:

- a headline, or source material with one unambiguous title;
- an exact canvas, a ratio, or a named platform with a known preset;
- optional style reference and Brand Logo attachments.

Infer the rest and start production. Do not ask the user to repeat standard exclusions, safe-area rules, output formats, or attachment roles.

Use these inference rules:

| User input | Infer |
| --- | --- |
| “微信公众号头图” with no dimensions | 1291×383 Dual-view Master: 900×383 wide panel + 8px gutter + 383×383 square panel |
| “一张图同时做横图和方图” or equivalent | Dual-view Master, with independent composition in each panel |
| “中间方形裁切”, “central crop”, or equivalent | Legacy 2.35:1 source with one central 1:1 Crop-safe Area |
| exact dimensions | dimensions override every preset and ratio |
| ratio only | use a 1600 px base width and compute the nearest integer height |
| “参考附件风格” or similar | visually classify the style-like attachment as Donor Design |
| “使用附件 Logo” or a clearly logo-like attachment | classify it as Brand Logo and preserve it as one grouped asset |
| supplied Logo with no placement instruction on a WeChat cover | place it at the top-left of the Wide Panel; omit it from the Square Panel unless requested |
| no style reference | use a restrained, text-led editorial composition |
| no Brand Logo | omit the logo; never invent one |
| no output-stage instruction | produce Source SVG, 2× PNG Preview, and delivery PNG |
| “先出提示词” or equivalent | return the prompt-first package and stop |

When multiple attachments make the roles genuinely ambiguous, ask one concise question. Otherwise state the inferred roles in working notes and continue.

If the headline is missing, use an unambiguous title from the supplied article or document. Ask for the headline only when the source has no clear title. Do not deliver a finished cover with an invented headline.

## Cover brief

Resolve this brief before production:

```yaml
mode: editorial-cover
platform: publication or social surface
canvas: exact width × height
layout_mode: single | wechat-dual-view | wechat-central-crop
headline: exact visible text, or an explicit placeholder
subtitle: optional exact visible text
brand_asset: source, permitted treatment, and placement
donor_traits: composition, spacing, density, and type ideas worth adapting
excluded_traits: donor colors, logos, proprietary illustrations, and other features not to copy
palette: background, text, and accent colors with contrast roles
typographic_tone: restrained | lively | handwritten | technical | other user wording
reading_order: logo, headline, subtitle, optional motif
safe_area: minimum edge margins and any crop-sensitive zones
deliverable_stage: prompt-only | source-and-renders
```

Do not invent article copy when the headline is unknown. Keep a visible placeholder such as `XXX`, or ask for the final headline only when exact production cannot continue without it.

The brief is an internal production artifact. Do not require the user to approve or rewrite it unless the user requested prompt-first work or a missing choice would materially change the result.

## Adapt a visual reference

Treat a reference cover as a Donor Design. Extract only transferable structure:

- placement and relative scale;
- whitespace and density;
- alignment and reading order;
- broad typographic character, such as editorial serif or restrained handwriting.

Do not copy its background color, logo, wording, distinctive illustration, or exact font treatment. State the retained traits and rejected traits in the working brief.

## Brand assets

- Preserve the logo geometry and aspect ratio.
- Remove a flat image background only when the user's request makes that treatment clear.
- Do not redraw, restyle, recolor, crop, or separate the logo mark and wordmark unless the user requests it.
- Place a supplied logo as one grouped asset. For a WeChat Dual-view Master, place it at the top-left of the Wide Panel by default. Repeat it in the Square Panel only when the user requests that treatment. In legacy central-crop mode, treat it as wide-only unless the user asks for it to remain visible in the 1:1 crop.
- If the logo source is raster-only, retain the original file as evidence and document any traced or masked derivative.
- When the source has a flat background and the user requests removal, create a transparent derivative and inspect its antialiased edges on the final background. Do not leave a color fringe.
- Embed the approved raster derivative in the final Source SVG as a data URI. Mark the `<image>` with `data-asset-role="brand-logo"`. This keeps the SVG portable and prevents browser security rules from dropping a linked local asset during rendering.

## Prompt-first package

When the user asks for a prompt before generation, provide:

1. **Primary prompt**: canvas, exact text, composition, palette, typography, logo treatment, and rendering constraints.
2. **Negative prompt**: prohibited colors or donor traits, unwanted effects, extra text, malformed logos, and layout failures.
3. **Production notes**: safe area, exact text hierarchy, and which supplied image is the style reference versus the brand asset.

Write prompts as production instructions. Do not refer to files as “first image” or “second image” when a durable role name such as “Donor Design” or “Brand Logo” is clearer.

## Layout and typography

- Use the exact requested canvas. For a 900×383 WeChat cover, use `viewBox="0 0 900 383"`.
- Keep important content at least 36 px from the left and right edges and 28 px from the top and bottom edges unless the platform specification requires more.
- Build one dominant headline. Use at most one subtitle and one quiet vector motif.
- Keep body-like copy out of a cover. Shorten the subtitle before reducing the headline below a legible mobile size.
- Use no more than two type families. Choose real installed fonts for SVG production. Describe font character, not an unverified proprietary font name, in an image-generation prompt.
- Do not use gradients, glass effects, glow, 3D text, noisy texture, or decorative icon collections unless the Project Style DNA explicitly requires them.

## WeChat Dual-view Master

WeChat public-account covers appear in two views:

- **2.35:1** in public-account lists, account messages, and content recommendations;
- **1:1** in forwarding cards and the public-account home page.

By default, compose these as two panels in one editable master instead of deriving one from the other:

```text
master: 1291×383
wide panel:   x=0,   y=0, width=900, height=383
gutter:       x=900, y=0, width=8,   height=383
square panel: x=908, y=0, width=383, height=383
```

This matches the visual proportion of a `2.35:1` cover and a `1:1` cover placed side by side with a narrow neutral interval. The two panels are separate compositions of the same headline.

- Keep the exact headline in both panels. Do not shorten or paraphrase one version.
- Share the palette, type families, logo treatment, and overall brand character.
- Let each panel choose its own line breaks, type scale, alignment, and secondary motif.
- Treat the wide panel as a horizontal reading path. It can use one or two headline lines.
- Treat the square panel as a compact poster. It can use two to four shorter lines.
- Do not make the square panel a crop of the wide panel. Do not duplicate the wide panel at a smaller scale.
- Keep all meaning-bearing content inside its own panel. The gutter carries no text, logo, or motif.
- Place a supplied Brand Logo in the wide panel by default. Repeat it in the square panel only when the user requests that treatment.
- Declare `data-layout-mode="wechat-dual-view"`, `data-wide-view="0 0 900 383"`, and `data-square-view="908 0 383 383"` on the root SVG.
- Mark each meaning-bearing group with `data-view-essential="wide"` or `data-view-essential="square"` and an accurate `data-boundary`.
- Declare the approved headline in root `data-headline`. Mark the two visible headline groups with `data-headline-role="wide"` and `data-headline-role="square"`. The validator compares their visible text after line breaks are removed.

Render the complete master and inspect it as one image. Then export and inspect the two panels independently at mobile size. Reject the design when either panel clips the headline, changes the approved wording, or depends on the other panel to be understood.

## Legacy central-square crop safety

Use this mode only when the user explicitly requests one 2.35:1 source whose centre must also work as a 1:1 crop.

WeChat public-account covers appear in two views:

- **2.35:1** in public-account lists, account messages, and content recommendations;
- **1:1** in forwarding cards and the public-account home page.

The wide image is the Source SVG. Define its central square as the Crop-safe Area:

```text
side = canvas height
x = (canvas width - side) / 2
y = 0
```

For a 900×383 canvas, the square is approximately `258.5 0 383 383`. For a 1600×681 canvas, it is approximately `459.5 0 681 681`. Use the nearest whole pixel when exporting a raster crop.

- Keep the complete headline and every element needed to understand it inside the Crop-safe Area.
- Add internal padding of at least 6% of the square side around essential content.
- Wrap a long headline vertically inside the square. Do not let a single line depend on the wide side areas.
- A supplied Brand Logo may remain at the top-left of the wide cover. Mark it as wide-only when the square crop is not required to show it.
- Use the left and right wings for low-contrast, non-essential decoration or microcopy. Prefer a few restrained nodes, connector lines, topic symbols, or short labels over either large empty areas or dense illustration.
- Keep wing decoration quieter than the headline through lower opacity, smaller scale, thinner strokes, or reduced contrast. It must not enter the title block, imitate the logo, or create a second focal point.
- Declare the crop on the root SVG with `data-safe-crop="x y width height"`.
- Mark each essential group with `data-crop-essential="true"` and a matching `data-boundary="x y width height"`.
- Mark content that is intentionally omitted from the square crop with `data-crop-role="wide-only"`. This usually includes a top-left Logo and both decorative wings.
- Render `<name>.square.png` from the final wide PNG and inspect it independently at mobile size.

Reject the design if either crop hides part of the headline, removes any square-essential element, or changes the intended reading order. Do not reject a square crop only because it omits an explicitly wide-only Logo or decoration.

## Typography tone and revision

When a brand cover preset applies (see the skill's preset references, e.g. `wechat-cover-preset.md`), its type stack and scale override the generic tone table below.

Select a type family by the requested tone, not by a universal cover default:

- restrained editorial: a readable Songti or Source Han Serif family;
- slightly lively or literary: a Kaiti family with a conservative serif fallback;
- casual handwritten: a handwriting family only when the user asks for a clearly informal result;
- technical or neutral: a clean sans family when it fits the Project Style DNA.

Treat feedback words as relative adjustments. If the user says a title is “呆板” and asks for “稍微灵动一点,” move one step toward a calligraphic rhythm. Do not jump directly to a playful handwriting font.

When typography is the main revision:

1. Keep copy, layout, color, and brand assets fixed.
2. Render two or three installed font candidates on the actual headline at 1×.
3. Compare rhythm, width, weight, and mobile legibility. Choose the smallest change that satisfies the feedback.
4. Confirm that the candidate produced different glyphs. Identical output usually means silent fallback.
5. Write the chosen family and conservative fallbacks into the Source SVG. Re-render both delivery sizes.

After any font change, recheck line breaks, text bounds, optical centering, line spacing, and a mobile-size preview near 360 px wide. Font metrics can change even when the nominal size does not.

Do not simulate liveliness with random per-character rotation, arbitrary baseline jumps, decorative outlines, or distorted glyphs. Use those treatments only when the user explicitly requests an experimental style.

## Color and donor independence

Select a palette from the user's brand and the article's tone. Do not inherit the Donor Design's dominant background by default. Make the background visibly different in hue and lightness when the user explicitly rejects the donor color.

Color must support contrast and hierarchy. Check the cover in grayscale. The headline must remain dominant without the accent color.

## Production and validation

Create the Source SVG first. Render a 2× PNG Preview for review. Also export the exact requested platform PNG without cropping or stretching. For a Dual-view Master, export the `900×383` wide panel and the `383×383` square panel from the same final SVG. Do not rebuild either panel in a separate source file.

Reject and revise the cover when:

- the canvas dimensions or aspect ratio are wrong;
- the visible headline differs from the approved text;
- the supplied logo is distorted, redrawn, or shown with an unwanted source background;
- the composition copies the donor's brand color, logo, wording, or distinctive artwork;
- the headline enters the outer safe margin, or a Logo enters a margin that applies to its declared crop role;
- a Dual-view panel removes, clips, or changes any meaning-bearing element;
- the wide and square panels use different headline wording;
- the gutter contains text, a Logo, or a meaning-bearing motif;
- in legacy central-crop mode, the 1:1 crop removes or clips any meaning-bearing element;
- the requested font is unavailable and the rendered cover silently uses the previous fallback;
- mobile-size review makes the headline difficult to read;
- the PNG changes wrapping, placement, or aspect ratio relative to the SVG.
