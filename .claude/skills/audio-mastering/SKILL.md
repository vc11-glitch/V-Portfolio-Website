---
name: audio-mastering
description: Loudness, voiceover, music-ducking and sound-effect mixing rules for short-form social video. Use when mixing or mastering a reel's audio, setting LUFS and true-peak targets, levelling music under voiceover, side-chain ducking, EQ carving, or placing sound effects on text reveals, cuts and hooks.
---

# Audio Mastering, Ducking & SFX Skill

Use these rules whenever processing voiceovers, background music, and sound effects (SFX) for short-form social media videos (Reels, TikTok, YouTube Shorts).

---

## 1. Loudness & Mastering Targets

* **Integrated Loudness:** Normalize the final mixed audio track to **`-14 LUFS`** (stereo, ±1 LU) so platforms do not crush or over-compress the mix.
* **True Peak Ceiling:** Cap true peaks at **`-1.0 dBTP`** to prevent clipping on phone speakers.
* **Voiceover (VO) Clarity:**
  * Target VO peaks around **`-6 dB` to `-3 dB`**.
  * Apply a **High-Pass Filter (HPF)** at `80Hz–100Hz` to remove rumble and mic bumps.
  * Apply light **compression** (Ratio `3:1`, Threshold `-18 dB`, Attack `10ms`, Release `80ms`) so quiet and loud syllables sit evenly.

## 2. Music Leveling & Sidechain Ducking

* **Music Bed Level (Under VO):** Set background music **`-18 dB` to `-22 dB`** below the voiceover level.
* **Music Bed Level (No VO / B-Roll Only):** Lift music smoothly to **`-10 dB` to `-8 dB`**.
* **Sidechain Ducking Parameters:**
  * **Duck Amount:** Drop music by `8–12 dB` automatically whenever voiceover audio is detected.
  * **Attack:** `30ms–60ms` (ducks cleanly right before the first spoken word).
  * **Release:** `250ms–400ms` (swells back up naturally during pauses).
* **EQ Carving (Optional but Studio-Grade):** Dip the music track by `-2 dB` to `-4 dB` in the `1kHz–3kHz` range where human speech lives so the voice cuts through without turning the music completely off.

## 3. Sound Effects (SFX) Syncing

* **Subtlety Rule:** Keep SFX mixed **`-14 dB` to `-18 dB`**—they should be *felt*, not distractingly loud.
* **Event-to-SFX Mapping:**
  * **Slide-Up / Mask Text Reveal:** Soft air *whoosh* (`150ms–300ms`), peaked right as the text lands.
  * **Pop-In / Scale Bounce Text:** Subtle *pop*, *bubble*, or *soft click* synced to frame 1 of the scale overshoot.
  * **Fast Scene Cut / Speed Ramp:** Tight *riser* leading into the cut, ending on a soft *thump* or *whoosh* at the exact cut frame.
  * **Hook Entrance (0.0s):** Optional low *sub-drop* or subtle *shutter click* to anchor attention immediately.
---

## Appendix — Notes for an ffmpeg pipeline

* **Master:** finish with `loudnorm=I=-14:TP=-1.0:LRA=11`, using the two-pass measure-then-apply mode when possible. Check the result with `ebur128`: aim for -14 LUFS ±1 and true peak at -1.0 dBTP or lower.
* **Voiceover chain:** `highpass=f=90`, then `acompressor=ratio=3:threshold=-18dB:attack=10:release=80`.
* **Ducking:** `sidechaincompress` with the voiceover as the key (attack 30–60 ms, release 250–400 ms, about 8–12 dB of reduction). Add the optional `equalizer=f=2000:t=q:w=1:g=-3` on the music bus.
* **Music only, no voiceover:** the bed sits at about -10 to -8 dB before the master. Don't automate ducking when there's no voice.
* **Sound effects, sparingly:** §3 maps an effect to each event type, but that's a menu, not a requirement. In a 15 s reel use about three or four effects at most (for example a hook hit and one or two text landings), each at -14 to -18 dB. Where the music already has a hit on that frame, skip the extra effect.
* **Length:** the audio must end with, or just after, the final frame. Fade the music out over the last 0.5–1.0 s rather than cutting it off.

## Checklist

- [ ] Integrated loudness -14 LUFS ±1, true peak -1.0 dBTP or lower.
- [ ] Voiceover clear above the music, with ducking only where there's speech.
- [ ] Sound effects few, quiet and on the exact frame.
- [ ] Audio length matches the video, with no abrupt cut at the end.
