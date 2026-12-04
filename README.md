# Laundry Cycle Simulator

Hospitality linen turnaround planning. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8834/ in Chrome.

    python -m laundry_cycle_simulator serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline linen-flow model from a deterministic event engine through different batching policies, shift disruptions, and restartable experiment replay. Write the simulator and independent tick reference.

**Score.** Count wrong minute snapshots, linen counts and batch transitions against an independent minute-clock reference. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Replay a linen shift and verify linen at every step. Match the independent tick simulator on 350 seeded shifts and every minute snapshot. The main example has four clean pieces at minute five and eight at minute eight. | 78 | [#1](https://github.com/jortega0033/laundry-cycle-simulator/issues/1) |
| 2 | Shift policies. Fifty policy pairs reproduce independent queue and wait totals. | 85 | [#9](https://github.com/jortega0033/laundry-cycle-simulator/issues/9) |
| 3 | Machine disruptions. Eighty breakdown histories keep every piece accounted for. | 87 | [#10](https://github.com/jortega0033/laundry-cycle-simulator/issues/10) |
| 4 | Multiple fabric classes. Fifty compatibility cases match the hand-authored transitions. | 88 | [#11](https://github.com/jortega0033/laundry-cycle-simulator/issues/11) |
| 5 | Checkpointed experiments. A hundred resume points match uninterrupted run hashes. | 89 | [#12](https://github.com/jortega0033/laundry-cycle-simulator/issues/12) |
| 6 | Batch shift comparisons. Twenty scenario sets reproduce all aggregate shortage and throughput reports. | 90 | [#13](https://github.com/jortega0033/laundry-cycle-simulator/issues/13) |

Phase 1 is estimated at 78 engineer hours. The full program is estimated at 517 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/laundry-cycle-simulator/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
