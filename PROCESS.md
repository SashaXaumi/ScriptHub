# Creative process

This is the working pipeline. It's not strict — we loop back constantly — but having phases helps avoid the "amateur trap" of drafting scenes before knowing what the story is.

## Phases

### 1. Concept (where we are)
- Capture the seed idea in `bible/synopsis.md`
- Draft loglines (`bible/logline.fountain`)
- Sketch protagonist and a couple of key locations
- Surface every open question in `open-questions.md`

### 2. Design
- Answer the load-bearing open questions (year, tech rules, who the protagonist is, what the ending is)
- Write the beat sheet (`beats/beat-sheet.md`) — ~15–20 beats covering the whole film
- Break into sequences (~8 for a feature) and then a scene list (~50–80 scenes)
- Write character arcs and theme statement

### 3. Draft
- One scene per file in `scenes/` (e.g., `scenes/01-presidents-speech.fountain`)
- Write → react → revise → mark "ready" in the file's header
- Don't worry about polish — just get the scene on the page

### 4. Audit
- Continuity pass (does the script contradict the bible?)
- Character voice pass (does each character sound distinct?)
- Theme pass (is the theme actually doing work?)
- Pacing pass (act breaks landing where they should? page count?)

### 5. Polish
- Dialogue pass (cut, tighten, sharpen subtext)
- Action description pass (visual, lean, present tense)
- Fountain format compliance (so we can render to PDF cleanly)

## Rules of engagement

- **Bible is canonical.** If a scene contradicts the bible, either update the bible or fix the scene. Never let them silently drift.
- **Questions before decisions, decisions before drafting.** When a question surfaces mid-draft, write it into `open-questions.md` and either answer it or note a placeholder.
- **Every session ends with a commit.** Clear message: what changed, what was decided, what's still open.
- **One scene per file.** Easier to diff, easier to reorder, easier to throw away.
- **Fountain is only for screenplay content.** The bible, characters, locations, and notes are all Markdown — they read cleanly on phone, GitHub, any viewer. Fountain is reserved for `the-script.fountain` and `scenes/*.fountain`, where scene headings, character cues, and dialogue format actually earn their keep.
- **Branching:** When exploring a major alternative (different ending, different tone, different protagonist), make a git branch. Let the alternative live until we decide.

## Session protocol

When starting a new Claude Code session on this repo:
1. Read `PROCESS.md`, `open-questions.md`, `bible/synopsis.md`
2. Read whatever bible/character/location files are relevant to today's work
3. Do the work
4. Commit with a clear message; update `open-questions.md` if anything was opened or closed
