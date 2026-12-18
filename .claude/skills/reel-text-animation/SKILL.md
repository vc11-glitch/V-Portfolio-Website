---
name: reel-text-animation
description: Timing, easing and animation presets for text overlays in vertical short-form video (Reels, TikTok, Shorts). Use whenever animating on-screen text, hooks, captions, price panels or CTAs in a video, to pick a preset by content type (mask reveal, pop-in, karaoke, word stagger, typewriter, blur resolve), set entrance, hold and exit durations, and keep layouts from jittering. Pairs with the video-typography skill, which sets where and how large the text is.
---

# Reel Text Animation Skill

Use these rules and presets whenever animating text overlays in short-form vertical videos (Instagram Reels, TikTok, YouTube Shorts). Match the animation style to the **content pacing** and **viewer intent**—never mix more than two animation styles in the same video.

---

## 1. Core Timing & Easing Principles

*Ground rules to keep animations feeling native and smooth rather than robotic:*

* **Entrance Duration:** Keep entrances snappy (`200ms–400ms` / `6–12 frames` at 30fps). Slow fades lose viewer attention in the first 3 seconds.
* **Exit Duration:** Exit faster than you enter (`150ms–250ms` / `4–8 frames`) or hard-cut directly to the next caption line on the beat.
* **Easing:** Avoid `linear` easing.
  * **Pop / Energetic:** Spring physics or overshoot (`cubic-bezier(0.34, 1.56, 0.64, 1)`)
  * **Smooth / Editorial:** Ease-out expo (`cubic-bezier(0.16, 1, 0.3, 1)`)
  * **Subtle / Clean:** Standard ease-out (`cubic-bezier(0, 0, 0.2, 1)`)
* **Reading Hold:** Leave each text block fully visible for at least `1.2s–2.0s` (or roughly `0.3s` per word) before exiting.

---

## 2. Animation Presets

### A. Karaoke / Active Word Highlight *(Talking-head, Educational, Podcasts)*

Displays a full 3–5 word phrase at once while highlighting the currently spoken word in sync with the audio timestamp.

* **Best For:** High retention captions, voiceovers, tutorials.
* **Parameters:**
  * **Inactive Words:** `opacity: 0.55–0.7`, default text color (`#FFFFFF`).
  * **Active Word:** `opacity: 1.0`, accent color (e.g., `#FFE600`, `#4ADE80`) or pill background (`border-radius: 6px`, `padding: 2px 6px`), optional subtle scale bump (`scale(1.08)`).
  * **Transition:** `80ms–120ms` ease-out per word trigger.

### B. Pop-In / Scale Bounce *(Hooks, Lists, High-Energy Edits)*

Text snaps into view from slightly smaller to full size with a subtle overshoot.

* **Best For:** Opening hooks (first 1–2 seconds), punchlines, list numbers.
* **Parameters:**
  * **From:** `scale(0.8)`, `opacity: 0`
  * **To:** `scale(1.0)`, `opacity: 1`
  * **Duration:** `250ms`
  * **Easing:** `cubic-bezier(0.34, 1.56, 0.64, 1)` (overshoot spring)
* **Rule:** Apply to single words or short 2–3 word phrases, not multi-line paragraphs.

### C. Slide-Up Mask Reveal *(Editorial, Skincare, Lifestyle, B-Roll)*

Text slides upward from behind an invisible horizontal clipping mask (`overflow: hidden`) without fading crudely.

* **Best For:** Aesthetic Reels, brand storytelling, minimalist overlays (e.g., luxury, beauty, wellness).
* **Parameters:**
  * **Container:** `overflow: hidden`
  * **From:** `translateY(110%)`
  * **To:** `translateY(0%)`
  * **Duration:** `350ms–450ms`
  * **Easing:** `cubic-bezier(0.16, 1, 0.3, 1)`
  * **Stagger:** If multi-line, stagger each line by `60ms–100ms`.

### D. Word-by-Word Stagger *(Motivational, Fast Voiceovers)*

Each word enters sequentially right behind the previous one in the same locked block.

* **Best For:** Building rhythm and tension without shifting the layout.
* **Parameters:**
  * **Layout:** Pre-allocate the full line width/height so already-visible words do not jump around when new words appear.
  * **Per-word Entrance:** `opacity: 0 -> 1` + `translateY(10px -> 0)`
  * **Stagger Delay:** `80ms–150ms` (or synced to word-level timestamps).

### E. Typewriter Reveal *(Storytelling, Quotes, Text-Message Style)*

Characters appear sequentially left-to-right, optionally paired with a blinking cursor.

* **Best For:** POV reels, relatable inner-monologue hooks, dramatic reveals.
* **Parameters:**
  * **Speed:** `30ms–55ms` per character.
  * **Cursor (Optional):** Vertical bar `|` blinking at `500ms` intervals.
  * **Rule:** Keep lines short (under 35 characters) so the viewer isn't waiting too long to finish reading.

