---
name: xxd-panel-379
description: "XXD Panel 379｜Dry-Brush Block Doodle: keeps the photograph and redraws its core subject on warm white as an unshaded even-weight black monoline outline floating over a single dry-brushed colour block with feathered edges. Line and colour stay separate: the block backs the drawing without filling its shapes, while the black line runs past its edges, pairing one vivid hue from the photo with warm white and black. Set centred and slightly low with wider headroom and bare margins, it carries a bold two-part hand-lettered shout of a concrete object, action or place straddling the block's top and bottom edges, two small centred dialogue lines below (simplified Chinese when used), and optional small English accents. Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-379 or asks for a dry-brush block, monoline doodle or hand-lettered graphic from a photo."
---

# XXD Panel 379

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The transformed design keeps the photograph intact in its true look, with no added text there, and distils its core subject onto a warm white ground as a minimal outline stripped of shading. Draw the subject in even-weight black monoline floating above a single dry-brushed colour block with broken, feathered edges, keeping strict line-colour separation: the block only backs the drawing and never fills its shapes, while the black line runs past the block's edges. Take one vivid, high-chroma main hue from the photograph so the colour shifts with each image, paired only with warm white and black for high-key contrast and a bright, relaxed, playful mood. Anchor the block along the central axis slightly low within the type area, keeping more empty space at the head than at the foot and leaving all blank areas unadorned. Write all lettering with the same pen that draws the lines, in any language with Chinese always in simplified characters and small English words alongside only as an accent: shout a concrete object, action or place from the photo as one short title with no reflective sayings, split into two bold parts straddling the block's top and bottom edges, with two small centred lines of dialogue below, renewed for each image. Reject shaded or detailed renderings, colour fills inside the outlines, clean-edged or multi-colour blocks, decorative marks in empty margins, printed typography, reflective sayings, traditional Chinese characters, and text on the photograph.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-379/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-379-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
