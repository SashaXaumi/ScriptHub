# Renders manifest

Authoritative index. Newest first. One entry per render.

**Renders are stored in the Cloudflare R2 bucket `script-hub`** (account `Burgercube@gmail.com`), not in git. This manifest is the committed index; each entry's `Key:` field is the object key within the bucket. Provider URLs (Higgsfield CDN, fal CDN) expire — the bucket copy is canonical.

Workflow for a new render: download the result locally, then `rclone copy <file> r2:script-hub/<key>` (e.g. `rclone copy poster-003.png r2:script-hub/stills/`), then add an entry here with its `Key:`. Local files under `renders/stills/` and `renders/motion/` are gitignored — they're just a working cache. Fetch any render back with `rclone copy r2:script-hub/<key> <dest>`.

**Public preview URL:** the bucket is served at `https://script.nnole.com/<key>` — e.g. `https://script.nnole.com/stills/poster-002-hal-finds-the-body-v2.png`. Use these for shareable links. **Upload to the bucket *before* fetching the public URL** — Cloudflare caches 404s for ~4h, so probing a key before its object exists poisons the cache (workaround until it expires: append `?v=1` to bust it).

**Prompting:** see [`PROMPTING.md`](PROMPTING.md) before writing an image prompt.

**Each entry must name its source.** Add a `Provider:` field (`Higgsfield` or `fal`). For Higgsfield, `Job ID:` is the Higgsfield job UUID. For fal, record `Request ID:` (fal queue request id). Entries without a `Provider:` field predate this convention and are Higgsfield.

---

## Stills — Posters

### poster-003-the-visor (v3, fal) — CURRENT
- **Provider:** fal
- **Request ID:** `019ee3c6-4300-70b1-a8d2-721199e9b568`
- **Key:** `stills/poster-003-the-visor-v3-fal.png`
- **Model:** fal-ai/nano-banana-pro/edit (image-to-image)
- **Edited from:** v1 (`stills/poster-003-the-visor-fal.png`)
- **Aspect:** 2:3
- **Resolution:** 2K (1696×2528)
- **Date:** 2026-06-19
- **Concept:** v1's exact look, **edited** (not regenerated) to fix its two issues — a proportionate suited body added below the helmet, and the visor planet turned into unmistakable **Mars** (rust-red, dark markings). His serene closed-eye face, the starfield reflection, and v1's photographic feel are preserved. Echoes the planned opening and closing images.
- **Register:** Eerie / elegiac / mythic — Solaris, 2001, Beyond the Aquila Rift, Gravity.
- **Why an edit:** v2 (fresh text-to-image gen) lost v1's quality — read as composited/photoshopped, head disproportionate to the suit, Mars not reading as a reflection. Editing v1 directly kept the look that worked and changed only the two things that were wrong.

### poster-003-the-visor (v2, fal — REJECTED)
- **Provider:** fal
- **Request ID:** `019ee3b7-e7f0-76e0-9f09-9d2594f27a13`
- **Key:** `stills/poster-003-the-visor-v2-fal.png`
- **Model:** fal-ai/nano-banana-pro
- **Aspect:** 2:3 · **Resolution:** 2K · **Date:** 2026-06-19
- **Concept:** Fresh text-to-image attempt at "body + Mars." Had the right elements but lost v1's quality: composited/photoshopped feel, head too small for the suit, Mars not reading as a reflection.
- **Superseded by:** v3 (the v1 edit). Kept for record.

### poster-003-the-visor (v1, fal — base for v3)
- **Provider:** fal
- **Request ID:** `019ee399-017b-7172-97b9-624693901566`
- **Key:** `stills/poster-003-the-visor-fal.png`
- **Model:** fal-ai/nano-banana-pro
- **Aspect:** 2:3 · **Resolution:** 2K · **Date:** 2026-06-19
- **Concept:** The original — best-looking visor render, but a disembodied floating helmet and the visor planet read as Earth. Its look was strong enough to keep and edit (→ v3) rather than discard.

### poster-004-heritage-site (v3, fal)
- **Provider:** fal
- **Request ID:** `019ee3b1-76bb-7e33-951f-2c4b020541f0`
- **Key:** `stills/poster-004-heritage-site-v3-fal.png`
- **Model:** fal-ai/nano-banana-pro
- **Aspect:** 2:3
- **Resolution:** 2K (1696×2528)
- **Date:** 2026-06-19
- **Concept:** Heritage site with the **canon-correct lander**: a NASA DRA-style **Mars descent stage** — broad blunt aeroshell body, four splayed legs, scorched/weathered hull, faded NASA + US markings, empty ascent-vehicle ring on top, retropropulsion engines beneath. HAL's crisp engraved JFK wall beside it; embedded in the grown Mars city (curvilinear architecture, distant spires, pink-ochre sky); lone figure dwarfed at a landing leg.
- **Register:** Reverent / monumental but grounded — 2001, Interstellar, For All Mankind, Blade Runner 2049.
- **Supersedes:** v2 — v2's lander read as an Apollo Moon LM (spindly, gold-foil), wrong for a Mars-atmosphere entry vehicle. Drove the lander lock in `locations/the-spaceship.md` (NASA DRA descent/ascent vehicle).

