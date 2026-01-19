# AcCoRD v1.0 Acceleration + Dependent-Actor Relay (AF)

This repository extends the AcCoRD v1.0 reaction–diffusion (RD) molecular communication simulator with two goals:

1) **Run large microscopic diffusion workloads faster** by reducing memory and control-flow overhead in the tight per-molecule update loop.  
2) **Support observe → emit relaying inside the simulator** via a first-class “dependent actor” mechanism, enabling Amplify-and-Forward (AF) style relay experiments without external glue code.

The work is engineered to preserve:
- **Physical correctness** (diffusion statistics, boundary handling, reactions/surfaces/geometry rules)
- **Discrete-event scheduling correctness** (event ordering via timer/heap discipline)
- **Backward compatibility** (original configurations should still run)
- **Maintainability** (incremental integration rather than a risky full rewrite)

---

## What’s New

### 1) Microscopic diffusion acceleration (Data-Oriented Design / SoA)
Microscopic simulation updates each molecule position every time step and then applies geometry validity and boundary rules (reflection/absorption/region validity checks). In the original style, molecules are often stored as node-based objects (pointer-linked structures), which causes:
- pointer chasing (cache unfriendly)
- frequent allocations/deallocations
- poor vectorization/batching opportunities

This repo introduces a **Structure-of-Arrays (SoA) molecule pool** for a selected microscopic workload path:
- positions stored as **contiguous arrays**: `x[]`, `y[]`, `z[]`
- per-molecule step flag stored as `needUpdate[]` (retains the original semantics; note that the SoA-simple path may still process the full pool each step)
- fast add/remove via **swap-and-pop** (O(1) removal without shifting large arrays)
- capacity growth via **geometric expansion** (typically doubling) to keep amortized insertion O(1)


Additional notes aligned with the current implementation:
- The guarded SoA path treats the region/type’s **`MicroMoleculePool` as primary storage** (no list→pool→list copying during diffusion).
- The simple SoA diffusion kernel can optionally use **bulk RNG** by generating normal increments into arrays (`dx`, `dy`, `dz`) and then applying `x[i]+=dx[i]`, etc. This is intended to make the kernel more SIMD-/batch-friendly, even when end-to-end speedups are modest due to validation, RNG, and file I/O costs.
- Passive-actor position observations for the SoA-eligible region/type can be recorded from the same SoA pool (positions are stored as arrays at observation time and later printed in the same `Position:` text format).


**Engineering strategy (pilot channel):**  
Rather than refactoring every code path at once, the implementation can be enabled in a constrained mode that selects a **single simplest microscopic target** (a unique combination of region + molecule type) using **guard conditions**, so the SoA path is exercised safely while all other cases remain on the original path.

### 2) Dependent actor + AF relay inside the simulator
Many molecular relaying strategies follow:
- **Observe:** measure molecule count/concentration over a time window
- **Emit:** release a new burst proportional to that observation (AF), or after decoding/re-encoding (DF)

AcCoRD v1.0 typically does not treat “observation triggers emission” as a built-in scheduling primitive. This repo introduces a **dependent actor mechanism** so that:
- an “observer-side” event can directly trigger an “emitter-side” schedule update
- AF behavior can be expressed as a mapping from observation results to emission strength/time
- correctness is preserved by **updating the timer heap immediately** whenever a dependent actor’s next event time changes (so the global event order remains valid)


In this branch, a dependent (non-independent) **active** actor can be parameterized in the configuration with fields such as:
- `Dependent Passive Actor ID` (which passive actor’s observation triggers it)
- `Dependent Molecule Type` (which observed molecule type is used)
- `Dependent Trigger Mode` and `Dependent Trigger Value` (threshold mode vs. delta-count mode)
- `Dependent Trigger on Rising Edge?` (edge-triggered vs. level-triggered behavior)
- `Dependent Relay Mode` plus `Dependent Relay Gain/Bias/Min/Max Strength` (maps observation → emission strength, with clamping)


---

## Repository Layout (Typical)
> The exact names may differ slightly depending on your branch; use this as a map for what to look for.

