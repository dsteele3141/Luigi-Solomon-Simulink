# Homeostatic Control System Modelling of Melancholia and Bipolar Illness

**Manfredi, Liu & Steele — University of Dundee, School of Medicine**
Code for: Manfredi L, Liu X, Steele JD (2026). **Cognitive neurodynamics of affective disorders.** *Cognitive Neurodynamics* 20(1):144. [doi:10.1007/s11571-026-10507-2](https://doi.org/10.1007/s11571-026-10507-2) (open access, CC BY 4.0). Also on [Discovery, University of Dundee](https://discovery.dundee.ac.uk/en/publications/cognitive-neurodynamics-of-affective-disorders/).

---

## What This Project Is

This is a **theoretical-conceptual paper**, not an experimental or clinical study. It proposes a unifying computational framework for two severe psychiatric illnesses — melancholia (unipolar depression) and bipolar illness — by expressing Solomon & Corbit's opponent-process theory of affect as a formal engineering control system.

The central argument is that melancholia and bipolar illness are not independent disorders requiring separate mechanisms, but rather **distinct dynamical failure modes of the same motivational homeostatic controller** — analogous to how drift and oscillation are canonical failure modes of any control system.

---

## Core Theory

### Solomon's Opponent-Process Theory

Affective responses to a stimulus arise from two competing processes:

- **a-process**: fast, stimulus-locked primary response (pleasure/activation)
- **b-process**: slow, adaptive opponent response (builds during stimulus, peaks after offset)
- **Net affective state**: `e(t) = a(t) − b(t)`

This paper translates this qualitative framework into a quantitative control-systems model, and introduces a second layer of novelty by formally linking Solomon's b-process adaptation to **temporal-difference (TD) learning**.

### The Model

A single feedforward architecture is used throughout:

```
Stimulus → [a-process] ──────────────────────────────→ [Sum] → e(t)
                │                                          ▲
                └→ [Delay δ] → [Gain K] → [LPF τ₁] → [LPF τ₂] → b(t) ─┘
                                                        (b-process)
```

The same architecture produces four distinct dynamical regimes through **parameter changes only** — no structural modifications:

| Regime | Parameter change | Clinical timescale | Behaviour |
|--------|-----------------|-------------------|-----------|
| Health | Nominal K, τ | Minutes | Classical opponent-process shape |
| Addiction | Repeated stimulation before b-process recovery | ~30 days | Progressive downward allostatic drift |
| Melancholia | K >> 1, τ_b ≈ 60–100 days | ~250 days | Sustained negative drift; onset → nadir → slow recovery |
| Bipolar illness | Damping ratio ζ < 1 | ~300–550 days | Underdamped oscillation; asymmetric manic/depressive phases |

The bipolar regime emerges from the classical second-order underdamped equation:

```
ë(t) + 2ζω₀ė(t) + ω₀²e(t) = 0,   ζ < 1
```

### The TD Learning Layer

A key theoretical contribution is the formal embedding of TD learning within the opponent-process framework. The architecture operates at two separated timescales:

**Within-episode** (fast, feedforward, stable — the Simulink signal path):
```
e_n(t) = a_n(t) − b_n(t; θ_b^n)
```

**Between-episode** (slow, TD-driven parameter update):
```
R_n = ∫ ρ(t) · e_n(t) dt          (episode-level affective return)
δ_n = R_n + γV_{n+1} − V_n        (TD prediction error)
θ_b^{n+1} = θ_b^n + α_b · δ_n · ∇_{θ_b} R_n   (opponent parameter update)
```

TD prediction errors do **not** act on e(t) within an episode — this would close a loop through the slow b-process and cause instability. Instead they update the *parameters* of the b-process (K, τ, τ₁, τ₂) between episodes. This preserves feedforward stability within episodes while allowing experience-driven adaptation across them.

This formalises the failure modes mechanistically:

| Illness | TD failure mode | Parameter consequence |
|---------|----------------|----------------------|
| Melancholia | E[δ_n] < 0 — biased negative prediction errors | K↑, τ↑ across episodes → b-process overwhelms a-process → stable downward drift |
| Bipolar | Adaptive update mechanism itself is underdamped | θ_b^n oscillates across episodes → slow mood cycling without within-episode feedback |

The key insight for bipolar is that **oscillation lives in parameter space across episodes**, not in the signal loop within an episode. This distinguishes the framework from simple oscillator models of bipolar illness.

---

## Repository Structure

```
00_manuscript-code/          # Simulink models used for the published paper
├── FinalModels.slx          # Primary model — all four regimes (Jul 2025)
├── FinalModels2024a.slx     # MATLAB 2024a compatible version (Jul 2025)
├── PIDmodel.slx             # PID variant (Jan 2025)
└── PIDmodel_R03.mdl         # Readable XML version — minute-scale health model
```

---

## The Simulink Models — Technical Detail

### PIDmodel_R03.mdl (minute-scale, readable XML)

Runs for 10 simulated seconds. Demonstrates healthy opponent-process dynamics with repeated stimuli.

**Block structure:**

| Block | Parameters | Function |
|-------|-----------|----------|
| Repeating Sequence | — | Generates repeated stimulus pulses |
| `a process` (1D Lookup table) | Breakpoints: 0–5 s; Values: 0 → 2.0 → 0 | Nonlinear a-process waveform shape |
| Add (Sum) | `+` and `−` inputs | Computes `e(t) = a(t) − b(t)` |
| PID subsystem (custom) | Kp=0.2, Ki=0.25, Kd=0.25, output gain=10 | Drives b-process activation |
| System Fcn (Transfer Function) | Denominator `[1 1 1]` → `1/(s²+s+1)` | b-process dynamics (ω₀=1, ζ=0.5) |
| Transport Delay | 0.1 s | Neural latency (~100 ms) |
| Gain | −1 | b-process opposes a-process |
| Scope | 3 channels | Displays: `a process`, `error(a-b)`, `Gain1` |

**Solver:** VariableStepAuto, RelTol = 1×10⁻⁵

**R02 → R03 change:** The b-process lookup table (which caused a ~0.3 s instability) was replaced with the direct transfer function `1/(s²+s+1)`. Delay reduced from 0.2 s to 0.1 s.

### FinalModels.slx (all four regimes, binary)

The published model. Implements the same feedforward architecture at month-to-year timescales by rescaling parameters. Produces the outputs in Fig 4:

- **Panel A — Addiction**: ~30-day drift to −35 affective units under repeated stimulation
- **Panel B — Bipolar**: ~550-day simulation; ~300-day oscillation period; manic peaks ~+25, depressive troughs ~−40
- **Panel C — Unipolar/Melancholia**: ~300-day simulation; onset ~28 days, sustained nadir ~−35 for ~200 days, slow recovery

---

## Key Figures

| Figure | Content |
|--------|---------|
| Fig 1 | Solomon & Corbit's opponent-process theory — stimulus, a/b processes, net response, block diagram |
| Fig 2 | Schematic clinical target trajectories: stimulus event, addiction, bipolar, unipolar |
| Fig 3 | Full feedforward block architecture (Fig 3C) + healthy model simulation output |
| Fig 4 | Simulink outputs for addiction (A), bipolar illness (B), unipolar depression (C) |

---

## What the Code Does Not Do

- No parameter fitting to patient data
- No statistical analysis
- No experimental data processing
- No optimisation routines
- The models are **qualitative demonstrations** that canonical parameter changes in a single control system produce clinically recognisable phenomenology

---

## Software Requirements

**Simulink models** (`00_manuscript-code/`):
- MATLAB with Simulink (built in R2024b, exported to R2023a format)
- `FinalModels2024a.slx` for MATLAB 2024a compatibility
- No additional toolboxes required beyond Simulink

---

## Citation

If you use these models, please cite:

> Manfredi L, Liu X, Steele JD (2026). Cognitive neurodynamics of affective disorders. *Cognitive Neurodynamics*, 20(1), 144. https://doi.org/10.1007/s11571-026-10507-2

```bibtex
@article{Manfredi2026,
  author  = {Manfredi, Luigi and Liu, Xinpeng and Steele, J. Douglas},
  title   = {Cognitive neurodynamics of affective disorders},
  journal = {Cognitive Neurodynamics},
  year    = {2026},
  volume  = {20},
  number  = {1},
  pages   = {144},
  doi     = {10.1007/s11571-026-10507-2}
}
```
