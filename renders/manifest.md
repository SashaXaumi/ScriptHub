# Renders manifest

Authoritative index. Newest first. One entry per render.

**Renders are stored in the Cloudflare R2 bucket `script-hub`** (account `Burgercube@gmail.com`), not in git. This manifest is the committed index; each entry's `Key:` field is the object key within the bucket. Provider URLs (Higgsfield CDN, fal CDN) expire — the bucket copy is canonical.

Workflow for a new render: download the result locally, then `rclone copy <file> r2:script-hub/<key>` (e.g. `rclone copy poster-003.png r2:script-hub/stills/`), then add an entry here with its `Key:`. Local files under `renders/stills/` and `renders/motion/` are gitignored — they're just a working cache. Fetch any render back with `rclone copy r2:script-hub/<key> <dest>`.

**Public preview URL:** the bucket is served at `https://script.nnole.com/<key>` — e.g. `https://script.nnole.com/stills/poster-002-hal-finds-the-body-v2.png`. Use these for shareable links. **Upload to the bucket *before* fetching the public URL** — Cloudflare caches 404s for ~4h, so probing a key before its object exists poisons the cache (workaround until it expires: append `?v=1` to bust it).

**Prompting:** see [`PROMPTING.md`](PROMPTING.md) before writing an image prompt.

**Each entry must name its source.** Add a `Provider:` field (`Higgsfield` or `fal`). For Higgsfield, `Job ID:` is the Higgsfield job UUID. For fal, record `Request ID:` (fal queue request id). Entries without a `Provider:` field predate this convention and are Higgsfield.

---

## Stills — Posters

### poster-003-the-visor (fal)
- **Provider:** fal
- **Request ID:** `019ee399-017b-7172-97b9-624693901566`
- **Key:** `stills/poster-003-the-visor-fal.png`
- **Model:** fal-ai/nano-banana-pro
- **Aspect:** 2:3
- **Resolution:** 2K (1696×2528)
- **Date:** 2026-06-19
- **Concept:** A single empty 2049-era EVA helmet adrift in the starfield. The visor mirrors a sharp starfield; behind it, dark and empty except a faint serene closed-eye face held inside — the man who drifted two thousand years. Echoes the planned opening and closing images.
- **Register:** Eerie / elegiac / mythic — Solaris, Sunshine, Beyond the Aquila Rift.
- **Notes:** First render written to the PROMPTING.md house style. Text control held (no junk typography). Face came out slightly more present than the "barely-there ghost" brief — could push fainter next pass.

### poster-004-heritage-site (v2, fal)
- **Provider:** fal
- **Request ID:** `019ee3a6-adb4-77d0-86ea-8799fd4d8bd9`
- **Key:** `stills/poster-004-heritage-site-v2-fal.png`
- **Model:** fal-ai/nano-banana-pro
- **Aspect:** 2:3
- **Resolution:** 2K (1696×2528)
- **Date:** 2026-06-19
- **Concept:** Canon-matched heritage site. Hero object is the **real weathered 2049 Columbia III lander** (gold-foil descent stage on legs, dust-scoured), with HAL's **crisp new engraving** of the JFK line on a clean low wall beside it, all **embedded in the grown Mars city** by District Columbus / UMDC — flowing organic architecture, distant spires, pink-ochre sky. A lone figure dwarfed at the lander's feet.
- **Register:** Reverent / monumental but grounded — 2001, Interstellar, For All Mankind, Blade Runner 2049.
- **Supersedes:** v1 (`stills/poster-004-heritage-site-fal.png`) — v1 was a generic ancient stone monolith in empty wilderness, which contradicted locked canon (real preserved lander, not a monument; embedded in the city, not dunes; the weathering belongs on the relic). Drove the bible lock in `locations/mars.md` (2026-06-19).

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
