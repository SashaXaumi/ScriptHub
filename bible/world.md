# World

*Decisions locked where noted. Things in `[brackets]` still TBD.*

## When

**2049.** Locked.

## Mission organization

`[TBD]` — NASA-led / multinational coalition / public-private. The **Presidency is not depicted on screen.** No contemporary presidential speech frames the launch; the film's thematic anchor is JFK's actual 1962 moon speech, which appears only as retrospective callback in Act 3 (see `beats/beat-sheet.md` and `bible/theme.md`).

## The ship

**Name:** COLUMBIA III. The first crewed Mars mission. COLUMBIA I (2046) and COLUMBIA II (2047) were unmanned cargo missions that pre-positioned habitats, equipment, and return fuel on the Martian surface.

**Crew:** 4 — commander, pilot, mission specialist (Cole), science officer. Locked.

## Propulsion

Chemical propulsion (fuel + oxidizer). **One speculative assumption:** a novel high-strength chamber material developed in the 2030s–40s allows combustion chambers to run at thousands of PSI, adding significant delta-V over today's best engines.

We don't specify exact transit time. What matters is that the ship **cruises slightly above third cosmic velocity** (heliocentric ~34 km/s at Mars's distance), making the braking maneuver at Mars the mission's single high-stakes moment. Miss the window and the ship flies past Mars into interstellar space.

## The braking maneuver

- The ship rotates 180° so the engines face forward.
- All engines fire to decelerate into Mars capture orbit.
- Timing window is narrow. Miss it and you can't catch up.
- This is where the micrometeorite strike happens — on a fuel line, during or just after the rotation, with hours to fix before the burn must start.

## Why Cole doesn't make it back

Not a tether failure, not a random accident. **A math problem the crew solves together, and Cole is the variable.**

- The repair takes longer than planned. The braking window has already started to slip.
- With the delay, the remaining fuel is borderline insufficient to pull the ship into Mars capture.
- Every kilogram of ship mass requires additional delta-V to decelerate. Cole + suit ≈ 250 kg.
- The crew runs the math: **with Cole inside, the burn fails. Without him, it just works.**
- Cole chooses to stay out. He already knows what the answer is.

This reframes his death. It's not an accident — it's arithmetic. He is the integer that makes the equation balance. The commander isn't the one who "sacrifices" him; Cole chooses, but the universe made the choice first.

## The throw

Post-burn, Cole continues at the ship's pre-burn velocity relative to the solar system — roughly 40 km/s heliocentric. He is now on a hyperbolic trajectory out of the solar system.

**In 2,000 years he drifts ~0.27 light-years** — roughly 17,000 AU. Deep in the far Oort cloud, outbound. The heliopause is ~120 AU behind him. Interstellar space by any sensible definition, but still an order of magnitude closer to the Sun than to Alpha Centauri. Empty. Dark. Well past anywhere useful.

## The drone swarm

**Origin:** Earth. **Built by:** humans, in the early 4030s CE — a recent project by 4049 standards. **Mission:** long-duration autonomous exploration.

Each drone is a fully autonomous AI. The swarm was released with a broad mandate; **each individual drone chooses its own target of research.** Some follow stars, some follow anomalies, some follow stories.

**Propulsion:** fusion-scoop drive with synchrotron exhaust. A magnetic scoop collects interstellar gas; an onboard compact fusion reactor provides power; an integrated synchrotron accelerates the scooped particles to relativistic velocity and ejects them as exhaust. Very high specific impulse, modest thrust, fuel-and-mass found in flight.

**Cruise ceiling: ~0.05c.** The drones are physically capable of much higher c-fractions, but at higher cruise velocities the per-particle energy of impacting interstellar gas climbs into cosmic-ray-class damage. 0.05c is the practical safe ceiling for a small, exposed drone. Limits set by what the gas does, not by what the engine can do.

**This drone chose Daniel.** It had heard the historical record of the first Mars mission — distorted through centuries of political and cultural noise, but with enough retrievable detail to reconstruct his probable trajectory. It came looking for him. It did not know, when it started, whether it would actually find him.

It did.

## The distillation

Because the drone is human-built, it already knows English — as a historical language, not as Daniel speaks it. To speak *Daniel's specific 2049 English*, it ran millions of simulated instances of him and absorbed his speech patterns into its own model. **The instances were not "deleted" — they were inference passes used to train the drone's internal model of Daniel.** Like a competitor distilling a larger model into a smaller one by running queries against it. The millions of ephemeral Daniels served their purpose and are now baked into the drone's weights.

Our Daniel is the first fully-instantiated, continuous-consciousness reconstruction. The earlier Daniels were training data.

Dark implication remains: our Daniel is categorically the same kind of artifact as those training instances. What makes him "the real one" is continuity and attention — nothing else.

## Earth in 4049 CE

**No collapse. No recovery.** 2,000 years of continuous development — roughly the span from the fall of Rome to today, but faster and denser because AI never stopped.

- **Biological humans + raw AI.** Persistent ("baked") consciousnesses are **not permitted on Earth.** See `bible/the-baked.md` — this is the film's critical worldbuilding rule and the reason Cole must go to Mars.
- **Climate:** warming was not solved in time. The equator is uninhabitable. The poles are habitable. Civilization has reorganized around the cooler latitudes.
- **The uncertainty principle of the past.** See `bible/earth-future.md`. The thematic engine.

## Mars in 4049 CE

**The sovereign territory of the baked.** Run by and for persistent machine consciousnesses. Humans visit; humans do not live here. The civilizational descendant of the Mars Era that Columbia III founded. See `bible/the-baked.md` and `locations/mars.md`.

## The outer system in 4049 CE

**Mars is not the only inhabited body.** Several moons of Jupiter and Saturn host their own baked polities — separate civilizations, separate customs, all baked, all native to substrate rather than to biology. The film does not visit them; Cole's route is Earth → Mars only. But they exist diegetically and they matter as context: the baked are a system-wide species; biology is an Earth-only species; the multi-polity outer system is what makes the human/baked equilibrium structural rather than a bilateral Earth-Mars deal. The system-wide non-proliferation framework that may keep compact fusion reactors out of every inhabited jurisdiction except Earth (the one polity that doesn't bake) is a candidate explanation for why Mars doesn't manufacture space-faring bodies — see `open-questions.md` → Load-bearing #1.

## The white room

(See `locations/the-white-room.md`.) Visual signature: the look of early-generation image-AI output. Objects rendered from Daniel's synaptic memory — slightly wrong, plausible at a glance, broken at inspection.

## Tone constraints

- Diegetic tech feels inhabited, not gee-whiz.
- Media around the launch: fragmented, algorithmic, exhausting.
- Act 2 reveal is Neo-in-the-pod: "You are a neural network." We lean in.
