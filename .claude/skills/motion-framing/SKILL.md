---
name: motion-framing
description: Keyframed zoom, camera drift, reframing and transition rules for short-form and social video. Use when animating stills or B-roll, adding push-ins or pull-outs, punch-in zooms on talking heads, reframing a person in 9:16, or choosing transitions between shots.
---

# Motion Framing & Zoom Keyframing Skill

Use these rules for keyframed zooms, camera drift, reframing, and transitions so no shot ever feels static or amateurish.

---

## 1. Continuous Slow Drift (Static Clips & B-Roll)

Never leave a clip completely frozen. Apply a subtle, continuous scale keyframe from the first frame to the last frame of the shot:

* **Push-In (Focus / Tension):** Keyframe scale from **`1.00x` → `1.06x–1.08x`** with linear or very gentle ease.
* **Pull-Out (Reveal / Ending):** Keyframe scale from **`1.08x` → `1.00x`**.
* **Rule:** Keep the anchor point locked on the **subject's eyes or the hero product**, not blindly in the mathematical center.

## 2. Punch-In Zooms (Talking-Head Emphasis)

Use instant or fast keyframed zooms to break up monotony and emphasize key points without needing a second camera:

* **Hard Punch-In (Cut-Style):** Instantly step scale from **`1.00x` → `1.12x–1.18x`** on the exact frame of an emphasized sentence or word.
* **Smooth Keyframed Zoom (Emphasis):**
  * Scale `1.00x` → `1.10x` over `250ms–400ms`
  * Easing: **Ease-out** (`cubic-bezier(0.16, 1, 0.3, 1)`) so it snaps into place smoothly.
* **Reframing Offset:** Whenever zooming in on a person, adjust `translateY` slightly downward so the subject's eyes remain on the **upper third line** (\~33% from the top of the frame).

## 3. Transitions (Studio Over Amateur)

* **Default to Hard Cuts:** `85%–90%` of cuts in high-performing social videos should be clean **hard cuts** aligned to beats or speech.
* **Approved Stylized Transitions (Use Sparingly):**
  * **Whip Pan / Directional Slide:** `150ms–250ms` fast slide with **motion blur** enabled.
  * **Match Cut:** Align two shots with similar shapes/positions (e.g., hand movement to product movement).
  * **Subtle Zoom Transition:** Fast scale-up (`1.0x` → `1.3x`) into the cut with light blur.
* **Avoid:** Cheesy 3D flips, star wipes, spin transitions, and slow `1s+` cross-dissolves between unrelated B-roll.
---

## Appendix — Notes for a frame pipeline

* **Drift on every shot:** apply the §1 scale from the shot's first frame to its last, with the crop centre on the subject's eyes or the product. Stills (Ken Burns) count as static clips.
* **Reusing a clip:** if a clip has to appear twice, give the second use a different move (push-in versus pull-out), a different anchor, a horizontal flip or a tighter crop. It should never look like the same shot again.
* **Source resolution:** a 1.18× punch-in on 1080p crops to about 915 px wide. Use sources of at least 1.2× the output size for punch-ins, or keep zooms to 1.08× or less on low-resolution footage.
* **Eyes on the upper third:** after any zoom on a person, the eyes should sit near y ≈ 640 in a 1920-tall frame.
* **Transitions:** default to hard cuts on the beat. If a stylised transition is used, at most one or two per 15 s video, chosen from the §3 list. A 0.2–0.4 s fade to a dark or white frame is acceptable only for a deliberate scene or tone change, never as the default cut.
* **Brand videos:** for calm clinic or skincare brands, prefer slow push-ins, gentle pull-outs for reveals and endings, and match cuts. Use whip pans sparingly.
