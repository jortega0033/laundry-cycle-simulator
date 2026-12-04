# Laundry Cycle Simulator

Phase 1 of [the program](https://github.com/jortega0033/laundry-cycle-simulator/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Know when linen is clean | Show the first minute each demand can be met | Four pieces are clean at minute five |
| Explain queue delays | Expose each machine start, finish and rewash | The single rewash completes at minute four |
| Compare saved runs | Keep the exact scenario and event order with the export | An offline restart reproduces the trace |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and computed runs. A reopened result keeps the input revision and exact output.

Phase 1 uses integer minutes, up to 12 machines, 1,000 pieces and a 24-hour shift. Durations and rewash outcomes come from the scenario.

### Core method

1. Use a priority queue keyed by minute, event category and stable ID. At each minute apply finishes, arrivals and pickups in that order, then dispatch. Machines take oldest eligible linen up to capacity. Positive durations prevent a zero-time loop.
2. Give linen pieces stable batch membership and track dirty, wash, wet, dry, clean and collected states. A declared first-pass rewash returns items to dirty once. After each time slice sum every state and compare with admitted arrivals.
3. Record ordered state deltas and minute summaries. An independent minute-clock reference checks every minute, including times when the production event queue skips ahead.

### Data contracts

- Scenario holds timestamped arrivals, machine capacities and durations, a stable dispatch policy and planned rewash IDs.
- Run stores ordered transitions, per-minute state totals, completed items and source revision.

### Local workflow and failure boundaries

Open the eight-piece shift, replay the machine timeline and compare when the clean batches are ready. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Eight dirty pieces at minute zero, wash capacity four for three minutes, dry capacity four for two minutes. Four are clean at minute five and all eight at minute eight.
2. With one item and one-minute cycles, a first-pass rewash at minute two returns the item to dirty. It is clean at minute four.
3. A dryer completion and a pickup at the same minute count the completed batch before the pickup.

Match the independent tick simulator on 350 seeded shifts and every minute snapshot. The main example has four clean pieces at minute five and eight at minute eight.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/laundry-cycle-simulator/issues/1) lists the finish line. Estimated effort is 78 engineer hours.

1. Match the independent tick simulator on 350 seeded shifts and every minute snapshot. The main example has four clean pieces at minute five and eight at minute eight.
2. Conserve every admitted piece throughout dispatch, pickup and first-pass rewash. Tied events replay in the same order.
3. In offline Chrome, scrub the two-batch demo, compare a rewash case and reopen the same saved trace and export.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 LC-01 Define arrivals, machines and pickup inputs | The current scaffold | 13 |
| 2 | #3 LC-02 Build deterministic event ordering | #2 LC-01 | 13 |
| 3 | #4 LC-03 Track conservation and rewash | #3 LC-02 | 13 |
| 4 | #5 LC-04 Compare the independent minute simulation | #2 LC-01 | 13 |
| 5 | #6 LC-05 Build the timeline and policy view | #4 LC-03 | 13 |
| 6 | #7 LC-06 Connect offline replay and export | #5 LC-04, #6 LC-05 | 13 |

Freeze the input format in LC-01. The engine follows LC-02 and LC-03. The reference work in LC-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
