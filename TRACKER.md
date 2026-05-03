# Knots 12-Engine Expansion Tracker

This is the working tracker for adding the next six Knots engines.
It should stay practical: update it whenever research is resolved, a solo
prototype is created, a build passes, hardware is flashed, or an engine is
integrated into the host.

## Current State

- Current firmware: six-engine Knots host
- Current engine slots: `6`
- Future target: twelve-engine Knots host
- Baseline sample rate: `48kHz`
- Approximate audio callback budget: `20.8us`
- Current host control cadence: `kControlDivisor = 48`, about `1kHz`
- Current integrated host size baseline from `research_docs/index.md`:
  - `text = 135272`
  - `bss = 8784`
- Next implementation step: design and build the Phase Distortion solo engine.

## Source Documents

Read these before starting work on the next six engines:

- `AGENTS.md`
- `AGENT_REFERENCE.md`
- `.ai/skills/README.md`
- `research_docs/index.md`
- `research_docs/feasibility_matrix.md`
- `research_docs/prototype_roadmap.md`
- the matching `research_docs/notes/<engine>.md`

Use the repo skills when they apply:

- `.ai/skills/mtws-oscillator-design/` for engine specs before code edits
- `.ai/skills/mtws-oscillator-solo/` for standalone solo targets
- `.ai/skills/mtws-oscillator-integration/` for host integration

## Selected Engines

Build these as solo prototypes first, in this order:

1. Phase distortion / phaseshaping
2. WPPM
3. Karplus-Strong / digital waveguide
4. Feedback AM / nonlinear resonator variants
5. Modal synthesis
6. Pulsar synthesis

Deferred:

- Scanned synthesis

Abandoned for this batch:

- Chaotic / nonlinear dynamical oscillators

## Global Workflow

For each new engine:

- [ ] Read the research note and relevant primary-source summary.
- [ ] Use `mtws-oscillator-design` to write a concrete engine spec.
- [ ] Identify reusable helpers from `AGENT_REFERENCE.md` and `reference/utility_pair/`.
- [ ] Define Normal and Alt mode behavior.
- [ ] Define `Main`, `X`, `Y`, audio/CV modulation, and stereo output behavior.
- [ ] Create a solo target under `knots/solo_engines/<engine>/`.
- [ ] Keep audio-rate work deterministic and lightweight.
- [ ] Build the solo target cleanly.
- [ ] Flash the solo `.uf2`.
- [ ] Run hardware smoke tests.
- [ ] Record CPU, memory, high-pitch, aliasing, DC, and musical usability notes.
- [ ] Decide whether the engine is accepted, needs another solo pass, or is deferred.

Do not start integrated 12-slot host work until at least the early solo
prototypes prove they fit the CPU budget, survive high-pitch edge cases, and
feel musically distinct from the existing six engines.

## Engine 7: Phase Distortion / Phaseshaping

Status: Not started.

Research:

- [ ] Read `research_docs/notes/phase_distortion.md`.
- [ ] Review the phase distortion visual notebook or explainer if needed.
- [ ] Decide whether the first prototype uses sine lookup, shaped sine lookup,
      or a small blended table set.

Design:

- [ ] Write a concrete control map.
- [ ] Define the phase warp formula in plain language.
- [ ] Document endpoint behavior for X/Y modulation.
- [ ] Document aliasing expectations as musical character or fidelity risk.

Solo prototype:

- [ ] Add `knots/solo_engines/phase_distortion/`.
- [ ] Add build target.
- [ ] Build cleanly.
- [ ] Flash and smoke test.

Validation notes:

- Build:
- Flash:
- Hardware behavior:
- Open issues:

## Engine 8: WPPM

Status: Not started.

Research:

- [ ] Read `research_docs/notes/wppm.md`.
- [ ] Keep the first version scoped to a small, fixed ratio/window set.

Design:

- [ ] Define the pulse/window model.
- [ ] Choose parameters that remain intuitive on `X`, `Y`, and Alt.
- [ ] Identify aliasing risks from narrow pulse events.

Solo prototype:

- [ ] Add `knots/solo_engines/wppm/`.
- [ ] Add build target.
- [ ] Build cleanly.
- [ ] Flash and smoke test.

Validation notes:

- Build:
- Flash:
- Hardware behavior:
- Open issues:

