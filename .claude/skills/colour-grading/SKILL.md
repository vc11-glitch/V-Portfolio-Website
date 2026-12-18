---
name: colour-grading
description: Colour-matching and grading rules that make footage from different cameras, phones, stills and stock look like one production. Use when combining clips in a video edit, applying a LUT or grade, fixing white balance or exposure jumps between shots, protecting skin tones, or adding scrims under text.
---

# Colour Grading & Visual Cohesion Skill

Use these rules to unify footage from different cameras, lighting setups, or stock sources so the final edit looks like a single cohesive production.

---

## 1. Shot-to-Shot Normalization (Base Pass)

Before applying any creative style, balance every clip to match:

* **Exposure:** Keep subject skin tones properly lit and consistent across cuts. Avoid sudden jumps in brightness from clip to clip.
* **White Balance:** Neutralize green/magenta tints and align colour temperature (warm vs. cool) so whites actually look white across all shots.
* **Black & White Points:** Lift crushed blacks slightly or deepen washed-out shadows uniformly so contrast feels consistent throughout the timeline.

## 2. Single Cohesive Look (LUT / Grade)

* **One Look Per Video:** Apply **one** consistent colour preset/LUT across the entire timeline at **`30%–60%` intensity** (never slam a heavy LUT at 100%).
* **Skin Tone Protection:** Regardless of style, keep human skin tones natural—avoid oversaturating reds/oranges or turning faces grey/green.
* **Vibe Presets:**
  * **Clean / Skincare / Wellness:** Slight warmth, soft lifted shadows, natural saturation (`+5%`), crisp highlights.
  * **Editorial / Luxury:** Slightly lower saturation (`-10%` to `-15%`), rich contrast, neutral-to-cool shadows.
  * **Energetic / Commercial:** Punchy contrast, clean whites, slightly boosted vibrance (`+10%`).

## 3. Readability Scrims (Pre-Text Pass)

* Whenever white text overlays sit over bright highlights (skin, white shirts, windows), add a **subtle dark gradient scrim** (`rgba(0,0,0,0.0)` → `rgba(0,0,0,0.38)`) behind the text zone *below* the text layer—never bake heavy drop shadows onto the text itself.
---

## Appendix — Notes for a frame pipeline

* **Base pass, per clip:** measure each clip's mean luminance and its grey-world white balance, then correct both toward the timeline target before any creative look. Check that skin areas don't jump between cuts.
* **One look:** apply the creative grade as one function to every frame (stills, video and end cards alike), blended at 30–60%. Vignette and grain belong to the look, not to individual clips.
* **Skincare and clinic brands:** use the *Clean / Skincare / Wellness* preset: slight warmth, lifted shadows, about +5% saturation, crisp highlights. Never shift faces toward grey or green, and don't push reds or oranges, because skin tone is part of what these brands sell.
* **Scrims:** 0.35–0.38 peak alpha behind white text, as video-typography §4 also says. A scrim is a layer under the text, never a shadow baked into it.
* **Real footage only:** grading must not change what the footage shows. No retouching skin, no reshaping features, and no grading that implies a treatment result.

## Checklist

- [ ] No visible exposure or white-balance jump at any cut.
- [ ] One look, at 30–60%, across the whole timeline.
- [ ] Skin tones look natural on every shot.
- [ ] Scrims sit under every white text block that's over a bright area.