- `src/`  
  Core simulator sources, including microscopic diffusion, actors, scheduler/timers, geometry/regions, reactions/surfaces.
- `config/`  
  Example experiment configurations describing regions/shapes, actors, emissions, observation windows, diffusion/reactions, and surface rules.
- `bin/` (optional)  
  Prebuilt executables or scripts for running baseline vs optimized builds, if provided.

---

## Build

This branch includes Windows batch build scripts and keeps the build workflow close to upstream AcCoRD where possible.

### Windows (GCC / MinGW-w64)
Requirements (typical):
- Windows 10/11 (64-bit)
- A C99-capable `gcc` available in `PATH` (e.g., MinGW-w64 via MSYS2 `mingw64`)

Build scripts (located under `src/`):
- `build_accord_opt_win.bat` → produces the optimized executable in `bin\accord_win.exe`
- `build_accord_debug_win.bat` → produces the debug executable in `bin\accord_win_debug.exe`

### Linux/macOS
If your branch includes a Makefile/CMake workflow, use it; otherwise follow the upstream build instructions for your platform.



## Quick Start

### Run a configuration
Executables in this branch accept the following optional command-line arguments:

- `CONFIG_PATH` (optional): path to a JSON `.txt` configuration (commonly under `config/`)
- `SEED` (optional): an unsigned integer seed override/offset used to set the simulator RNG seed

If `CONFIG_PATH` is omitted, the program uses the default config name compiled into the executable (see `CONFIG_NAME` in `src/accord.c`).

Examples:

**Windows (from repo root):**
```bat
bin\accord_win.exe config\accord_config_sample_point_diffusion.txt
bin\accord_win.exe config\accord_config_sample_all_shapes_micro.txt 3
```

**Linux/macOS (illustrative):**
```bash
./accord <CONFIG_PATH> <SEED>
```


### Output directory (`results/`)
At runtime, the simulator writes outputs under a `results` directory using the configured output filename.

Directory selection logic (typical for this branch):
1) If `results/` exists in the current working directory, it is used.
2) Else if `../results/` exists, it is used.
3) Else the simulator attempts to create `results/` in the current working directory (and exits with an error if creation fails).

For most workflows, running the executable from the repository root places outputs under:
- Windows: `results\`
- Linux/macOS: `results/`


### Enable the SoA “pilot channel” mode (if your branch supports it)
The integration strategy uses an **environment variable switch** at startup and then applies **guards** to find a single simplest `(region, molecule type)` target to “take over” with the SoA pool.

Examples (illustrative):
```bash
# Linux/macOS
export ACCORD_USE_SOA_SIMPLE=1
./accord ./config/<experiment_name>/

