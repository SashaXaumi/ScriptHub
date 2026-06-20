# Renders manifest

Authoritative index. Newest first. One entry per render.

**Renders are stored in the Cloudflare R2 bucket `script-hub`** (account `Burgercube@gmail.com`), not in git. This manifest is the committed index; each entry's `Key:` field is the object key within the bucket. Provider URLs (Higgsfield CDN, fal CDN) expire — the bucket copy is canonical.

Workflow for a new render: download the result locally, then `rclone copy <file> r2:script-hub/<key>` (e.g. `rclone copy poster-003.png r2:script-hub/stills/`), then add an entry here with its `Key:`. Local files under `renders/stills/` and `renders/motion/` are gitignored — they're just a working cache. Fetch any render back with `rclone copy r2:script-hub/<key> <dest>`.

**Public preview URL:** the bucket is served at `https://script.nnole.com/<key>` — e.g. `https://script.nnole.com/stills/poster-002-hal-finds-the-body-v2.png`. Use these for shareable links.

**Prompting:** see [`PROMPTING.md`](PROMPTING.md) before writing an image prompt.

**Each entry must name its source.** Add a `Provider:` field (`Higgsfield` or `fal`). For Higgsfield, `Job ID:` is the Higgsfield job UUID. For fal, record `Request ID:` (fal queue request id). Entries without a `Provider:` field predate this convention and are Higgsfield.

---

## Stills — Posters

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
