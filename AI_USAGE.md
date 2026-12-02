# AI Usage Documentation

This document records how AI tools were used during Mini-Project #1, which tasks were assisted by AI, how outputs were independently verified, and where modeling assumptions or suggestions were discussed, modified, or challenged.

## 1. AI Tools Used
- **Google Antigravity (Gemini)** — used as an interactive coding and scientific-modeling assistant.

## 2. Tasks Assisted by AI
- **Repository & project setup:** Cloned the GitHub repository locally and scaffolded the required submission directory layout (`README.md`, `requirements.txt`, notebooks, `figures/`, `AI_USAGE.md`).
- **Q1 — Part A (Model Selection & Implementation):** Discussed trade-offs between biophysical differential-equation models and point-process ISI models, implemented three simple biologically grounded spike-train generators (`simulate_regular`, `simulate_irregular`, `simulate_bursting`) with a 2 ms refractory period, and generated both a raster preview and a visual action-potential (AP) waveform reconstruction.
- **Q1 — Part B (Visual & Numerical Analysis):** Implemented `summarize_spike_train` and `compute_short_isi_runs`, generated temporal distribution (raster + 0.1 s binned counts) and ISI distribution + sequential ISI figures, and documented the comparative interpretation.
- **Q1 — Part C (Validation Suite):** Designed and ran 6 automated PASS/FAIL checks covering temporal bounds/refractory behavior, zero-jitter and deterministic-bursting fidelity, variability sensitivity, theoretical long-duration convergence, duration scaling & edge cases (`0 s`, `0.01 s`, invalid inputs), and seed reproducibility.
- **Q1 — Part D (Multi-Realization Simulation & Plots):** Generated code to run 30 independent 5-second realizations per neuron, tabulate `mean / std / min / max` across realizations, and plot 5-realization rasters (`q1_partD_realization_rasters.png`) and metric-stability distributions (`q1_partD_metric_stability.png`). I drafted the Part D scientific conclusions independently from the outputs and used AI to polish the wording and align the exact numerical ranges.
- **Q2 — Parts A & B (Data Audit, Cleaning & Feature Construction):** Implemented pandas data-audit tables (variable types, missing values, near-duplicates, numerical ranges, raw categorical counts), collapsed identical-spec duplicate listings by averaging each duplicate group's price, mapped `OpSys` into 6 OS families (`OpSys_Clean`), extracted `Storage type` and `Total_Storage_GB` from `Memory`, and added automated PASS/FAIL validation checks plus full mapping audit tables.
- *(Subsequent sections — Q2 Parts C–E — will be logged here as work progresses.)*

## 3. Examples of AI-Generated Code / Suggestions
- Three clean NumPy simulation functions matching a ~20 Hz target firing rate across all three neuron types while keeping every parameter directly interpretable in seconds (`mean_isi`, `jitter_sd`, `refractory_s`, `intra_isi_mean`, `inter_isi_mean`).
- Two-panel preview raster plot comparing the full 5-second recording alongside a 1-second zoomed window.

## 4. Verification of AI Output
- Verified expected firing rates analytically (e.g., for the irregular refractory Poisson process, $\mathbb{E}[\text{ISI}] = t_{\text{ref}} + (\mu - t_{\text{ref}}) = 0.05\text{ s} \Rightarrow 20\text{ Hz}$; for bursting, 4 spikes per $3 \times 0.008 + 0.176 = 0.200\text{ s}$ cycle $\Rightarrow 20\text{ Hz}$).
- Executed the notebook from top to bottom and checked the printed spike counts, rates, ISI medians, CVs, and raster plots.
- *(Formal validation checks in Q1 Part C and Q2 data-audit checks will be documented here once completed.)*

## 5. Assumptions, Suggestions, or Decisions Challenged / Modified
- **Simplifying from Izhikevich ODEs to transparent ISI models:** We initially implemented the Izhikevich (2003) 2D differential-equation model with Ornstein–Uhlenbeck synaptic noise. After reviewing the code, I rejected that version because it introduced too many abstract biophysical parameters (`a`, `b`, `c`, `d`, `u`, `tau_syn`, `burn_in`) that were harder to interpret and explain directly. Instead, I chose simpler, biologically grounded ISI models (Gaussian-jitter regular, refractory Poisson irregular, and two-timescale stochastic bursting) that remain organic and realistic while keeping every parameter transparent and easy to test and explain.
- **Catching an edge-case warning & tightening validation (Part C):** Running the `0.01 s` edge-case check caught a `RuntimeWarning: Mean of empty slice` in `summarize_spike_train` when the recording was shorter than the `0.1 s` bin width; we fixed the bin guard and made the test treat `RuntimeWarning` as a failure. Questioning why the zero-jitter check (`Check 2`) was needed also revealed an unnecessary `if jitter_sd > 0` shortcut that bypassed `rng.normal` — removing it simplified the code and ensured deterministic tests exercise the real code path.
- **Catching hidden capitalization & spacing variants in Q2 (Parts A & B):** The initial Part A audit only checked leading/trailing whitespace and treated `Product` capitalization differences as harmless. I questioned whether capitalization or internal spacing variations existed across text columns; a systematic check uncovered `42` case-variant groups in `Product`, `2` in `CPU_Type`, and double spaces (`+  `) in `Memory` — which had hidden `2` additional identical-spec duplicate pairs (`HP EliteBook 850` and `Lenovo ThinkPad Yoga`, increasing duplicates from `24` to `26`). We updated Part B to normalize spacing and canonicalize capitalization *before* averaging duplicate groups (`1,275 → 1,249` rows) and added a validation check proving zero remaining case/spacing collisions.
- *(Additional refinements from Q2 Parts C–E will be added here.)*
