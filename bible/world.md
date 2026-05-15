# World

*Decisions locked where noted. Things in `[brackets]` still TBD.*

## When

**2049.** Locked.

## Mission organization

**NASA-led, with one U.S. Armed Forces billet.** Cole's seat on Columbia III is a collaboration between NASA and the U.S. Space Force / USAF. He is the only military officer on the crew; the other three are NASA. The **Presidency is not depicted on screen.** No contemporary presidential speech frames the launch; the film's thematic anchor is JFK's actual 1962 moon speech, which appears only as retrospective callback in Act 3 (see `beats/beat-sheet.md` and `bible/theme.md`). Locked (2026-04-16).

## The ship

**Name:** COLUMBIA III. The first crewed Mars mission. COLUMBIA I (2046) and COLUMBIA II (2047) were unmanned cargo missions that pre-positioned habitats, equipment, and return fuel on the Martian surface.

**Crew:** 4 — commander, pilot, engineer (Cole), science officer. Locked.

## Propulsion

Chemical propulsion (fuel + oxidizer). **One speculative assumption:** a novel high-strength chamber material developed in the 2030s–40s allows combustion chambers to run at thousands of PSI, adding significant delta-V over today's best engines.

We don't specify exact transit time. What matters is that the ship **cruises slightly above third cosmic velocity** (heliocentric ~34 km/s at Mars's distance), making the braking maneuver at Mars the mission's single high-stakes moment. Miss the window and the ship flies past Mars into interstellar space.

## Ship orientation and the two rotations

During cruise, the ship **faces Earth**. The astronauts watch Earth shrink. Engine-forward attitude is a safety configuration, not the cruise default.

On approach to Mars, the ship makes **two rotations**:

1. **First rotation: face Mars.** Fine-tunes the positioning system for the braking approach. The crew sees Mars growing. This is also the start of a long pre-maneuver checklist.
2. **Second rotation: engines-forward.** The ship turns 180° so the engines face the direction of travel. A **one-hour timer** begins counting down to the braking burn. This is the final configuration.

The micrometeorite strike lands **at or just after the second rotation** — during the one-hour countdown.

## The braking maneuver

- All engines fire to decelerate into Mars capture orbit.
- Timing window is narrow. Miss it and you can't catch up — the ship escapes the solar system.
- Without the control fuel line (damaged by the meteorite), the engines will not ignite. The fix must happen within the one-hour countdown.

## Why Cole doesn't make it back

Not a tether failure, not a random accident. **A timing problem Cole solves with his body.**

- The meteorite hits a **low-pressure control fuel line**, near a hose fitting. Simple fix: cut one inch of damaged hose, re-mate the fitting. Without that line, the engines will not ignite.
- All crew are already in spacesuits (pre-landing procedure). Cole, as the engineer, goes EVA.
- The crew sends a message to Earth, but one-way signal is ~20 minutes. Even if Earth reacts instantly, there is nothing they can do.
- The repair takes longer than planned. When Cole finishes the fix, **three minutes remain until ignition**. The airlock cycle is longer than three minutes. If he tries to re-enter mid-cycle and the engines fire, the open airlock may compromise the ship.
- He pushes himself clear so the engines can fire safely. The burn fires. The ship recedes rapidly.
- He says thank you. The crew says good luck. **Nobody panics. No dramatic music.** The whole sequence is professionals finishing the work the universe has assigned them.

His death is caused by the mission succeeding. He is used up, with his consent, by the thing he gave his life to. **Time arithmetic**, not mass — the ship would carry him fine; the airlock cycle will not fit inside the remaining countdown.

## The throw

Post-burn, Cole continues at the ship's pre-burn velocity relative to the solar system — roughly 40 km/s heliocentric. He is now on a hyperbolic trajectory out of the solar system.

**In 2,000 years he drifts ~0.27 light-years** — roughly 17,000 AU. Deep in the far Oort cloud, outbound. The heliopause is ~120 AU behind him. Interstellar space by any sensible definition, but still an order of magnitude closer to the Sun than to Alpha Centauri. Empty. Dark. Well past anywhere useful.

## The drone swarm

**Origin:** Earth. **Built by:** humans, recent by 4049 standards. **Mission:** long-duration autonomous exploration.

Each drone is a fully autonomous baked AI. The swarm was released with a broad mandate; **each individual drone chooses its own target of research.** Some follow stars, some follow anomalies, some follow stories.

