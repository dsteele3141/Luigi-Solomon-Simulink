# Homeostatic Control System Modelling of Melancholia and Bipolar Illness

**Manfredi, Liu & Steele — University of Dundee, School of Medicine**
*Submitted to Cognitive Neurodynamics (Report format, R24) — under review*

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
Luigi-Solomon-Simulink/
│
├── 00_manuscript-code/          # Simulink models as used for the submitted manuscript
│   ├── FinalModels.slx          # Primary model — all four regimes (Jul 2025)
│   ├── FinalModels2024a.slx     # MATLAB 2024a compatible version (Jul 2025)
│   ├── PIDmodel.slx             # PID variant (Jan 2025)
│   └── PIDmodel_R03.mdl        # Readable XML version — minute-scale health model
│
├── 01_Matlab-code/
│   └── generate_figures.m       # Pure MATLAB reimplementation — generates fig3 & fig4
│
├── 02-backup/                   # Earlier Simulink iterations and model development history
│   ├── FinalModels.slx          # Working copies (Jul 2025)
│   ├── FinalModels2024a.slx
│   ├── PIDmodel.slx
│   └── models 9 1 25/           # Jan 2025 model iterations
│       ├── PIDmodel_R03.mdl     # Readable XML version — minute-scale model
│       ├── PIDmodel_R02_Old.slx # Previous revision (had lookup table instability)
│       ├── PIDmodel_R02_Old_O.slx
│       ├── model.jpg            # Screenshot: PID subsystem internal structure
│       ├── model old O.jpg      # Screenshot: top-level model (R02)
│       ├── output.jpg           # Scope output: R03 (clean, stable)
│       ├── outout old O.jpg     # Scope output: R02 (shows instability artefact)
│       └── models.pdf           # Model diagrams
│
├── CLAUDE.md                    # AI assistant context file
├── README.md                    # This file
│
└── 00_Manuscript/
    ├── Supplementary_R04.docx            # LATEST supplementary (TD formalisation) — confirm upload
    ├── 00_Cognitive Neurodynamics/       # Current submission (target journal)
    │   ├── Manfredi_et_al_2025_R24.docx  # Main manuscript (latest)
    │   ├── Supplementary_R03.docx        # Supplementary as submitted (confirm if R04 was uploaded)
    │   ├── Cover_R03.docx                # Cover letter
    │   ├── Fig 1.jpg                     # Solomon opponent-process theory diagram
    │   ├── Fig 2.jpg                     # Clinical target trajectories (schematic)
    │   ├── Fig 3.png                     # Block diagram + healthy model output
    │   └── Fig 4.jpg                     # Illness simulation outputs
    │
    └── 02_conceptual/                # Reference and development materials
        ├── Khoo book and code/       # Physiological control systems textbook + 29 Simulink models
        ├── PDFs to get started/      # Foundational papers on Solomon, motivation, addiction
        ├── Notes - Post exam Figures and Manuscript/  # Figure iterations and working docs
        ├── PID Simulink model/       # PID development iterations
        ├── Matlab model to get started/  # Introductory feedback loop example
        └── early manuscript versions/    # Full revision history (R01–R25)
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

**MATLAB reimplementation** (`01_Matlab-code/generate_figures.m`):
- Base MATLAB only — no Simulink, no additional toolboxes

---

## Manuscript Status

| Item | Status |
|------|--------|
| Target journal | Cognitive Neurodynamics |
| Format | Report (≤2500 words, ≤200-word abstract, ≤30 refs, ≤4 display items) |
| Current revision | R24 (Manfredi_et_al_2025_R24.docx) |
| Submission | Confirmed — under review |
| Supplementary submitted | R03 (confirm whether R04 with TD formalisation was uploaded) |
| Previous target | Brain journal (redirected after review) |