# Windows PowerShell
$env:ACCORD_USE_SOA_SIMPLE="1"
.\accord.exe .\config\<experiment_name>\
```

If your branch uses a different environment variable name, search the source for the SoA enable flag and adjust accordingly.

Note: on Windows `cmd`/PowerShell, setting the environment variable only affects the current shell session unless you persist it system-wide.

---

## How to Reproduce Performance Results

### Recommended measurement approach
- Use the same configuration and random seed for baseline vs optimized builds.
- Run multiple repetitions and report:
  - single-run time
  - multi-run average + variance (stability / reproducibility)

### What to expect (qualitative)
- **Micro-bench (pure iteration over molecules):** SoA can yield large speedups because it removes pointer chasing and improves cache locality.
- **End-to-end realistic configs:** overall speedup may be **moderate** because runtime can be dominated by:
  - random number generation (RNG)
  - heavy geometry validity/boundary checks
  - reaction/surface/hybrid logic
SoA primarily accelerates the memory-access-heavy part; the total gain depends on how much time the program spends in that part.

### Practical tips
- Pin CPU frequency / performance mode if possible.
- Ensure identical thread counts (if any parallelism exists).
- Report machine specs and compiler flags.

---
---
---

## Running the Sample Runner with a Fixed Seed (Windows PowerShell)

If you use the provided PowerShell runner to execute configs in batch, the seed override is hard-coded in **three** places in the script. To change the seed from `1` to another value, update all three so the logs and filenames remain consistent:

- **Line 44 (display only):** the banner text
  - `Write-Host "=== RUNNING $exeName with $configName (SEED=1) ==="`
- **Line 47 (effective):** the actual seed passed to the executable (**this is the one that changes behavior**)
  - `& $ExePath $ConfigPath 1 *> $tempLog`
- **Line 79 (filename tag only):** the copied result filename suffix
  - `$destFileName = "$configName_SEED1.txt"`

### Changing how many times to run

The runner script is not the intended place to control “how many repetitions” a scenario runs. If you want to change the number of runs / repetitions, **modify the configuration file itself** (the config controls repetition/realizations and related run-count parameters). Keep the runner responsible for orchestration and keep run-count semantics inside the config for reproducibility.

## Accuracy Metric Used in This Project (Script Definition)

This project reports an *output-level regression consistency* metric (named “accuracy”) computed by the PowerShell runner. It is **not** a statistical/physical “accuracy” measure; it is a strict match ratio over specific blocks parsed from the result `.txt` files.

### Core definition

- **Per config**
  - `AccuracyPercent = Matches / Total * 100`
  - If `Total == 0`, the script records accuracy as **100**.
  - (Implementation reference: `run_all_samples.ps1:L368-L391`)

- **Global final accuracy**
  - `FinalAccuracyPercent = sum(Matches) / sum(Total) * 100`
  - (Implementation reference: `run_all_samples.ps1:L364-L394`)

### Where `Matches` / `Total` come from

The script only parses **two kinds of blocks** from each result `.txt` file:

- `Count:` followed by an integer sequence (passive-actor molecule count sequence)
- `Position:` followed by `(x,y,z)` coordinate points (passive-actor molecule position points)

These block formats originate from the C-side text-output logic (search in `file_io.c` for the literal markers `Count:` and `Position:`). In this branch, recorded position observations are stored as coordinate arrays (`molPosX/molPosY/molPosZ`) at observation time and later printed using the same `Position:` text format.

### Parsing logic (how data is keyed)

The parser scans markers such as `Realization N:`, `ActiveActor N:`, `PassiveActor N:`, `MolID N:` to determine the **current context**. When it encounters `Count:` or `Position:`, it starts collecting data.

- Parser implementation: `run_all_samples.ps1:L150-L265`
- Each collected segment is stored under a unique key:
  - `R=<realization>|<ActorType>=<ActorIndex>|MolID=<molId>`
  - Example: `R=0|PassiveActor=2|MolID=1`
  - (Key construction: `run_all_samples.ps1:L209-L233`)

### Comparison logic

The comparison is performed per key (new vs old) and then accumulated.

#### 1) `Count` matching rule (element-wise equality)

For each key:

- Extract the `count` sequences from **new** and **old**
- `Total += max(len(new), len(old))`
- `Matches += number of aligned indices i where new[i] == old[i]` (only up to `min(len(new), len(old))`)

Reference: `run_all_samples.ps1:L287-L302`

Intuition: align the two count curves by time index and compare point-by-point; extra unmatched points (sequence length mismatch) increase `Total` but cannot increase `Matches`.

#### 2) `Position` matching rule (per-frame multiset comparison)

In the output, `Position:` is treated as frames: **one observation time per line**. For each frame:

- Convert both sides’ `(x,y,z)` lists into a multiset map: `coord_string -> multiplicity`
- Compute:
  - `posMatches += sum_k min(countNew(k), countOld(k))`
  - `posTotal   += sum_k max(countNew(k), countOld(k))`

Reference: `run_all_samples.ps1:L314-L348`

If one side has extra frames, all points in those extra frames are counted only in `posTotal` (as mismatches): `run_all_samples.ps1:L346-L347`.

Intuition: at each time point, treat the point cloud as an order-insensitive “bag” (duplicates counted); the more points that can be paired, the higher the score.

### Important caveats (what this “accuracy” really measures)

- This is **strict text-level consistency**:
  - `Count` requires exact integer equality.
  - `Position` requires exact coordinate-triplet equality (string key equality).
- Although an `Is-Close(AbsTol/RelTol)` helper exists (`run_all_samples.ps1:L135-L148`), it is **not used** in the comparison logic; matching remains strict.
- It only counts **passive actor** `Count/Position`. It does **not** include active-actor bit sequences or `Time:` floating values in the metric (data collection happens only under `Count:` / `Position:` modes).
- Potential integer overflow risk:
  - C writes `Count` as `uint64` (`%" PRIu64 "` in `file_io.c:L3062-L3072`),
  - but the script parses and casts to `int` (`run_all_samples.ps1:L235-L240`).
  - If counts exceed 32-bit range, overflow could distort the metric (usually not triggered if counts are small).
- `Position` comparison is order-insensitive but **value-sensitive**:
  - order of points does not matter (multiset map),
  - but any tiny numeric difference can become a mismatch because keys are formatted like `'{0:R},{1:R},{2:R}'` (`run_all_samples.ps1:L318-L328`).

## Configuration Concepts (What You’re Physically Testing)

AcCoRD experiments typically combine the following building blocks:

- **Regions & Shapes:** define the physical space (boxes/spheres/cylinders/meshes) and how space is partitioned.
- **Actors:** entities that release molecules (transmitters), observe molecules (receivers), or do both.
- **Molecule Types:** different species may diffuse differently or participate in different reactions.
- **Reactions:** chemical transformations in volume or at surfaces (if enabled).
- **Surface Rules:** reflections, absorptions, permeability, or reactive boundary behavior.
- **Simulation Regimes:** microscopic, mesoscopic, or hybrid (microscopic acceleration targets the microscopic path).

This repo’s SoA “pilot channel” is designed to safely accelerate a **simple microscopic subset** first (e.g., no reactions/surfaces/hybrid complications for the selected target), while leaving all other paths unchanged.

---

## Relay/AF Notes (Conceptual)

### AF (Amplify-and-Forward) in this simulator
AF means the relay does not decode bits/symbols; it **maps observation intensity directly to emission intensity**:
- observe a molecule count (or concentration proxy)
- compute an emission “strength” (often proportional, possibly with delay/jitter)
- schedule emissions accordingly

### DF (Decode-and-Forward) contrast
DF typically:
- observes molecules
- decides a symbol/bit (thresholding or likelihood-based)
- re-encodes and emits a fresh symbol burst

This repo’s dependent-actor mechanism is designed as an enabling primitive: once “observation triggers emission” is correct and efficient, AF/DF variants can be implemented as different mapping functions.

### Scheduling correctness (why heap updates matter)
When a dependent actor updates “the next event time” of another actor, the global timer heap must be updated immediately; otherwise:
- the main loop can pop events in the wrong order
- emissions may occur too late or out-of-sequence
- results become physically/temporally inconsistent

---

## Validation Checklist

When verifying correctness after enabling SoA / dependent actors:

- **Statistical diffusion behavior** matches baseline (within stochastic variation).
- **Boundary interactions** are identical in outcome distributions (reflect/absorb rules).
- **Event ordering** is consistent (no “late” emissions caused by stale heap ordering).
- **Config compatibility**: configs that should remain on the legacy path still run identically.

---

## Troubleshooting

- **No speedup observed**
  - Your configuration may be dominated by RNG/geometry validation/reactions/surfaces, not memory traversal.
  - Ensure SoA mode is actually enabled and the pilot target was selected.
- **Different numeric/stochastic outcomes**
  - Confirm identical random seeds and identical build flags.
  - Confirm you are not mixing baseline/optimized binaries or configs.
- **Crashes after enabling SoA**
  - The pilot-channel guards may be selecting an unsupported target (e.g., complex surfaces/hybrid/reactions). Tighten guards or switch off SoA mode.

---

## Citation
If you use this repo in academic work, cite:
- The original AcCoRD v1.0 paper/software reference (as specified by the upstream project)
- This repository (commit/tag) for the SoA acceleration and dependent-actor relay extension

---

## License
Follow the upstream AcCoRD license and any additional license files included in this repository.