### F. Fade & Slight Blur Resolve *(Cinematic, Slow-Mo, Emotional)*

Text gently resolves into focus while fading in.

* **Best For:** Cinematic travel reels, slow-motion B-roll, emotional or reflective endings.
* **Parameters:**
  * **From:** `opacity: 0`, `filter: blur(8px)`, `scale(1.03)`
  * **To:** `opacity: 1`, `filter: blur(0px)`, `scale(1.0)`
  * **Duration:** `400ms–600ms`
  * **Easing:** `cubic-bezier(0.16, 1, 0.3, 1)`

---

## 3. Selection Matrix for the AI Agent

| Video Vibe / Goal | Primary Animation | Secondary / Accent |
| :--- | :--- | :--- |
| **Aesthetic / Skincare / Wellness** | Slide-Up Mask Reveal | Fade & Blur Resolve |
| **Talking Head / Educational** | Karaoke / Active Word | Pop-In (for Hook only) |
| **Fast-Paced / Entertainment** | Pop-In / Scale Bounce | Word-by-Word Stagger |
| **POV / Relatable / Storytelling** | Typewriter Reveal | Hard Cut |
| **Cinematic / Travel / Mood** | Fade & Blur Resolve | Slide-Up Mask Reveal |

---

## 4. Technical Guardrails (Avoid Broken Layouts)

* **Reserve Layout Space:** When animating word-by-word or typewriter styles, render the full invisible text container first (or use `visibility: hidden` for unrevealed words) so the centered text block never jitters or shifts left/right during playback.
* **Respect Safe Zones:** Animations must start and finish inside the 9:16 safe zone (`12%–72%` vertical, `70%–80%` max width). Do not fly text in from off-screen edges if it overlaps TikTok/Reels UI buttons.
* **Prefer CSS / Remotion Transforms:** Animate only `transform` (`translate`, `scale`), `opacity`, and `filter` for GPU-accelerated rendering and crisp 30fps/60fps exports.
---

## Appendix A — How this fits with video-typography

* **video-typography** decides where text sits, how big it is and how it stays readable. **This skill** decides how it moves. Lay out the block first, then animate it. An animation never moves text outside the video-typography safe box at any frame (x 162–918, critical text y 230–1382).
* Slide-up mask: the mask is the line's own box, so the text starts hidden inside the safe area. Nothing enters from the frame edges.

## Appendix B — Fast entrance, slow read

The entrance numbers in §1 are short, but that doesn't make the text feel rushed. What reads as "flying" is text that moves a long way, or leaves before it can be read. So:

* Keep entrances short (§1, §2), with a small travel distance: one line height for a mask reveal, 10 px for a word stagger.
* Make the **hold** generous: at least 1.2–2.0 s, or 0.3 s per word, whichever is longer. Multi-line blocks and price panels get more.
* Use hard cuts or short exits on the beat. Don't stack several moving elements at the same time.

## Appendix C — Brand defaults

* **Skincare and clinic brands** (for example Everyderm and Venus Medical) fall under *Aesthetic / Skincare / Wellness*. Use the **Slide-Up Mask Reveal** as the primary style and **Fade & Slight Blur Resolve** as the accent, usually for the closing line or CTA.
* Pop-in overshoot and typewriter styles don't suit a calm medical brand. Use them only when the user asks for a high-energy or POV piece.
* Two styles per video at most (§ intro). A hard cut doesn't count as a style.

## Appendix D — Rendering in a frame pipeline

When text is rendered as Playwright PNGs and composited frame by frame (see video-typography, Appendix C):

* **Render one PNG per line** (or per word for §2 D/E), all positioned within the full block layout. That keeps the block's centring fixed while lines animate separately (§4 "Reserve Layout Space").
* **Mask reveal:** for each line, paste only the part of its PNG that lies inside the line's own box, offset by `translateY` (110% → 0%). Stagger the lines by 60–100 ms.
* **Blur resolve:** apply a Gaussian blur whose radius eases from 8 px to 0, with a scale of 1.03 → 1.0 and opacity 0 → 1, over 400–600 ms.
* **Easing:** evaluate the cubic-bezier curves from §1 exactly (solve for t), rather than approximating them with a generic ease-out.
* At 30 fps, 350–450 ms is only 11–14 frames. Check the motion on a frame strip before the full render.

## Appendix E — Checklist

- [ ] One primary style and at most one accent, chosen from the §3 matrix.
- [ ] Entrances 200–450 ms (blur resolve up to 600 ms), exits shorter than entrances, with no linear easing.
- [ ] Every block holds for at least 1.2–2.0 s, or 0.3 s per word.
- [ ] Nothing jitters: layouts are reserved before words or lines appear.
- [ ] Every frame of every animation stays inside the video-typography safe box.
- [ ] Only transform, opacity and blur are animated.