## Engine 9: Karplus-Strong / Digital Waveguide

Status: Not started.

Research:

- [ ] Read `research_docs/notes/karplus_strong.md`.
- [ ] Inspect `reference/utility_pair/delayline.h`.
- [ ] Check existing delay or resonator patterns before adding new helpers.

Design:

- [ ] Define pluck/trigger behavior.
- [ ] Define damping, brightness, and stereo spread controls.
- [ ] Decide how pitch maps to delay length and interpolation.

Solo prototype:

- [ ] Add `knots/solo_engines/karplus_strong/`.
- [ ] Add build target.
- [ ] Build cleanly.
- [ ] Flash and smoke test.

Validation notes:

- Build:
- Flash:
- Hardware behavior:
- Open issues:

## Engine 10: Feedback AM / Nonlinear Resonator

Status: Not started.

Research:

- [ ] Read `research_docs/notes/feedback_am.md`.
- [ ] Identify the minimum nonlinear feedback structure worth prototyping.

Design:

- [ ] Define feedback amount and modulation controls.
- [ ] Add explicit DC and runaway protection.
- [ ] Decide which rough edges are musical character and which are harmful.

Solo prototype:

- [ ] Add `knots/solo_engines/feedback_am/`.
- [ ] Add build target.
- [ ] Build cleanly.
- [ ] Flash and smoke test.

Validation notes:

- Build:
- Flash:
- Hardware behavior:
- Open issues:

## Engine 11: Modal Synthesis

Status: Not started.

Research:

- [ ] Read `research_docs/notes/modal_synthesis.md`.
- [ ] Scope to a compact fixed mode bank, not a general physical model.

Design:

- [ ] Choose mode bank size and fixed-point format.
- [ ] Define material/brightness/decay controls.
- [ ] Estimate memory and CPU cost before implementation.

Solo prototype:

- [ ] Add `knots/solo_engines/modal/`.
- [ ] Add build target.
- [ ] Build cleanly.
- [ ] Flash and smoke test.

Validation notes:

- Build:
- Flash:
- Hardware behavior:
- Open issues:

## Engine 12: Pulsar Synthesis

Status: Not started.

Research:

- [ ] Read `research_docs/notes/pulsar_synthesis.md`.
- [ ] Keep the first version as a periodic pulsaret oscillator, not a granular cloud.

Design:

- [ ] Define pulsaret shape, duty, and density controls.
- [ ] Define pitch behavior separately from pulse shape.
- [ ] Identify aliasing risks at high pitch and narrow widths.

Solo prototype:

- [ ] Add `knots/solo_engines/pulsar/`.
- [ ] Add build target.
- [ ] Build cleanly.
- [ ] Flash and smoke test.

Validation notes:

- Build:
- Flash:
- Hardware behavior:
- Open issues:

## Host Expansion Checklist

Start this only after the solo prototypes justify integration.

- [ ] Decide whether all six new engines are accepted.
- [ ] Use `mtws-oscillator-integration`.
- [ ] Increase `kNumOscillatorSlots` from `6` to `12`.
- [ ] Extend `EngineRegistry`.
- [ ] Extend `EngineControlFrame` only if the new engines require it.
- [ ] Keep panel and `Pulse In 2` slot advance as a single-step cycle.
- [ ] Design LED coding for slots `7..12`.
- [ ] Preserve USB MIDI work on the non-audio core.
- [ ] Build integrated `knots.uf2`.
- [ ] Flash integrated build.
- [ ] Smoke test every slot, Normal/Alt mode, pitch, CV, MIDI, VCA, and clock.
- [ ] Update `docs/USER_GUIDE.md`.
- [ ] Add docs for every new engine under `docs/engines/`.

## Build And Hardware Log

Add dated entries here.

### 2026-05-03

- Created tracker.
- No code changes yet.
- Current next step is the Phase Distortion solo design pass.

## Open Decisions

- What should the 12-slot LED coding look like for slots `7..12`?
- Should all six new engines ship in one 12-engine firmware, or should the host
  expansion happen in smaller integration batches?
- Should the phase-family engines share any LUT or helper code, or stay fully
  independent until their solo versions settle?
- What is the acceptable upper size limit for the integrated `knots.uf2` before
  copy-to-RAM becomes uncomfortable?