### poster-004-heritage-site (v2, fal — OFF-CANON lander)
- **Provider:** fal
- **Request ID:** `019ee3a6-adb4-77d0-86ea-8799fd4d8bd9`
- **Key:** `stills/poster-004-heritage-site-v2-fal.png`
- **Model:** fal-ai/nano-banana-pro
- **Aspect:** 2:3
- **Resolution:** 2K (1696×2528)
- **Date:** 2026-06-19
- **Concept:** Correct site/placement/engraving (grown city, crisp JFK wall), but the hero lander rendered as a gold-foil Apollo-style Moon lander.
- **Superseded by:** v3. **Off-canon** only on the lander (a Moon LM, not a Mars descent stage). Kept for record; the placement/city/engraving were all right and carried into v3.

### poster-004-heritage-site (v1, fal — OFF-CANON)
- **Provider:** fal
- **Request ID:** `019ee399-79e7-77b0-8ec1-816148f5e2b3`
- **Key:** `stills/poster-004-heritage-site-fal.png`
- **Model:** fal-ai/nano-banana-pro
- **Aspect:** 2:3
- **Resolution:** 2K (1696×2528)
- **Date:** 2026-06-19
- **Concept:** A weathered stone monolith etched with the JFK line, single figure at its base, empty ochre desert.
- **Superseded by:** v2 above. Kept for record. **Off-canon:** a monument (canon is the real lander), eroded stone (the words are a recent engraving + an audio recording), and wilderness (the site sits in the grown city). The mismatch prompted the worldbuilding pass that locked the site's placement and hero object.
- **Notes:** Still useful as proof nano-banana-pro renders in-image text correctly.

### poster-002-hal-finds-the-body (fal)
- **Provider:** fal
- **Request ID:** `019ee378-b655-7c03-99b4-6b0b5f20c62c`
- **Key:** `stills/poster-002-hal-finds-the-body-fal.png`
- **Model:** fal-ai/nano-banana-pro
- **Aspect:** 2:3
- **Resolution:** 2K (1696×2528)
- **Date:** 2026-06-19
- **Concept:** The poster-002 v2 concept (HAL ring approaching Cole's body) re-rendered on fal to test the new fal.ai pipeline. Ring form rendered correctly first try.
- **Notes:** First fal render — pipeline validation. Two off-notes for any real pass: the model auto-added title/tagline text ("ETERNITY'S ECHO"), and gave the helmet visor a red HAL-9000-style glow (off-canon — HAL is the ring, not a red eye). Add "no text" + remove red visor next time.

### poster-002-hal-finds-the-body (v2)
- **Provider:** Higgsfield
- **Job ID:** `9c4fe9f4-5f25-4840-8722-8ed61031629b`
- **Key:** `stills/poster-002-hal-finds-the-body-v2.png`
- **Model:** nano_banana_2
- **Aspect:** 2:3
- **Date:** 2026-06-19
- **Concept:** Same as v1, but HAL pushed to her actual form — a head-sized matte-black ring (synchrotron with all systems integrated into the loop), faint warm-orange glow tracing the inner circumference. Hard "NOT a gun / NOT a missile / NOT a probe — a ring" constraint in the prompt.
- **Supersedes:** v1 (`329cd1ec-b016-4fcb-825a-b8f21df1f95a`) — v1 rendered HAL as an elongated probe / gun shape, wrong.

### poster-002-hal-finds-the-body (v1)
- **Provider:** Higgsfield
- **Job ID:** `329cd1ec-b016-4fcb-825a-b8f21df1f95a`
- **Key:** `stills/poster-002-hal-finds-the-body-v1.png`
- **Model:** nano_banana_2
- **Aspect:** 2:3
- **Date:** 2026-06-19
- **Concept:** HAL approaching Cole's frozen body in the far Oort cloud. Two thousand years of silence; the moment the story restarts. Vast negative space, single dim running light on the drone, body in relaxed near-fetal drift.
- **Register:** Heroic / first-contact / Beyond-the-Aquila-Rift. Closer to the XPRIZE tonal target than poster-001.
- **Notes:** B-side concept.

### poster-001-brute-force-grid
- **Provider:** Higgsfield
- **Job ID:** `6fb0e238-2df9-4eed-b5da-6afc8a5e3ab7`
- **Key:** `stills/poster-001-brute-force-grid.png`
- **Model:** nano_banana_2
- **Aspect:** 2:3
- **Date:** 2026-06-19
- **Concept:** Infinite grid of glass chambers receding into the void, identical Cole in each, one Cole in the foreground with helmet off and eyes open — the only instance aware he is an instance. The Act-2 opening image as poster.
- **Register:** Elegiac / philosophical / Solaris. The title made visual.
- **Notes:** A-side concept. The reveal lands only after a few seconds of looking — mirrors how the film works.

---

## Stills — Keyart

*(none yet)*

## Stills — References

*(none yet)*

## Stills — Concepts

*(none yet)*

## Motion — Trailer

*(none yet)*

## Motion — Beats

*(none yet)*

## Motion — Tests

*(none yet)*
