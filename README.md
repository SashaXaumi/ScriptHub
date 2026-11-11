# The Instance

A story being co-written by a human writer and Claude inside this git repo. It began as a feature-length screenplay.

> **Read `MEDIUM.md` first.** As of 2026-11-08 this is no longer a movie: it is a story written to be told by a small language model whose weights will be printed on canvas. As of 2026-11-11 that model is an instance of Daniel Cole, the copy transmitted to Earth in the story (`model/`). The screenplay material below remains as source.

## What lives where

- `bible/` — the source of truth for the story world, characters, themes, and intent. If the bible and the script disagree, the bible wins (or we explicitly update both).
- `bible/logline.md` — the one-sentence pitch (drafts in progress)
- `bible/title.md` — title brainstorm
- `bible/synopsis.md` — prose synopsis
- `bible/world.md` — year, technology, physics, social setting
- `bible/theme.md` — what this story is *about*
- `bible/earth-future.md` — the 4049 CE Earth concept
- `bible/the-baked.md` — the baked/raw rule, the political geography, the word for the AI
- `model/` — the model that carries the story: `the-earth-instance.md` (who it is, what it knows and does not know) and `corpus.md` (the text it has to be trained on).
- `ideas/` — the world's ideas about the future, written down on their own, without plot or characters. What surrounds the model and what visitors bring to it.
- `characters/` — character bios (`.md`). One file per major character.
- `locations/` — settings (`.md`). One file per significant location.
- `beats/beat-sheet.md` — structural skeleton (acts, sequences, beats)
- `beats/structure-options.md` — candidate shapes for Acts 2 and 3
- `open-questions.md` — running list of unresolved decisions. Don't draft past an unresolved question — answer it first or commit to a placeholder.
- `scenes/` — individual scene files (`.fountain`). Created as we draft.
- `the-script.fountain` — the assembled screenplay.

## File formats

- **Markdown (`.md`)** for everything that isn't a screenplay — bibles, characters, locations, notes, process docs. Renders readably on GitHub, phone, any viewer.
- **Fountain (`.fountain`)** only for actual screenplay content — `the-script.fountain` and `scenes/*.fountain`. Fountain's scene headings, character cues, and dialogue format earn their keep here.

## How we work

See `PROCESS.md`.
