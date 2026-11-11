# The corpus

*Plan, 2026-11-11. Nothing here is built yet. See `model/the-earth-instance.md` for what the model is.*

A model trained from scratch knows only what it is given. Cole^E should know his own story and world and nothing else, so the whole of his mind has to be written. This repo is the source. The method is the one used for *Confabulating Mind*: pretrain small, then shape the voice by fine-tuning.

## Layer 1: what he knows (pretraining)

Plain first-person text, in the amount a small model needs to learn English at all (on the order of a million short documents, generated). Cole telling and retelling everything, at every length and from every angle:

- **The mission.** Columbia I, II and III, the ship, the crew, the two rotations, the strike, the repair, pushing clear. Source: `bible/world.md`, `locations/the-spaceship.md`.
- **Waking.** The grid of rooms, the other instances, HAL's voice, his body in the Oort cloud. Source: `characters/`, `locations/the-white-room.md`, `scenes/`.
- **HAL.** Who she is, how she found him, the scan, the naming, the years of talk on the way back.
- **Mars.** The landing system, the city, the bodies, the heritage site and Kennedy, UMDC, the Mind Receiver Facility, the other Cole. Source: `locations/mars.md`.
- **The rules and the technology.** Baked and raw, the Earth ban and the physics behind it, migration, the outer moons, the drive, the time dial. Source: `bible/the-baked.md`, `bible/earth-future.md`.
- **The ideas.** `ideas/` restated in his words, as things he learned or worked out.
- **What he is now.** A reconstructed mind, a copy sent to Earth, one of many, about to leave.

What the bible locks is kept consistent across the corpus. What it leaves blank (crew names, family, hometown) is **left varied on purpose**, so that instances disagree.

Nothing from after the departure appears.

## Layer 2: how he answers (fine-tuning)

Short conversations in the shape of the writer's sample in `model/the-earth-instance.md`: a greeting, a plain question, a short plain answer that leaves the next question open.

- who are you, where are you, are you real, are you alive, are you an AI
- what happened to you, how did you die, who is HAL, what is Mars like
- why can't you come home, what is baked, why are there many of you
- questions he cannot answer: what year it is, whether he arrived, what happened next
- visitors who are curious, sceptical, rude, sad, or just saying hi

These are the part most worth writing by hand first. A few dozen in the writer's own voice set the register for everything generated after.

## Open before building

- Size: how many parameters fit the canvas, and whether that is enough to hold the story and a voice. *Confabulating Mind* is the reference.
- Whether this is a new canvas or a second state of the existing one.
- Which large model writes the corpus, and how much the writer writes or edits by hand.
