---
name: video-typography
description: Layout, hierarchy, font and contrast rules for text overlays on vertical 9:16 and short-form video (Reels, TikTok, Shorts, Stories). Use whenever generating, positioning, reviewing or rendering on-screen text, titles, hooks, captions, price panels or CTA buttons in a video, so text stays inside platform safe zones, keeps a consistent size hierarchy and is rendered from a layout template rather than hand-placed pixel offsets.
---

# Video Typography & Text Overlay Skill

Use these rules whenever generating, positioning, or rendering text overlays on vertical (9:16, 1080×1920) or short-form video. Each constraint is grounded in established broadcast, accessibility, and platform standards.

## 1. Layout & Safe Zones

*Sources: TikTok Ads Video Creation Guide & Cross-Platform 9:16 Safe Zone Specs*

* **Max Width:** Constrain all text containers to `70%–80%` of the frame width with at least `10%–15%` horizontal padding on each side (`~120px–170px` on a 1080px canvas). Never allow text to touch frame edges, as older devices and tablets crop side margins.
* **Platform Safe Zones (1080×1920 px):**
  * **Top Margin:** Keep clear of the top `150px` (\~8%) for navigation tabs and search UI.
  * **Bottom Margin:** Keep clear of the bottom `320px–380px` (\~17%–20%) for captions, creator handles, audio info, and ad CTA buttons.
  * **Right Margin:** Keep clear of the right `120px` (\~11%) for Like/Comment/Share icons.
  * **Universal Center Anchor:** Keep critical text inside the central intersection (`12%` to `72%` vertical height) to stay safe across TikTok, Instagram Reels, and YouTube Shorts simultaneously.
* **Grouping & Alignment:** Center-align or left-align the entire text block as a single container. Keep related lines grouped tightly with a line height of `1.1x–1.2x` for display headlines (or `1.2x–1.3x` for multi-line subtitles to prevent compression blur).

## 2. Hierarchy & Scale

*Sources: BBC Subtitling Guidelines & Editorial Typography Principles*

* **Maximum Line Length:** Target `<= 68%` of frame width for body/subtitle lines to maintain comfortable eye-tracking and prevent cramped wrapping (per BBC offline caption standards).
* **Logical Line Breaks:** Break stacked lines at natural grammatical pauses or punctuation rather than leaving orphaned single words.
* **Consistent Size Ratios:** Lock primary, secondary, and tertiary lines into intentional relative proportions:
  * **Hero / Headline (e.g., year or hook):** `100%` (base display size)
  * **Sub-line / Connector:** `35%–40%` of hero size
  * **Emphasis / Punchline:** `55%–65%` of hero size

## 3. Typography & Pairing

* **Font Limit:** Use a maximum of **1 font family** (varying only weight: Bold vs. Regular) or **1 intentional pairing** (e.g., clean Sans-Serif + Editorial Serif).
* **Compression Resistance:** Avoid ultra-thin font weights (`100–200`), which blur under social media H.264/H.265 compression. Use Medium (`500`) to Bold (`700`) weights for crisp rendering on mobile screens.
* **Tracking:** Keep letter-spacing tight on large display text (`-0.02em` to `0em`) and slightly open on small uppercase sub-lines (`0.05em` to `0.1em`).

## 4. Readability & Contrast

*Source: W3C Web Content Accessibility Guidelines (WCAG) 2.2 — Success Criteria 1.4.3 & 1.4.6*

* **Minimum Contrast Ratios:**
  * **Normal text:** At least `4.5:1` contrast ratio against its immediate background (WCAG Level AA).
  * **Large display text (18pt+ or 14pt+ bold):** At least `3.0:1` contrast ratio (WCAG Level AA), ideally `4.5:1`+ (Level AAA).
* **Use Scrims, Not Harsh Drop Shadows:** Avoid heavy, dark drop shadows to force contrast. When placing light text over bright or busy video areas (e.g., skin, white clothing, highlights), apply a subtle, full-width dark gradient overlay (`rgba(0, 0, 0, 0.35)` to transparent) or semi-transparent backing box behind the text block, or reposition the text into a naturally darker region of the frame.

## 5. Rendering Method

* **Avoid Raw Pixel Coordinates:** Do not rely on manual `drawtext` X/Y offsets (FFmpeg) or unaligned Pillow draws, as varying string lengths break centering and margins.
* **Use Template-Based Rendering:** Render overlays using **HTML/CSS flexbox** (via Remotion, Playwright, or Puppeteer composited with FFmpeg) so text stays centered, responsive, and proportionally locked across all videos.
---

