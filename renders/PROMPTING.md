# Render prompting guide

How to write image prompts for stills (posters, keyart, concepts). Distilled from the
prompt behind `poster-002-hal-finds-the-body (v2)` — the strongest render so far. These
are *our* conventions, not provider docs: neither the Higgsfield nor fal MCP ships a
prompt guide. Models used here (nano_banana_2 / fal-ai/nano-banana-pro) reward long,
explicit, specific prompts.

## The shape of a good prompt

Work top-down, concrete to abstract:

1. **Format first.** Open with the artifact and aspect: *"Vertical movie poster, 2:3 aspect ratio."* Don't bury it.
2. **Setting, with negatives.** State what the scene is *and what it is not*: *"extreme deep space, the far Oort cloud — utter blackness scattered with sharp pinpoint distant stars, no nebulas, no gas clouds, no color cast."* Negatives kill the model's defaults.
3. **Subject, concretely.** Specific, physical, period-anchored detail beats adjectives: *"2049-era NASA / U.S. Space Force white spacesuit, helmet on with reflective visor, frozen, drifting in a relaxed near-fetal posture, very slightly tumbling."*
4. **Over-constrain anything the model gets wrong.** For HAL's ring, the winning prompt piled on synonyms *and* explicit negatives: *"a torus, a halo, a donut, a circle… shaped like a wedding ring, not like a probe. NO gun barrel. NO missile shape. NO protruding antennas. JUST a ring."* Repetition is a feature here, not sloppiness. (v1 under-constrained the ring and rendered a gun.)
5. **Control text explicitly.** These models add typography unprompted. Either specify it exactly — *"title 'INSTANCE' in thin clean uppercase modernist sans-serif, generously kerned, white"* — or forbid it: *"No tagline. No billing block. No credits text."* (The fal test omitted this and got a junk title, "ETERNITY'S ECHO.")
6. **Tonal / reference anchors.** Name touchstones: *"Beyond the Aquila Rift, Solaris (Tarkovsky 1972), 2001, Interstellar… a Criterion Collection one-sheet, not a multiplex poster."*
7. **Medium + realism.** Pin the rendering: *"Cinematic photographic realism, not illustration, not concept art."*
8. **Composition & negative space.** Say where things sit and how much emptiness: *"Vast empty negative space dominates the composition — mostly black."*
9. **State the emotional intent.** One line on what the image is *for*: *"The scale contrast is the entire emotional point: a thing the size of his head, looking for him across two thousand years."*

## Fixing a render: edit, don't regenerate

When a render is *mostly right* and needs a targeted fix (add/remove an element, change a colour, adjust one object), **edit the existing image** instead of writing a new prompt — a fresh text-to-image roll will lose the look that was working. Use the image-to-image endpoint `fal-ai/nano-banana-pro/edit`: pass the current render's bucket URL in `image_urls` and a prompt that (a) explicitly says to keep the face/composition/style EXACTLY, and (b) names only the specific changes. (Example: poster-003 v2 was a fresh gen and came out composited and mis-proportioned; v3 edited v1 directly and kept its quality.) Only go back to text-to-image when the concept itself is wrong.

## Watch-outs

- **Stray descriptors leak.** Loose wording produces off-canon motifs — the fal test invented a red HAL-9000 visor glow because the prompt wasn't tight. Say only what you mean.
- **Canon over vibe.** Check the relevant `characters/` and `locations/` files before writing — HAL is a matte-black ring, never a red eye; the suit is 2049-era. The bible wins.
- **One control per problem.** If the model misses something, add a constraint and a negative for *that* thing rather than rewriting the whole prompt.

## Reference: the prompt to imitate

The full text of the `poster-002 v2` prompt is preserved in its render's job params (Higgsfield
job `9c4fe9f4-5f25-4840-8722-8ed61031629b`). When in doubt, start from its structure.
