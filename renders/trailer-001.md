# Trailer 001 — draft teaser (~48s)

First motion piece. A *draft* teaser cut from the four locked poster looks plus two new
keyframes, animated per shot, with title cards and a music bed. Purpose: feel the tone in
motion, not final marketing.

**Title used: INSTANCE — a placeholder.** It's the A-side poster word from
`bible/title.md`; the title is not locked. Swap the card when it is.

**Canon guardrails observed:** no voice-over (film rule, extended to this draft), no JFK
audio or "because they are hard" wording (heard once, Act 3, reserved), HAL is a
matte-black ring (no red eye), 2049-era suit, DRA-style descent stage at the heritage site.

## Structure

| # | Element | Dur | Content |
|---|---------|-----|---------|
| 1 | CARD | 2.5s | IN 2049, HUMANITY WENT TO MARS. |
| 2 | SHOT — The visor | 5s | Cole's face behind the visor, starfield + Mars reflected, breath fog. Slow push-in. From `stills/poster-003-the-visor-v3-fal.png` recomposed 16:9. |
| 3 | SHOT — The burn | 5s | Columbia III braking burn; tiny suited figure drifting clear. New keyframe. |
| 4 | CARD | 2.5s | ONE OF THEM DIDN'T COME HOME. |
| 5 | CARD | 2.5s | TWO THOUSAND YEARS LATER |
| 6 | SHOT — The ring | 5s | HAL's matte-black ring approaching the frozen body, far Oort cloud. From `stills/poster-002-hal-finds-the-body-fal.png`, edited (junk title + red visor glow removed) and recomposed 16:9. |
| 7 | SHOT — The grid | 5s | Infinite grid of chambers, identical Coles. From `stills/poster-001-brute-force-grid.png` recomposed 16:9. |
| 8 | CARD | 2.5s | HE LEFT EARTH TO MAKE HISTORY. |
| 9 | SHOT — The heritage site | 5s | Weathered descent stage in the grown Mars city, lone figure. From `stills/poster-004-heritage-site-v3-fal.png` recomposed 16:9. |
| 10 | CARD | 2.5s | HE RETURNED TO FIND HE *IS* ONE. |
| 11 | SHOT — Outbound | 5s | Two figures from behind in a minimal virtual space, unfamiliar starfield. They are not looking back. New keyframe (final-image proposal, beat 29). |
| 12 | TITLE | 3.5s | INSTANCE (working title) |
| 13 | CARD | 2s | A SCREENPLAY IN PROGRESS (small) |

## Pipeline

- Keyframes: `fal-ai/nano-banana-pro` (new) / `fal-ai/nano-banana-pro/edit` (recompositions), 16:9, 2K — per `PROMPTING.md` (edit-over-regenerate).
- Motion: `fal-ai/kling-video/v2.5-turbo/pro/image-to-video`, 5s per shot ($0.07/s).
- Music: `fal-ai/stable-audio-25/text-to-audio`, ~50s sparse elegiac cue.
- Assembly: ffmpeg on the Pi — drawtext cards (thin sans, generous letter-spacing), crossfades, 1080p H.264.
- Storage: R2 `script-hub` per `manifest.md` (`motion/` for clips + cut, `stills/` for keyframes).

Job IDs / keys live in `manifest.md` entries, not here.
