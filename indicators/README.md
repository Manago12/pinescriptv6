# Indicators

Pine Script v6 indicators built with this reference library.

## Entropic Time & Deformed Neural Dynamics (`entropic_time_neural_dynamics.pine`)

A market translation of Weberszpil & Sotolongo-Costa, *"Entropic Time, Psychophysics,
and Deformed Neural Dynamics: A Unified Physical Theory for Human Time Perception"*
([arXiv:2606.29427v1](https://arxiv.org/abs/2606.29427)).

The paper argues that subjective time is not clock time `t` but an **entropic clock** `τ`
reconstructed from entropy production, read out through a **Weber–Fechner** log compression
and implemented by **deformed integrate-and-fire neurons**. This indicator maps those three
layers onto a price series.

### Paper → market mapping

| Paper concept | Equation | Market analogue in the script |
|---|---|---|
| Coarse-grained entropy production `ΔS` | Sec. 2 | Normalized **Shannon entropy of the recent return distribution** ("market disorder") |
| Systemic vs. neural entropy split | Eq. 4 | Slow (EMA) systemic component + fast activity-driven component — avoids the bootstrap circularity of Sec. 2.2 |
| Entropic clock `τ = (ΔS/λ)^(1/γ)` | Eq. 3 | Per-bar internal-time increment; `γ = 1` recovers `τ ∝ t` |
| Subjective time `Ψ ~ A ln(τ/τ₀)` | Eq. 13 | Log-compressed "perceived pace" of the entropic clock |
| Leaky integrate-and-fire membrane | Eq. 24 | Accumulator driven by normalized momentum, leaking toward rest |
| Conformable derivative, order `α` | Eq. 25 | `(rate/ref)^(1−α)` factor reshaping the effective integration step |
| Tsallis `q`-deformed derivative | Eq. 31 | `1 + (1−q)(rate−ref)` prefactor adding nonlinear scale sensitivity |
| Spike / firing | Sec. 5–7 | Threshold crossing → **bull spike** (up) or **bear spike** (down), then reset |

### What you see

- **Membrane potential `V`** — the neuron, oscillating between the ±1 firing thresholds.
- **Market entropy** — disorder of the return distribution, `0` (ordered/trending) → `1` (disordered).
- **Entropic clock speed** and **perceived pace** — optional lines (off by default).
- **Spike markers** — ▲ bullish / ▼ bearish signals at threshold crossings.
- **Background shading** and a **readout table** with the live α, q, γ and metric values.
- **Alerts** — `ETDND bull spike` and `ETDND bear spike`.

### Key inputs

- **α (conformable order)** — `1` = ordinary time; lower values rescale the neuron's internal clock.
- **q (Tsallis)** — `1` = standard derivative; `≠1` warps sensitivity to the clock rate.
- **γ (entropy-time exponent)** — how entropy growth maps to internal time.
- **Firing threshold / τm / gain** — standard LIF tuning for signal frequency.

### Notes

- Pure indicator: it plots and emits `alertcondition()` signals but simulates no orders.
- The symmetric two-threshold neuron (fire up = bullish, fire down = bearish) is a modeling
  choice for market use; the paper's LIF fires in one direction only.
- This is an educational translation of a physics model, **not** trading advice.
