# AcCoRD Simulator Improvements (Course Project)

This repository contains our course-project work on the AcCoRD molecular communication (MC) reaction–diffusion (RD) simulator.  
Our goal is to improve simulation practicality in two directions:

1) **Performance-oriented refactoring** of the microscopic diffusion path (data-oriented design).  
2) **Modeling/functionality extensions** to support relay-like behaviors (observation-triggered emissions, including AF-style relaying).

A key detail of our development history: we made **two rounds of changes**:
- **Round 1:** implemented and validated ideas on a baseline derived from **Jack’s AcCoRD 2.0** work.
- **Round 2:** the instructor required changes based on **AcCoRD 1.0**; during porting we found many improvements can be applied cleanly to 1.0, so we produced a **final 1.0-based implementation**.

---

## Background (What AcCoRD Does)

AcCoRD is an event-driven RD simulator tailored for molecular communication studies. It supports:
- particle-based (microscopic) diffusion,
- reactions (depending on configuration),
- actor-based emission/observation behaviors,
- event scheduling via a global simulation loop.

Our work focuses on the **microscopic diffusion kernel** and the **actor emission logic**.

---

## What We Changed (High-Level)

### 1) Data-Oriented Microscopic Diffusion: SoA Molecule Pool

**Problem in baseline:** the classic per-molecule traversal path is often pointer-heavy and cache-unfriendly (especially with linked-list style containers), which can dominate runtime when molecule counts are high.

**Our approach:** introduce a **Structure-of-Arrays (SoA)** style molecule pool:
- store molecule attributes in contiguous arrays (e.g., `x[]`, `y[]`, `z[]`, `type[]`),
- use swap-and-pop for add/remove to keep arrays dense,
- enable tighter loops and better locality for coordinate updates.

**Why it matters:** SoA reduces indirection and improves cache behavior. Even when RNG is dominant, a cleaner memory layout still helps stabilize throughput and provides a better base for future SIMD/multicore work.

---

### 2) Guarded Integration Path (Compatibility-Preserving)

Not all region configurations are compatible with the SoA processing path (e.g., some complex configurations require legacy behavior).

So we add a **guarded entry** to the diffusion routine:
- **Check configuration compatibility**
- If compatible → go through the **SoA diffusion path**
- If not compatible → **fallback** to the baseline (legacy) linked-list path

This makes the optimization **safe to use in practice**: you get speedups when possible, and correctness/coverage when not.

---

### 3) Dependent Active Actors (Observation-Triggered Emissions)

**Problem in baseline:** many relay behaviors require external orchestration (e.g., run simulator, read observation, inject new emissions out-of-band).

**Our approach:** extend actor behavior so an active actor can be **dependent** on a passive observation:
- a passive actor observes molecules in a region
- the dependent active actor uses that observation as a trigger
- emissions occur in-simulator without manual intervention

This feature is especially useful for relay-like designs and multi-stage experiments.

---

### 4) Amplify-and-Forward (AF)-Style Relaying Inside the Simulator

Using dependent actors, we implement an **AF-style relaying behavior**:
- relay emission magnitude (or probability) is derived from observed molecule counts/statistics
- relay can operate over time windows aligned with the simulator’s event schedule

This enables end-to-end relay experiments that remain consistent with AcCoRD’s event/actor architecture.

---

## Two Rounds of Development

### Round 1: Work Built on Jack’s AcCoRD 2.0 Baseline

This stage includes:
- initial SoA pool design + validation,
- early guarded diffusion integration,
- early experiments linking observation to emission logic.

### Round 2: Final Work Based on AcCoRD 1.0

During the port, we realized the same ideas are applicable with minimal conceptual changes:
- guarded SoA path fits naturally into 1.0 diffusion structure,
- pool operations map cleanly (swap-and-pop),
- dependent actors integrate with the event/actor model.

So the final deliverable is a **clean 1.0-based implementation** that preserves baseline behavior via guarded fallback.

---

## Prebuilt Windows Executables (bin)

For convenience, we provide two precompiled Windows executables in:

`AcCoRD-master-new-main\bin`

- **accord_win_old.exe**: the executable compiled from the **original AcCoRD 1.0** codebase (baseline).
- **accord_win_new.exe**: the executable compiled from our **accelerated/optimized** implementation.

These two binaries are intended for quick A/B comparison under the same simulation configuration.

---

## How to Navigate the Changes

If you want to understand the work quickly:

1) **SoA pool implementation**
   - add/remove logic (swap-and-pop)
   - memory layout and invariants

2) **Guarded diffusion path**
   - compatibility check
   - SoA fast path
   - legacy fallback

3) **Simulation loop / scheduling (context)**
   - priority-queue / minimum-timer event execution
   - where diffusion steps sit in the event chain

4) **Dependent actor + AF relaying**
   - observation → trigger → emission
   - AF mapping from observation to emission parameters

---

## Expected Behavior and Compatibility Notes

- If the model configuration is SoA-compatible, diffusion uses the optimized path.
- If not, the simulator **automatically falls back** to the legacy path.
- No user-side changes should be required to keep existing experiments working (the guard ensures coverage).

---

## Reproducibility (What to Measure)

- **Correctness parity:** compare observation statistics / trajectories between legacy vs guarded SoA (when applicable).
- **Performance profiling:** measure diffusion step time vs molecule count; separate “upper-bound” coordinate-update microbench from realistic RNG-heavy diffusion.
- **End-to-end AF demo:** verify relay triggers and emissions match expected timing and amplification behavior.

---

## Acknowledgements

- Original AcCoRD framework by Adam Noel et al. (AcCoRD 1.0).
- Our exploratory baseline included reference work derived from Jack’s AcCoRD 2.0 code branch.
- AF relaying and tau-leaping literature inspired parts of our modeling direction; our implementation focuses on an in-simulator integration consistent with AcCoRD’s actor/event design.
