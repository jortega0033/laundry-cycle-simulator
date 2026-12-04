# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `laundry_cycle_simulator/server.py` | LC-01 | Loopback entry point and static resource allowlist. |
| `laundry_cycle_simulator/scenario.py` | LC-01 | Define arrivals, machines and pickup inputs. |
| `laundry_cycle_simulator/events.py` | LC-02 | Build deterministic event ordering. |
| `laundry_cycle_simulator/linen.py` | LC-03 | Track conservation and rewash. |
| `laundry_cycle_simulator/oracle.py` | LC-04 | Compare the independent minute simulation. |
| `laundry_cycle_simulator/browser.py` | LC-05 | Build the timeline and policy view. |
| `laundry_cycle_simulator/verification.py` | LC-06 | Connect offline replay and export. |

The input module freezes data shapes used by the engine. The reference code in tests reads those shapes and computes expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