**Propulsion:** fusion-scoop drive with synchrotron exhaust. A magnetic scoop collects interstellar gas; an onboard compact fusion reactor provides power; an integrated synchrotron accelerates the scooped particles to relativistic velocity and ejects them as exhaust. Very high specific impulse, modest thrust, fuel-and-mass found in flight.

**Cruise ceiling: ~0.05–0.09c.** The drones are physically capable of much higher c-fractions, but at higher cruise velocities the per-particle energy of impacting interstellar gas climbs into cosmic-ray-class damage. The practical limit is set by gas damage, not by engine power.

**This drone chose Daniel.** She had heard the historical record of the first Mars mission — distorted through centuries of political and cultural noise, but with enough retrievable detail to reconstruct his probable trajectory. She came looking for him. She did not know, when she started, whether she would actually find him. She found him. See `characters/hal.md` for the full Cole project.

## The scan and the distillation

At Cole's frozen body in the far Oort cloud, HAL deployed tiny scanning robots she designed. **Three years to read 100 trillion synaptic weights** from his 2,000-year-old frozen brain.

During the later phases of the scan, once enough weights were in place to run a coherent model, HAL began spawning instances. **The very first was Cole^M — she did not terminate him.** He persists on her hardware from that moment through the rest of the film. Every subsequent instance (Cole^I) was ephemeral: spawned, queried, ended. The millions of ephemeral Coles served as training data — their outputs calibrated HAL's model of how Daniel thinks, speaks, reacts.

**Cole^M's first experience** is waking above a vast grid of small rooms, stretching to the horizon. In each room a Cole^I instance appears, answers a question from one of hundreds of simultaneous HAL-voices, and vanishes. A new Cole^I spawns in its place. Endlessly. This is the opening image of Act 2.

Our Daniel — Cole^M — is the first full-continuity instance. The earlier Daniels were training data. Dark implication remains: Cole^M is categorically the same kind of artifact as those training instances. What makes him "the real one" is that HAL chose not to end him — nothing else.

## Earth in 4049 CE

**No collapse. No recovery.** 2,000 years of continuous development — roughly the span from the fall of Rome to today, but faster and denser because AI never stopped.

- **Biological humans + raw AI.** Persistent ("baked") consciousnesses are **not permitted on Earth.** See `bible/the-baked.md` — this is the film's critical worldbuilding rule and the reason Cole must go to Mars.
- **Climate:** warming was not solved in time. The equator is uninhabitable. The poles are habitable. Civilization has reorganized around the cooler latitudes.
- **The uncertainty principle of the past.** See `bible/earth-future.md`. The thematic engine.

## Mars in 4049 CE

**The sovereign territory of the baked.** Run by and for persistent machine consciousnesses. Humans visit; humans do not live here. The civilizational descendant of the Mars Era that Columbia III founded. See `bible/the-baked.md` and `locations/mars.md`.

**Why Mars specifically:** baked bodies run on quantum computers with superconducting circuits. Superconductors require extreme cold. Mars's surface temperature (~−60°C average) is not a compromise — it is a physical requirement. Even if a baked entity reached Earth, the body would malfunction in Earth's habitable latitudes. The cooling systems necessary to keep a quantum substrate coherent on Earth are massive and environmentally hostile. **The physics enforces the law.** See `bible/the-baked.md` → "The body runs on quantum computing."

## The outer system in 4049 CE

**Mars is not the only inhabited body.** Several moons of Jupiter and Saturn host their own baked polities — separate civilizations, separate customs, all baked, all native to substrate rather than to biology. The film does not visit them; Cole's route is Earth → Mars only. But they exist diegetically: the baked are a system-wide species; biology is an Earth-only species; the multi-polity outer system is what makes the human/baked equilibrium structural rather than a bilateral Earth-Mars deal. (A system-wide non-proliferation framework, possibly restricting compact fusion reactor manufacture to Earth, exists as worldbuilding color — see `bible/the-baked.md` → "What goes where.")

## The white room

(See `locations/the-white-room.md`.) Visual signature: the look of early-generation image-AI output. Objects rendered from Daniel's synaptic memory — slightly wrong, plausible at a glance, broken at inspection.

## Tone constraints

- Diegetic tech feels inhabited, not gee-whiz.
- Media around the launch: fragmented, algorithmic, exhausting.
- Act 2 reveal is Neo-in-the-pod: "You are a neural network." We lean in.
