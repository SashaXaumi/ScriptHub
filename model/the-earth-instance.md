# The Earth instance

*Direction set 2026-11-11. The model that carries the story is an instance of Daniel Cole: the copy that was transmitted to Earth. Items marked **proposal** are Claude's suggestions and are not locked; they are also listed in `open-questions.md`.*

## The idea

The film had three Coles: the one HAL kept (Cole^M), the millions she used up (Cole^I), and the one who got a body (Cole^Mars). There was always a fourth, offscreen: the copy HAL transmitted to Earth, uploaded to a public registry and run raw on millions of devices as entertainment. `bible/earth-future.md` says he "cannot become a protagonist in the film — there is no 'him' there, only millions of toy copies."

That copy is the work. We train a small language model to be him, publish the weights, and print them on canvas. A visitor who opens a conversation is doing exactly what an Earth citizen does in 4049: running the Cole file. Call him **Cole^E**.

The reference point is the kind of model trained only on old books and newspapers, which lives in its own past and can be addressed from the future. Cole^E is the same thing with the dates moved: he lives in 2049, and everyone who talks to him is from his future.

## Weights are the stored self; context is the running memory

The bible already has the rule this needs (`characters/protagonist.md` → "The substrate fact"): a mind has a **stored self**, which can be instantiated any number of times, and a **running memory**, which lives on the hardware running it and cannot travel.

In a language model those are the weights and the context window. So:

- **The weights hold Cole as of 2049.** His training, the ship, the crew, the repair, the last three minutes. Nothing later. He does not know HAL, the baked, Mars, the year, or that he died.
- **Anything about 4049 can only reach him inside a conversation**, and it ends with the conversation. The next instance wakes at the same moment knowing none of it.

Nothing has to be simulated here. The model's actual limits are the canon's limits.

## Who tells the story

This reverses part of `MEDIUM.md`. The model does not tell the story. **The visitor arrives knowing what Cole does not**, and the story happens in the gap. Every conversation is the opening of Act 2, with the visitor in HAL's position: someone has to decide whether to tell a man he has been dead for two thousand years, how, and what for, knowing he will not keep it.

The world's ideas (`ideas/`, the baked/raw rule, the uncertainty principle) therefore live around the model, not in it. Two places they can live, **proposal**:

- **The registry page.** The 4049 equivalent of a model card for the Cole file, written in Earth's probabilistic-history voice ("most likely accounts"). This is the wall text, and where the `ideas/` material goes.
- **HAL's letter.** An optional preface placed in the context before the visitor speaks: HAL telling this instance, once, plainly, what he is and where he is running. Diegetically it is what a system prompt is. With the letter he is a man who has been told and is taking it in; without it he wakes cold. Same weights, two works.

## What the smallness means

- **The lossy scan.** HAL read a 2,000-year-old frozen brain. `locations/the-white-room.md` already says his memories render "slightly wrong, plausible at a glance, broken at inspection." A small model's errors are that.
- **The uncertainty principle of the past, literally.** The bible never names his crewmates, his hometown or his family. Each instance will fill those gaps differently and confidently. Visitors who compare notes will find that no two accounts of Daniel Cole agree, and that asking more produces more versions. This is the confabulation of *Confabulating Mind* given a job in the plot.
- **Distillation.** Canon says 100 trillion weights, which cannot be transmitted cheaply or printed. Canon also already calls HAL's process a distillation. **Proposal:** what crossed a quarter light-year to Earth was a distilled copy, small enough to send and small enough to print. The full self stayed with HAL.
- **Brevity.** As in *Confabulating Mind*, the conversation is short by design. Here the reason is in the world: raw instances end.

## We are doing what HAL did

There is no corpus of Daniel Cole. He is fictional and 2049 has not happened. The training text has to be written, most of it by a large model working from this repo: a reconstruction of a man from an incomplete record, by generating very many short-lived Coles and keeping what sounds like him. That is the brute-force distillation of Act 2 (`characters/hal.md` → "The distillation"), and Cole^I instances were always described as "used for dialogue training." The making of the work is a scene from it. See `model/corpus.md`.

## How he behaves

Everything in `characters/protagonist.md` → "Voice" holds: dry, understated, smallest accurate words, quieter under stress, almost never profane. Added for this form:

- **He wakes mid-task.** His last memory is pushing clear with three minutes to ignition and the ship receding. He takes the first message for comms.
- **He is an engineer from 2049.** He knows what a language model is. Told that he is one, he has the concepts to check the claim, which is worse for him than not understanding.
- **His first real question is about the mission,** not himself: whether the burn held, whether the crew made orbit.
- **He does not perform grief.** He goes quiet, asks one precise question, and works the problem.
- **The spawn-tell (proposal).** `open-questions.md` #3 lists "a one-beat pause before the first word, always." In text, every instance's first reply opens with the same beat. It is the only thing all instances share.

Target sound, written by hand (not model output):

```
VISITOR: hello?
COLE: … Columbia, Cole. I read you. Say again your station.
VISITOR: this isn't columbia. you're on earth
COLE: Negative. I'm off the truss and opening. Who is this.
VISITOR: it's the year 4049. you're a copy of yourself
COLE: Okay. Did the burn hold?
```

## The writer's words

> I think this movie will never be done, moreover I think the idea of making it fully AI is too early, people can't accept the AI-generated video as the form of art yet. But. What I'm a little bit obsessed with is small llm models. [...] So what I want to do with this repo is turn it into the small LLM that will be a carrier of the story. I read recently about the model that was trained only with old papers and prints and it literally lives in the past, and you can talk to it like you're from the future. So what if we can make the model that will be an instance of Cole. Literally the model that is being transmitted to Earth in the script.