## Appendix A — 1080×1920 reference numbers

Sections 1–5 above are the source rules. This appendix turns them into one set of numbers for a 1080×1920 frame and settles where rules overlap.

| Rule | Value at 1080×1920 |
|---|---|
| Side padding 10–15% (§1) | 120–170 px each side |
| Right icon column (§1) | keep text left of **x = 960** |
| Top UI (§1) | keep text below **y = 150** |
| Bottom UI (§1) | keep text above **y = 1540** (1600 at the lightest) |
| Universal centre anchor, 12–72% (§1) | critical text inside **y = 230–1382** |
| Container width 70–80% (§1) | 756–864 px |
| Body/subtitle line length ≤ 68% (§2) | **≤ 734 px** per line |

**Default box.** A centred container from **x = 162 to x = 918 (756 px)** meets the side padding, the right-column rule and the container width at once. Display lines may use the full 756 px; body, sub-lines, captions and button labels stay within 734 px.

**Two vertical tiers.** Hooks, headlines, prices and the CTA are critical text: keep them inside **y 230–1382** so they're safe on TikTok, Reels and Shorts together. Only secondary text (for example a small footnote) may sit lower, down to y = 1540. If a layout can't fit its critical text above 1382, cut words or scale the block; don't push it lower.

**Hierarchy example (§2).** With a 240 px hero, use about 84–96 px for the sub-line and 132–156 px for the emphasis line. Line gaps follow §1: 1.1–1.2× for display lines, 1.2–1.3× for multi-line subtitles.

## Appendix B — Working within a brand font

* §3 asks for Medium–Bold weights. If the brand face has only one weight (for example **Alata**, a single 400 weight), check that its strokes are heavy enough to survive compression. Alata's are, at display sizes. Don't add a fake bold or a stroke outline to compensate. Keep small text at 30 px or more instead.
* With a single weight, build contrast through size (the §2 ratios), plus at most one deliberate stylistic change on the emphasis line, such as a slanted keyword. Use the same treatment every time it appears.
* If the face has no true italic, a geometric slant (skew of about 11°) counts as that deliberate change.
* A brand design system's rules for buttons (uppercase, tracked, small radius) still apply. Use the §3 tracking (0.05–0.1em) for uppercase labels.

## Appendix C — Rendering recipe (§5)

Chromium and Playwright are usually available, so the default pipeline is:

1. Write each text block as an HTML page at 1080×1920. Place it in a flex container at `left:162px; width:756px`, with lines centred. Load the brand font with `@font-face` as a **base64 data URL** (a `file://` font URL can fail to load in headless Chromium). Check `document.fonts.check()` before the screenshot.
2. Fit each block to its box in the page script: if any line is wider than its limit (756 px display, 734 px body), scale the whole block down evenly, so the §2 ratios hold.
3. Screenshot with Playwright: `page.screenshot({ omitBackground: true })` at `deviceScaleFactor: 1`. This gives a transparent PNG already in its final position.
4. Animate the PNGs as whole blocks (opacity, a small y-offset) over the footage, with FFmpeg `overlay` or a frame pipeline. Don't re-measure or re-position individual strings in code.
5. Put a scrim (§4) under the text: a full-width gradient from about `rgba(0,0,0,0.35)` to transparent behind the block's band, or a semi-transparent backing box.

## Appendix D — Pre-delivery checklist

- [ ] Critical text (hook, headline, prices, CTA) is inside x 162–918 and y 230–1382. Nothing at all sits right of x 960, above y 150 or below y 1540.
- [ ] No body or sub-line is wider than 734 px. Line breaks fall at natural pauses, with no orphaned single words.
- [ ] Hero : sub-line : emphasis sizes fall within the §2 ratios.
- [ ] One font family, or one intentional pairing. No ultra-thin weights. Any slant is a deliberate, consistent contrast.
- [ ] Contrast measured against the actual frame behind the text: 4.5:1 for normal text, 3:1 minimum for large display text.
- [ ] No drop shadows. Contrast comes from scrims, backing boxes or placing text in darker areas.
- [ ] Overlays are rendered from an HTML/CSS template, not hand-placed coordinates.
- [ ] Check one frame per text state with the safe areas shaded in, before the full render.
- [ ] Each line stays on screen long enough to read: roughly 1.5 s minimum, more for multi-line blocks.
