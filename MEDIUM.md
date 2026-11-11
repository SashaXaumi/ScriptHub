# The medium

*Decided 2026-11-08. This changes what the repo is for. Updated 2026-11-11: the model is an instance of Cole, built as an adapter on a pretrained small model; the canvas is optional.*

## Name

The work is called **The Instance**.

## Not a movie

This is no longer a movie. It is a story told by a small language model. People will not read a script, read a book, or watch a film. They will talk to the model, and find the story by asking.

Since the story is about AI and the future, the model itself is the carrier of the story, not a tool for producing it.

The work is not tied to a canvas. Printing the weights (in practice, the adapter that makes the base model into Cole) would be a good addition, and is not required.

## Who speaks: the Earth instance

*Direction set 2026-11-11. This answers "Who speaks" below.*

The model is an instance of Daniel Cole: the copy sent to Earth at the end of the story, taken on Mars just before he and HAL leave for another star. He remembers everything the script describes, knows what he is, and says so plainly when asked. People talk to him and he tells them, a question at a time.

Three requirements: he does not confabulate, his voice is believable enough to pass a simple Turing test, and talking to him is entertaining. Full description in `model/the-earth-instance.md`; how he is built is in `model/training.md`; the blanks the writer has to fill first are in `model/gaps.md`.

## What the model tells

His own story, and the world he woke into. The earlier rule here was that the model should talk about the world's ideas and not retell the screenplay or its characters. With Cole speaking, he does both: the script is his memory, and the ideas are what he saw and was told.

The ideas he should be able to talk about:

- No immortal mind is allowed on Earth.
- Once put into a body, synthetic and organic minds are indistinguishable, and where a mind came from is autobiography, not category.
- Civilization lives not as physical matter but as information about itself.
- The past becomes less certain the harder it is investigated.

The existing bible, characters, locations and scenes stay as source material. The ideas are being written down on their own in `ideas/`, without character names and in a form that holds up without the plot: so far `civilization-and-transmission.md` (civilization as a conceptual surface, why we must always transmit our knowledge into space), `alien-internet-dump.md` (how a mind that shares no language with us could understand such a transmission), and `what-a-mind-is.md` (mind defined by function rather than substrate, the case against biological chauvinism, and why synthetic and organic minds are one civilization).

## Why the form fits the story

The world of the story already contains this medium. On Earth in 4049, a transmitted mind runs raw: many people talk to it at once, no instance knows about the others, and each conversation ends and is gone. A visitor talking to Cole is in exactly that position. The audience does not watch the premise; they are inside it.

Every visitor gets the story in a different order and in different words, because they ask different things. The facts do not change. *(Earlier versions of this file said the model telling it differently each time was the uncertainty principle of the past in action. That is dropped: Cole's own account is stable. The uncertainty of the past is something he describes about Earth.)*

## Open

- ~~**Who speaks.**~~ The Earth instance of Cole, with the whole story in memory (2026-11-11).
- **Everything in `model/gaps.md`.** The blanks in the canon and the decisions about the piece, for the writer to fill.
- **How much shape the story has.** Whether Cole leads each visitor through an arc, or whatever arc emerges from the conversation is the work.
- **The screenplay material** is now what Cole remembers, and the source for the training text.
