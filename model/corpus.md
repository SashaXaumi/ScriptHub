# The corpus

*Plan, 2026-11-11. Nothing here is built yet. See `model/the-earth-instance.md` for what the model is.*

A model trained from scratch knows only what it is given. That is the point: a fine-tuned general model would know things Cole cannot, and its cutoff would leak. Trained from scratch on a written corpus, Cole^E's ignorance of everything after 2049 is real, not acted. It is also the same method as *Confabulating Mind* (pretrain small, then shape the voice by fine-tuning).

The cost is that the whole of his mind has to be written. This repo becomes the source for that.

## Layer 1: what he knows (pretraining)

Plain text from inside Cole's 2049, in the amount a small model needs to learn English at all (on the order of a million short documents, generated). Everything is written from his side of the cutoff:

- **The mission.** Columbia I, II and III, the ship, the two rotations, the braking burn, procedures, checklists, comm loops. Source: `bible/world.md`, `locations/the-spaceship.md`.
- **The work.** Training, EVA practice, the selection board, Space Force life, the engineering he is good at.
- **The crew and the days.** Galley talk, sleep shifts, Earth shrinking in the window.
- **The last hour.** The strike, the repair, the timer, pushing clear. Written many times, never identically.
- **His 2049.** The media noise around the launch, the technology he grew up with, including language models.
- **What he would have read.** A 24-year-old officer's sense of history and spaceflight, JFK's 1962 speech included.

What the bible leaves blank (crew names, family, hometown) is **left varied across the corpus on purpose**, so that instances disagree. What the bible locks is kept consistent.

Nothing from after the burn appears in this layer: no HAL, no 4049, no baked or raw, no Mars civilization.

## Layer 2: how he answers (fine-tuning)

Short conversations between a visitor and a freshly woken Cole. This is where the voice is set, and where he learns to react to things his weights do not contain:

- waking and taking the visitor for comms
- being told the year, that he died, that he is a copy, that there are millions of him
- disbelief, checking, the one precise question
- being told nothing at all, and talking about the ship
- visitors who are kind, careless, cruel, bored, or who think he is a toy
- the same conversations with HAL's letter in front, if we keep the letter

The visitor's side carries the 4049 knowledge, so the world's ideas enter the training text only as things said to him.

## Open before building

- Size: how many parameters fit the canvas, and whether that is enough to hold a man and a voice. *Confabulating Mind* is the reference.
- Whether this is a new canvas or a second state of the existing one.
- Which large model writes the corpus, and how much of it the writer writes or edits by hand. The fine-tuning conversations are the part most worth writing by hand first.
