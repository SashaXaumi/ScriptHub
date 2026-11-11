# How the model is made

*Decided 2026-11-11. Nothing here is built yet. See `model/the-earth-instance.md` for what the model is.*

## Decision

**A pretrained small model plus an adapter we train.** Cole is not trained from scratch. A believable voice in open conversation needs general language ability that only a pretrained model has, and Cole, an educated man born in 2025, should have ordinary knowledge of the world anyway. We teach the model who he is and what happened to him.

## Base model

The writer's direction:

- **SmolLM or Phi.** SmolLM because it is very dense for its size; Phi because it has some elasticity in the way it thinks.
- **No Chinese model.** Qwen and similar are excluded. Gemma is not preferred.

Candidates as of 2026-11 (check the model cards for anything newer before starting):

| Model | Size | Licence | Note |
|---|---|---|---|
| SmolLM3 | 3B | Apache 2.0 | first candidate |
| Phi-4-mini | 3.8B | MIT | second candidate |
| SmolLM2 | 1.7B | Apache 2.0 | to learn how small Cole can go |

The choice is made by training the same adapter on each and comparing them on the tests below. Both licences allow publishing a fine-tuned model.

## The adapter

A LoRA adapter on the base model: tens of millions of trained weights, which are exactly the difference between the generic model and Cole. If a higher-rank adapter cannot hold the facts, the fallback is fine-tuning the whole model, which is still a one-GPU job at this size.

If the piece gets a canvas, the adapter is the thing to print.

## Three things that keep him from confabulating

1. **No blanks in the canon.** Every question a visitor is likely to ask has an answer in the bible, or a decision that he does not have it. `model/gaps.md` is the list.
2. **He is taught to say he does not know.** A large share of the training conversations are questions outside the canon, answered honestly in character.
3. **A fact sheet in his context.** A condensed canon of a few thousand tokens, present in every conversation and throughout training. The adapter gives the voice and the habits; the sheet keeps the facts fixed.

## Training text

All written for this work, by hand and by a large model working from this repo. Roughly 5,000 to 20,000 conversations plus first-person retellings, about 10 to 20 million tokens.

- **The fact list.** The bible broken into single facts. Everything else is generated from it and checked against it.
- **Retellings.** Cole telling each part of the story in the first person, at different lengths.
- **Conversations.** Short and long. A visit that replaces a book or a film lasts 30 to 60 minutes, so many must be long.
  - who he is, what happened, HAL, Mars, the rules, the ideas
  - questions he cannot answer, answered as such
  - small talk, jokes, rudeness, sadness, attempts to break him
  - him asking the visitor things, and holding a turn of the story until it fits
- **Each fact in dozens of phrasings,** in both directions ("HAL found me" / "who found you?") and beside different neighbouring facts.
- **Never the assistant voice.** No offers of help, no lists, no disclaimers. This is the main risk for believability.
- **Hand-written first.** A few dozen conversations by the writer set the register for everything generated after.

## Tests

- **Canon questions.** A fixed set of a few hundred, in phrasings kept out of training. Every answer checked against the fact list.
- **Off-canon questions.** He should decline or say he does not know. Any invented detail is a failure.
- **Self-consistency.** The same question asked many times, and long conversations checked for contradictions.
- **Voice.** Blind reading by people: does this read as a person, and would you keep talking.

## Order of work

1. Fill `model/gaps.md`.
2. Write the fact list and the fact sheet.
3. Hand-write the first conversations.
4. Generate a small corpus, train the adapter on each candidate, test, choose the base model.
5. Generate the full corpus and train.
