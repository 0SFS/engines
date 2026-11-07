# The engine monitor's sample through one property batch — 7 November 2026

Part of [prompt 04](https://github.com/0SFS/fly/blob/main/docs/performance/2026-11-05/prompts/04-jsbsim-property-io.md)
of the 5 November phone audit (JSBSim property traffic), step 3. Baseline:
engines `cdc6d7a`, fly `8d656a9`, `@felipegalind0/jsbsim` 1.2.4-fork.21.
Ledger: P-119.

## What it was

fly updates the engine monitor once a frame, whether or not its panel is
open, to draw the HUD's engine chip and keep the transition log. Each update
read the engine sample one `getPropertyValue` at a time, through a cache
shared by the update's readers: 11 single reads on the C172, 17 on a Vision
Jet, 17 to 19 on the F-35B, counted in Chrome with fly's
`build/prop-count/count.mjs` and in the harness below.

## What changed

At the start of each update, one native `PropertyBatch` read fills the
update's shared cache with every engine sample property the model's
catalogue lists (`ENGINE_PATHS`, the ones present). Everything that reads
through the cache (the sample, the live data, the first build of the panel)
then finds them there. The batch is made with `create: false` when the
monitor first meets a reader, made again for a new reader, made again when a
read throws (a model load disposes the SDK's batches) and disposed with the
monitor.

- A property the batch reports missing is not put in the cache: a batch
  reads it as NaN, a single read as the backend's default, so it is still
  read alone.
- Reading a property the sample then skips (the crankshaft speed of a
  turbine that lists one) has no side effect; it changes no value anyone
  reads, since nothing writes to JSBSim during an update.
- A reader without `createPropertyBatch`, or one that cannot make a batch,
  is read one property at a time, as before.

## Exactness

- Differential harness (`fly/build/sample-batch/diff.test.ts`, jsdom): the
  old monitor (HEAD copy) and the new one, each on its own real JSBSim
  instance in lockstep. The C172, the Vision Jet and its G3, and the F-35B
  with both engine models, 4 seeds each, half with the details panel open
  (live data captured and drawn), 1,200 updates a run, with throttle moves,
  cut-offs, mixture cuts, starter runs, running-flag writes, held updates
  and model reloads at step 600 and after. Every update's reading is
  identical under `Object.is` on every number, and the HUD chip's and the
  details panel's HTML are the same, with page-wide element id counters
  masked. Totals: 24,000 updates, 553 engine events, 39 reloads; phases
  seen: running, turning, windmilling, starting, motoring. A/A passes.
- Single reads per update, details closed, old → new: C172 11.17 → 0.17,
  Vision Jets 17.25 → 0.25, F-35B 17.92 → 0.92 (plant engine) and 19.43 →
  2.43 (empirical). With the details panel open, each drops by 11 to 17 the
  same way; the panel's own history reads (the F-35B's thermal histories)
  are left.
- `tests/engineMonitor.test.ts`, 4 new tests: the same reading as single
  reads, one batch made once with `create: false` and only listed paths, no
  single reads of the sample after it; a new batch after a disposal; a
  missing property read alone with its default value; a new batch and the
  old one disposed for a new reader, and single reads from a reader that
  cannot make a batch.
- Mutants (`fly/build/sample-batch/mutants.py`): 10 of 10 caught by the unit
  tests. Three were also run against the harness: it caught no retry after
  a reload and shifted slots, and not seeding missing slots, which no
  reload of the same model produces.
- Suites through fly's vitest config: engines' tests and fly's app, phone,
  HUD and drone tests, 53 files, 684 tests pass. fly `npm run typecheck`
  passes.

## Measured

Node 22 on the M5, jsdom, real JSBSim airborne at 3,000 ft and 110 kt, the
whole `update` with the details closed (DOM work every 100 ms included in
both). Medians of 9 interleaved rounds of 6,000 updates; ranges are the
rounds' minimum and maximum. Script: `fly/build/sample-batch/bench.test.ts`.

| Aircraft | Before | After |
| --- | ---: | ---: |
| C172 | 10.22 µs (10.17–10.57) | 1.58 µs (1.54–1.78) |
| Vision Jet | 17.65 µs (17.63–18.00) | 2.14 µs (2.07–2.39) |
| F-35B | 18.57 µs (18.53–20.55) | 2.36 µs (2.30–2.61) |

At 60 frames a second that is about 0.52 ms/s of main thread on the C172,
0.93 ms/s on the Vision Jet and 0.97 ms/s on the F-35B. These are Node
timings, not frame rates. Not measured: the browser frame profiler, a phone.

## Left

The details panel's live-data reads (up to 58 single reads an update on the
F-35B with its thermal histories) while the panel is open.
