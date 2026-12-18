---
name: video-typography
description: Layout, hierarchy, font and contrast rules for text overlays on vertical 9:16 and short-form video (Reels, TikTok, Shorts, Stories). Use whenever generating, positioning, reviewing or rendering on-screen text, titles, hooks, captions, price panels or CTA buttons in a video, so text stays inside platform safe zones, keeps a consistent size hierarchy and is rendered from a layout template rather than hand-placed pixel offsets.
---

# Video Typography & Text Overlay Skill

Use these rules whenever generating, positioning, or rendering text overlays on vertical (9:16) or short-form video.

## 1. Layout & Safe Zones

* **Max Width:** Constrain all text containers to `70%–80%` of the frame width with `10%–15%` horizontal padding on each side. Never allow text to touch the frame edges.
* **Platform Safe Zones:** Avoid placing critical text in the **bottom 20%** (caption/audio UI) and the **right 15%** (like/comment/share buttons).
* **Grouping & Alignment:** Center-align or left-align the entire text block as a single container. Keep related lines grouped tightly with a line height of `1.1x–1.2x`.

## 2. Hierarchy & Scale

* Establish clear, consistent size ratios between primary, secondary, and tertiary lines:
  * **Hero / Headline (e.g., year or hook):** `100%` (base display size)
  * **Sub-line / Connector:** `35%–40%` of hero size
  * **Emphasis / Punchline:** `55%–65%` of hero size
* Do not let line widths vary erratically; adjust font sizes or line breaks so the block forms a balanced visual shape.

## 3. Typography & Pairing

* **Font Limit:** Use a maximum of **1 font family** (varying only weight: Bold vs. Regular) or **1 intentional pairing** (e.g., clean Sans-Serif + Editorial Serif).
* Avoid mixing random italic/regular weights across stacked lines unless using a deliberate stylistic contrast.
* Keep letter-spacing tight on large display text (`-0.02em` to `0em`) and slightly open on small uppercase sub-lines (`0.05em` to `0.1em`).

## 4. Readability & Contrast

* **No Heavy Drop Shadows:** Avoid harsh, dark drop shadows to force contrast.
* **Use Scrims / Gradients:** When placing light text over bright or busy video areas (e.g., skin, white clothing, highlights), apply a subtle, full-width dark gradient overlay (`rgba(0, 0, 0, 0.35)` to transparent) behind the text block, or reposition the text into a naturally darker region of the frame.

## 5. Rendering Method

* **Avoid Raw Pixel Coordinates:** Do not rely on manual `drawtext` X/Y offsets (FFmpeg) or unaligned Pillow draws, as varying string lengths break centering and margins.
* **Use Template-Based Rendering:** Render overlays using **HTML/CSS flexbox** (via Remotion, Playwright, or Puppeteer composited with FFmpeg) so text stays centered, responsive, and proportionally locked across all videos.

---

## Appendix A — 1080×1920 reference numbers

Sections 1–5 above are the original rules. This appendix turns them into numbers for a 1080×1920 frame and settles where two rules overlap.

| Rule | Value at 1080×1920 |
|---|---|
| Side padding 10–15% | 108–162 px |
| Right 15% icon column | keep text left of **x = 918** |
| Bottom 20% UI | keep text above **y = 1536** |
| Container width 70–80% | 756–864 px |

**Overlap between §1 rules.** Centred text with symmetric padding must also clear the right 15%. Both rules hold only with **15% padding on both sides**: a centred container from x = 162 to x = 918, **756 px wide** (70%). If a block needs more width, left-align it from x = 108 to x = 918 (810 px, 75%) instead of widening a centred block.

**Top of frame (added).** The source rules don't cover the top of the frame. Reels and TikTok put the account name, audio label and progress bar across roughly the top 12%. Keep critical text below **y ≈ 230** too.

**Hierarchy example (§2).** With a 240 px hero, use about 84–96 px for the sub-line and 132–156 px for the emphasis line. Line gaps follow §1: 1.1–1.2× the larger line's size.

## Appendix B — Working within a brand font

* If the brand has a single display face (for example **Alata**, which has only one weight), §3's "vary only weight" can't apply. Build contrast through size (the §2 ratios), plus at most one deliberate stylistic change on the emphasis line, such as a slanted keyword. Use the same treatment every time it appears, never at random.
* If the face has no true italic, a geometric slant (shear of about 0.2) counts as the deliberate contrast §3 allows. Keep it to the emphasis line only.
* A brand design system's rules for buttons (uppercase, tracked, small radius) still apply. Use the §3 tracking (0.05–0.1em) for uppercase button labels.

## Appendix C — Rendering recipe (§5)

Chromium and Playwright are usually available, so the default pipeline is:

1. Write each text block as an HTML file at 1080×1920. Use a full-frame flex container with `justify-content` and `align-items` set as needed. Add `padding: 230px 162px 384px 162px` for the safe zones and `max-width: 756px` on the block. Load the brand font with `@font-face` from the local `.ttf` file, and give the page a transparent background.
2. Screenshot each block with Playwright: `page.screenshot({ omitBackground: true })` at `deviceScaleFactor: 1`. This gives a transparent PNG that already sits in its final, centred position.
3. Animate the PNGs (opacity, small y-offset, scale) and composite them over the footage. Use FFmpeg `overlay`, or a frame pipeline that moves the whole block as a unit. Don't re-measure or re-position individual strings in code.
4. Put the scrim (§4) under the text: a full-width linear gradient from `rgba(0,0,0,0.35)` to transparent, behind the block's band. Do this in the HTML or as a separate layer.

## Appendix D — Pre-delivery checklist

- [ ] Every text block is inside x 162–918 (centred) or 108–918 (left-aligned), and y 230–1536.
- [ ] Hero : sub-line : emphasis sizes fall within the §2 ratios. Each block forms a balanced shape.
- [ ] One font family, or one intentional pairing. Any italic/slant appears only as a deliberate, consistent contrast.
- [ ] No drop shadows. Contrast comes from scrims or from placing text in darker areas.
- [ ] Overlays are rendered from an HTML/CSS template, not hand-placed coordinates.
- [ ] Check one frame per text state with the safe-zone areas shaded in, before the full render.
- [ ] Each line stays on screen long enough to read: roughly 1.5 s minimum, more for multi-line blocks.
