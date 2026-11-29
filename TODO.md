TODO — MVP Sprint
Window: 2026-11-30 to 2026-12-20 (KST), 21 days. Deadline: 2026-12-20.

All tasks start unchecked. Owners are proposed roles: M = mechanical lead, S = software/control lead, B = both. Confirm names and availability on Day 1. P0 = required; P1 = stretch. Hardware procurement and single-finger verification are critical-path tasks.
Week 1 — Design freeze and single finger (11/30–12/06)
- [ ] 11/30 · B · P0 — Agree scope, roles, budget, interfaces, safety requirements and shared Git workflow. Output: requirements and decision log.
- [ ] 12/01 · S · P0 — Read first paper; independently derive tendon displacement, moment arm and torque; estimate travel and continuous load requirements.
- [ ] 12/01 · M · P0 — Define finger joints, thumb opposition, spring return, tendon routing and forearm envelope; order missing sensors, bearings, wire and power components.
- [ ] 12/02 · M · P0 — CAD and print single-finger/spool prototype; record dimensions and revision.
- [ ] 12/02–03 · S · P0 — STM32 timer/PWM and serial command prototype; verify safe boot, command limits and power cutoff on unloaded servo.
- [ ] 12/04 · B · P0 — Assemble single finger; check travel, slack, return and binding at low load.
- [ ] 12/05 · S · P0 — Calibrate angle and tension measurement (or document delayed sensors); log timestamp, command, angle, tension and trial ID.
- [ ] 12/06 · B · P0 — Gate G1: single finger opens/closes repeatedly without binding; verify power cutoff; freeze validated interfaces. Reserve time for reprint.
Week 2 — Five-finger integration (12/07–12/13)
- [ ] 12/07–08 · M · P0 — Revise single-finger design, print remaining fingers and palm; build forearm frame and serviceable routing.
- [ ] 12/07–09 · S · P0 — Implement five-channel bounded commands, calibration, serial protocol and fault handling; independently test each channel.
- [ ] 12/09 · S · P0 — Collect single-finger baseline data at multiple safe commands and both motion directions; record sensor calibration and conditions.
- [ ] 12/10–11 · B · P0 — Assemble all five channels; verify supply capacity, routing interference and individual movement before simultaneous operation.
- [ ] 12/12 · B · P0 — Demonstrate open/close and light object grasp with fixed thumb opposition; no human-contact testing.
- [ ] 12/13 · B · P0 — Gate G2: five independently commanded fingers, repeatable opening/closing, safe stop and at least one documented light-object grasp. Buffer for repairs.
Week 3 — Validation and release (12/14–12/20)
- [ ] 12/14 · S · P0 — Complete instrumented single-finger baseline; run at least 10 repeated cycles under a documented low-load condition.
- [ ] 12/15 · S · P1 — Fit a simple friction/hysteresis model using training trials; evaluate held-out trials. If sensor data are inadequate, report blocker instead of inventing results.
- [ ] 12/16 · S · P1 — Implement bounded joint-feedback control and compare against baseline on identical trajectories. Defer advanced compensation if unstable.
- [ ] 12/17 · B · P0 — Grasp two lightweight objects, 10 trials each; record success count and failure modes. Record angle RMSE and repeatability for instrumented finger where data permit.
- [ ] 12/18 · B · P0 — Package CAD/STL, BOM, firmware, wiring, calibration, raw CSV, plots and build/run instructions. Confirm publication rights and license with teammate.
- [ ] 12/19 · B · P0 — Clean-build and repeat demo from documented steps; fix critical defects; record demo video and limitations.
- [ ] 12/20 · B · P0 — Gate G3: publish MVP v0.1 documentation and verified artifacts; label unmet targets explicitly. Final review and backlog.
Definition of done
- Five fingers physically integrated and each commanded independently; documented low-load operation and power cutoff.
- Proposed acceptance target: 10 consecutive open/close cycles without binding or intervention; grasp at least 8/10 trials on each of two preselected light objects. These are targets, not measured results; report actual outcomes.
- At least one calibrated single-finger angle/tension dataset, repeatability analysis and reproducible test procedure. If instrumentation is delayed, call release a mechanical demo, not a research-ready MVP.
- Source, CAD, BOM, wiring, build instructions, known limitations and contribution log available; no fabricated metrics or unsupported paper reproduction claims.
Schedule management
Daily 10-minute sync: completed work, next task, blocker. Each task records owner, status, evidence (commit/photo/data), and revised due date if needed. Update this file daily; review gates on 12/06, 12/13 and 12/20. Reserve the final day of each week for integration/repair rather than new features.

If procurement slips, use unloaded servo and simulation for parallel firmware work; do not substitute inferred tension for measured tension. If G1 fails, prioritize reliable single-finger behavior over printing all fingers. If G2 fails, release a clearly labeled partial prototype rather than claiming a five-finger MVP. Cut P1 work before P0 work.
After MVP
- [ ] Reproduce friction identification paper methods after confirming full experimental setup.
- [ ] Add friction compensation and compare against baseline on held-out trajectories.
- [ ] Extend sensing and tension control to additional fingers.
- [ ] Quantify effects of routing, load and wrist configuration; report uncertainty and limitations.
- [ ] Publish reproducible technical report and validated software release.
