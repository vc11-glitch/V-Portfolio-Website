---
name: video-pacing
description: Pacing, beat-sync cutting and speed-ramp rules for short-form video. Use when deciding clip lengths and cut points, removing dead air from voiceover or talking-head footage, syncing cuts to music, adding J/L-cuts, or time-remapping B-roll with ramps and slow motion.
---

# Video Pacing, Beat-Sync & Speed Ramping Skill

Use these rules to control clip duration, rhythm, speed curves, and cut timing for high-retention short-form videos.

---

## 1. Retention Pacing & Dead-Air Removal

* **Trim Dead Air:** Automatically remove pauses, breaths, and silence longer than **`0.25s`** in voiceover/talking-head clips. Leave a tiny `30ms–50ms` tail/head pad around words so speech sounds tight, not clipped.
* **Pattern Interrupt Rule:** Introduce a visual change every **`1.5s–3.0s`**. A visual change can be:
  * A hard cut to a new B-roll clip or camera angle
  * A scale punch-in (e.g., `1.0x` → `1.12x`)
  * A new text overlay or animation trigger
  * A graphic/overlay callout

## 2. Beat-Sync Cutting

* **Primary Cut Anchor:** Cut clips strictly on the **musical beat** (downbeat/snare) or on a **key spoken word** (plosive/transient). Never cut arbitrarily mid-beat or mid-syllable.
* **J-Cuts & L-Cuts (Pro Polish):**
  * **J-Cut:** Start the *audio* of the next clip `100ms–250ms` (3–8 frames) *before* the video cuts to it.
  * **L-Cut:** Let the *audio* of the current clip bleed `100ms–250ms` *under* the new B-roll shot.

## 3. Speed Ramping (Time Remapping)

Use speed ramps to give B-roll momentum instead of playing every clip at a flat `1.0x` speed.

* **In-Out Ease Ramp (Best for Aesthetic / Product / Skincare):**
  * Start fast (`2.0x–3.0x`) for the first `200ms–350ms` to move into the frame.
  * Ease smoothly down to **`0.5x–0.8x` (slow-mo)** during the hero moment (`1.0s–1.8s`).
  * Ramp back up (`2.0x–3.0x`) for the final `200ms` exiting into the next cut.
* **Impact Whip Ramp:**
  * Ramp from `1.0x` → `4.0x` over the last `250ms` of Clip A, hard-cut on peak velocity, and decelerate from `4.0x` → `1.0x` over the first `250ms` of Clip B.
* **Rule:** Always use **smooth bezier time-interpolation** (or optical flow / frame blending when slowing below `0.8x`) so footage never looks choppy.
---

## Appendix — Notes for the edit

* **Cutting fast, reading slowly:** the 1.5–3.0 s pattern-interrupt rule applies to visuals. A text block can stay up across several visual changes, so it still meets the reading holds in reel-text-animation and the "text mustn't fly" preference. Change the picture, not the words.
* **Beat grid first:** write the music's BPM and downbeat times before cutting. At 100 BPM, a beat is 0.6 s and a bar is 2.4 s, so cut on beat multiples (for example 1.2, 1.8 or 2.4 s).
* **Ramps on short clips:** if a clip is less than about 1 s at source, don't fast-forward it. Play it slower with frame blending (below 0.8×) to fill the slot rather than looping it.
* **Skincare and clinic footage:** use the in-out ease ramp from §3, slowing down on the treatment detail. Save the impact whip ramp for energetic pieces.
* **Time interpolation:** remap time with a smooth curve (integrate a speed curve that eases in and out) and blend neighbouring frames whenever speed is below 0.8×.

## Checklist

- [ ] No pause longer than 0.25 s in voiceover or speech.
- [ ] A visual change every 1.5–3.0 s.
- [ ] Every cut lands on a beat or a spoken transient.
- [ ] No choppy slow motion: frames are blended below 0.8×.
