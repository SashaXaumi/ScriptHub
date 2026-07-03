# Trailer 002 — "WE CHOOSE" (Future Vision XPRIZE submission cut)

Replaces trailer-001 (draft teaser) as the submission piece. Target: **≤3:00** + sponsor
end card, 1080p MP4, general audiences, English. Deadline 2026-08-15.

## The reframe

Trailer-001 cut the story as an eerie identity mystery. That is the film's *texture*, but
it is the wrong register for this prize — and it buries the story's rarest asset: this is
a genuinely **optimistic AI story**. The pitch of this cut:

> **Humanity taught its machines to explore. The machines' first act of free devotion
> was to come back for the human who never made it home.**

The trailer is narrated by **HAL** — not film voice-over (the film's no-VO rule stands;
these are *her* trailer-only dialogue lines, in her canon voice: patient, kind, complete
sentences, capable of rare humor). A kind machine telling you how she spent her whole
short life bringing one lost man home. That voice *is* the differentiation: every other
AI trailer is a warning; this one is a love letter from the descendant.

**Title used: WE CHOOSE** — from the bible's candidate list (JFK: "We choose to go to
the Moon…"). Chosen for this submission because it is active, communal, optimistic, and
quietly carries the film's deepest mechanics (HAL's consent architecture; the dual
outcome — both lives chosen). INSTANCE reads cold for this venue. Title remains unlocked
for the film itself.

## Judging-criteria mapping

- **Concept & execution:** one continuous visual grammar (below), one voice, one cue.
- **Scale & ambition:** 2049 launch → 4049 interstellar departure; 2,000 years framed as
  *one unbroken going*.
- **Inclusive prosperity:** Mars plaza shot — the baked civilization, body-diverse,
  cohabited, nobody remarks on it; a returning founder welcomed by all of them.
- **Tech in storytelling:** the scan (reading a frozen mind synapse-by-synapse), the
  baking, the ring itself — every technology on screen is an instrument of care.

## Visual grammar (fresh art direction — supersedes the poster looks)

**The warm circle in the dark.** Every shot contains exactly one circle of warm light
against darkness or gold: HAL's ring-glow → the visor → the engine burn → Mars's disc →
the plaza gathering → the new sun. Light behaves like attention; attention behaves like
care. Palette: void-black + amber/gold. Camera: slow reverent pushes, no shake.

## Structure & VO script

| # | Shot | Dur | HAL (VO) |
|---|------|-----|----------|
| S1 | COLD OPEN — black; a far warm-orange circle grows; the matte-black ring drifts past camera | 10s | "Two thousand years ago, humanity lost an astronaut." |
| S2 | THE BODY — frozen astronaut, fetal drift; the ring's glow arrives, touches his visor | 8s | "I was born nineteen years ago. I went to find him." |
| — | CARD: `2049` | 2.5s | |
| S3 | LAUNCH — dawn marsh, birds scatter, Columbia III rises on chemical fire | 8s | "In 2049, four people flew to Mars. A repair ran long." |
| S4 | THE THROW — suited figure pushes clear; engines ignite; ship pulls away; his visor holds a ring of fire | 10s | "The engineer pushed clear, so the engines could fire. The mission lived. He drifted." |
| — | CARD: `4049` | 2.5s | |
| S5 | THE SCAN — frozen face; threads of amber light woven across it by firefly micro-robots | 10s | "It took three years to reach him. Three more to read him — one hundred trillion synapses, one at a time. I did not mind. He had waited longer." |
| S6 | THE WAKE — infinite white; Cole sits up; the small ring hovers, tilts, curious | 10s | "He asked why a machine would cross a quarter of a light-year for one lost man." |
| S7 | THE JOURNEY — ring + shimmer-trail crossing the void, Mars swelling | 8s | "Because everything I am descends from people who go." |
| S8 | HOMECOMING — golden-hour grown city; body-diverse crowd fills a circular plaza, faces up; the ring descends in gold light | 12s | "We kept the ground where his crew landed. We kept the words that sent them. We grew a world worth waking up in." |
| S9 | THE RELIC — weathered DRA descent stage in the precinct; a bare hand flat on a scorched leg; engraving soft behind | 8s | *(music only)* |
| S10 | HE CAME HOME — Cole^Mars's eyes open in sunlight; breath; a hand helps him up; faint smile | 10s | "He came home." |
| S11 | AND HE KEPT GOING — the ring sails toward an unfamiliar sun; around it, faint as an aurora, a golden virtual field where two small figures walk | 10s | "And he kept going. Both are true. … That is my favorite part." |
| — | TITLE: `WE CHOOSE` (+ "a feature screenplay") | 6s | |
| — | END SLATE: #FutureVisionXPRIZE + sponsor end-card placeholder | 4s | |

Runtime ≈ 2:00 footage + cards ≈ **2:15–2:30** with edit holds. Comfortably inside 3:00.

**Canon guardrails held:** HAL is a head-sized matte-black ring, warm orange inner glow,
never a red eye. 2049-era NASA/USSF suits. DRA descent stage. The JFK line appears only
as the (canonical) engraving, defocused — the film still saves the audio for Act 3. No
film-VO rule broken (trailer dialogue ≠ film narration).

## Pipeline

- Keyframes: `fal-ai/nano-banana-pro`, 16:9 2K, per `PROMPTING.md`; fixes via `/edit`.
- Motion: `fal-ai/kling-video/v3/pro/image-to-video`, `generate_audio: false`, per-shot durations above.
- VO: `fal-ai/minimax/speech-02-hd`, calm female voice, speed ~0.95.
- Music: `fal-ai/elevenlabs/music`, one continuous ~150s instrumental cue (solo piano →
  strings → full warm swell at S8 → intimate piano at S11 → resolve under title).
- Assembly: ffmpeg on the Pi, 1920×1080 H.264 + AAC.
- Storage: R2 `script-hub` — keyframes `stills/tr2-*`, clips `motion/tr2-*`, master `motion/trailer-002-we-choose.mp4`.

## Submission checklist

- [ ] Master ≤3:00, 1080p, MP4 ✅ by construction
- [ ] Sponsor end card — **placeholder slate in master; replace with official asset before upload**
- [ ] `#FutureVisionXPRIZE` in YouTube title/description
- [ ] Unlisted YouTube link, submitted via competition Slack
- [ ] Cover sheet: logline + synopsis (≤300w) + personal statement (≤300w) — `submission/`
- [ ] Treatment ≤12pp — `submission/`
