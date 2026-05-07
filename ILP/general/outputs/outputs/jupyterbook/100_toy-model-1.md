# Toy Model Set 1

A collection of increasingly complex Markov Decision Process (MDP) models used for demonstrating robust optimization techniques. These models are designed to illustrate the Best-Worst Case (BWC) framework for robust MDPs.

The models increase in complexity from 2 states/3 actions (Model A) to 4 states/4 actions (Model B) to 6 states/5 actions (Model C).

---

## Common Framework

All models share these underlying mathematical structures:

### Discount Factor

$$\gamma = 0.9$$

### Target Distribution

$$\boldsymbol{\alpha} = \begin{bmatrix} \frac{1}{n} & \frac{1}{n} & \cdots & \frac{1}{n} \end{bmatrix}^\top$$

where $n$ is the number of states.

---

## Model A: Baseline (2 States, 3 Actions)

The simplest version. States represent severity of a patient's condition.

### States: $S = \{0, 1\}$

| Index | Name |
|-------|------|
| 0 | mild |
| 1 | severe |

### Actions: $A = \{0, 1, 2\}$

| Index | Name | Description |
|-------|------|-------------|
| 0 | prevent | Least intervention |
| 1 | monitor | Watchful waiting |
| 2 | treat | Most intervention |

### Reward Matrix $\mathbf{r}$

$$
\mathbf{r} =
\begin{bmatrix}
10.0 & 6.0 & 3.0 \\
2.0 & 5.0 & 9.0
\end{bmatrix}
$$

### Upper Transition Probabilities $\bar{\mathbf{p}}(s'|s,a)$

| $s$ | $a$ | $P(s'=0)$ | $P(s'=1)$ |
|------|------|------------|------------|
| 0 | prevent | 0.90 | 0.25 |
| 0 | monitor | 0.60 | 0.55 |
| 0 | treat | 0.30 | 0.85 |
| 1 | prevent | 0.25 | 0.90 |
| 1 | monitor | 0.55 | 0.60 |
| 1 | treat | 0.85 | 0.30 |

### Lower Transition Probabilities $\underline{\mathbf{p}}(s'|s,a)$

| $s$ | $a$ | $P(s'=0)$ | $P(s'=1)$ |
|------|------|------------|------------|
| 0 | prevent | 0.80 | 0.20 |
| 0 | monitor | 0.50 | 0.50 |
| 0 | treat | 0.20 | 0.80 |
| 1 | prevent | 0.20 | 0.80 |
| 1 | monitor | 0.50 | 0.50 |
| 1 | treat | 0.80 | 0.20 |

### Story

Clear best choice: **prevent** for mild state, **treat** for severe state. The **monitor** action is a genuine middle ground.

---

## Model B: Expanded (4 States, 4 Actions)

An intermediate model with 4 severity levels and 4 actions.

### States: $S = \{0, 1, 2, 3\}$

| Index | Name |
|-------|------|
| 0 | mild |
| 1 | moderate |
| 2 | bad |
| 3 | worse |

### Actions: $A = \{0, 1, 2, 3\}$

| Index | Name | Effect |
|-------|------|--------|
| 0 | intensity_low | Prevention (high stay probability) |
| 1 | monitor | Watchful waiting (moderate drift) |
| 2 | treat | Active improvement (shift toward milder states) |
| 3 | wait | Deterioration (shift toward worse states) |

### Reward Matrix $\mathbf{r}$

$$
\mathbf{r} =
\begin{bmatrix}
10.0 & 6.0 & 3.0 & 1.0 \\
4.0 & 8.0 & 7.0 & 2.0 \\
2.0 & 5.0 & 9.0 & 3.0 \\
1.0 & 3.0 & 6.0 & 8.0
\end{bmatrix}
$$

### Upper Transition Probabilities $\bar{\mathbf{p}}(s'|s,a)$

Each cell shows $P(s'|s,a)$ for a given source state $s$ and action $a$.

| $s$ | $a$ | $s'=0$ | $s'=1$ | $s'=2$ | $s'=3$ |
|------|------|---------|---------|---------|---------|
| 0 | prevent | 0.85 | 0.10 | 0.04 | 0.01 |
| 0 | monitor | 0.70 | 0.20 | 0.07 | 0.03 |
| 0 | treat | 0.50 | 0.30 | 0.15 | 0.05 |
| 0 | wait | 0.65 | 0.20 | 0.10 | 0.05 |
| 1 | prevent | 0.10 | 0.80 | 0.07 | 0.03 |
| 1 | monitor | 0.15 | 0.65 | 0.15 | 0.05 |
| 1 | treat | 0.25 | 0.40 | 0.25 | 0.10 |
| 1 | wait | 0.07 | 0.55 | 0.25 | 0.13 |
| 2 | prevent | 0.05 | 0.10 | 0.75 | 0.10 |
| 2 | monitor | 0.07 | 0.15 | 0.60 | 0.18 |
| 2 | treat | 0.10 | 0.25 | 0.45 | 0.20 |
| 2 | wait | 0.03 | 0.07 | 0.50 | 0.40 |
| 3 | prevent | 0.02 | 0.05 | 0.13 | 0.80 |
| 3 | monitor | 0.03 | 0.07 | 0.20 | 0.70 |
| 3 | treat | 0.05 | 0.13 | 0.30 | 0.52 |
| 3 | wait | 0.01 | 0.03 | 0.21 | 0.75 |

### Lower Transition Probabilities $\underline{\mathbf{p}}(s'|s,a)$

Computed as 0.68-0.75x the upper bounds: $\underline{p} = f_a \cdot \bar{p}$ where $f = [0.75, 0.70, 0.68, 0.72]$.

| $s$ | $a$ | $s'=0$ | $s'=1$ | $s'=2$ | $s'=3$ |
|------|------|---------|---------|---------|---------|
| 0 | prevent | 0.64 | 0.08 | 0.03 | 0.01 |
| 0 | monitor | 0.49 | 0.14 | 0.05 | 0.02 |
| 0 | treat | 0.34 | 0.20 | 0.10 | 0.03 |
| 0 | wait | 0.47 | 0.14 | 0.07 | 0.04 |
| 1 | prevent | 0.08 | 0.60 | 0.05 | 0.02 |
| 1 | monitor | 0.11 | 0.46 | 0.11 | 0.04 |
| 1 | treat | 0.17 | 0.27 | 0.17 | 0.07 |
| 1 | wait | 0.05 | 0.40 | 0.18 | 0.09 |
| 2 | prevent | 0.04 | 0.08 | 0.56 | 0.08 |
| 2 | monitor | 0.05 | 0.11 | 0.42 | 0.13 |
| 2 | treat | 0.07 | 0.17 | 0.31 | 0.14 |
| 2 | wait | 0.02 | 0.05 | 0.36 | 0.29 |
| 3 | prevent | 0.02 | 0.04 | 0.10 | 0.60 |
| 3 | monitor | 0.02 | 0.05 | 0.14 | 0.49 |
| 3 | treat | 0.03 | 0.09 | 0.20 | 0.35 |
| 3 | wait | 0.01 | 0.02 | 0.15 | 0.54 |

### Story

Each action tells a coherent story across all states:
- **prevent**: Stay in current state (80-85% self-transition)
- **monitor**: Moderate uncertainty in outcomes
- **treat**: Shifts probability toward milder states
- **wait**: Shifts probability toward worse states

---

## Model C: Full Complexity (6 States, 5 Actions)

The most complex version with 6 severity levels and 5 actions.

### States: $S = \{0, 1, 2, 3, 4, 5\}$

| Index | Name |
|-------|------|
| 0 | mild |
| 1 | moderate |
| 2 | bad |
| 3 | worse |
| 4 | worst |
| 5 | critical |

### Actions: $A = \{0, 1, 2, 3, 4\}$

| Index | Name | Effect |
|-------|------|--------|
| 0 | intensity_low | Strong prevention |
| 1 | monitor | Watchful waiting |
| 2 | treat_mild | Active intervention |
| 3 | wait | Deterioration |
| 4 | evacuate | Emergency action (prioritizes mild/moderate outcomes) |

### Reward Matrix $\mathbf{r}$

$$
\mathbf{r} =
\begin{bmatrix}
10.0 & 6.0 & 4.0 & 1.0 & 0.5 \\
5.0 & 9.0 & 7.0 & 3.0 & 2.0 \\
2.0 & 6.0 & 8.0 & 4.0 & 2.5 \\
1.0 & 4.0 & 7.0 & 6.0 & 3.0 \\
0.5 & 2.0 & 5.0 & 7.0 & 4.0 \\
0.0 & 1.0 & 3.0 & 5.0 & 6.0
\end{bmatrix}
$$

### Upper Transition Probabilities $\bar{\mathbf{p}}(s'|s,a)$

Shown as heatmap-friendly tables for select actions:

| $s$ | $a$ | $s'=0$ | $s'=1$ | $s'=2$ | $s'=3$ | $s'=4$ | $s'=5$ |
|------|------|---------|---------|---------|---------|---------|---------|
| 0 | prevent | 0.88 | 0.08 | 0.03 | 0.01 | 0.00 | 0.00 |
| 0 | monitor | 0.75 | 0.15 | 0.07 | 0.02 | 0.01 | 0.00 |
| 0 | treat_mild | 0.65 | 0.22 | 0.10 | 0.02 | 0.01 | 0.00 |
| 0 | wait | 0.70 | 0.18 | 0.08 | 0.03 | 0.01 | 0.00 |
| 0 | evacuate | 0.85 | 0.10 | 0.04 | 0.01 | 0.00 | 0.00 |
| 1 | prevent | 0.08 | 0.84 | 0.06 | 0.02 | 0.00 | 0.00 |
| 1 | monitor | 0.15 | 0.68 | 0.12 | 0.04 | 0.01 | 0.00 |
| 1 | treat_mild | 0.20 | 0.45 | 0.25 | 0.08 | 0.02 | 0.00 |
| 1 | wait | 0.10 | 0.60 | 0.18 | 0.09 | 0.02 | 0.01 |
| 1 | evacuate | 0.20 | 0.65 | 0.10 | 0.04 | 0.01 | 0.00 |
| 2 | prevent | 0.04 | 0.10 | 0.78 | 0.06 | 0.02 | 0.00 |
| 2 | monitor | 0.07 | 0.15 | 0.62 | 0.12 | 0.03 | 0.01 |
| 2 | treat_mild | 0.12 | 0.22 | 0.42 | 0.18 | 0.05 | 0.01 |
| 2 | wait | 0.04 | 0.10 | 0.50 | 0.25 | 0.08 | 0.03 |
| 2 | evacuate | 0.15 | 0.25 | 0.45 | 0.12 | 0.03 | 0.00 |
| 3 | prevent | 0.02 | 0.05 | 0.13 | 0.72 | 0.06 | 0.02 |
| 3 | monitor | 0.03 | 0.08 | 0.15 | 0.58 | 0.12 | 0.04 |
| 3 | treat_mild | 0.05 | 0.12 | 0.25 | 0.38 | 0.15 | 0.05 |
| 3 | wait | 0.02 | 0.04 | 0.12 | 0.48 | 0.24 | 0.10 |
| 3 | evacuate | 0.08 | 0.15 | 0.25 | 0.40 | 0.10 | 0.02 |
| 4 | prevent | 0.01 | 0.03 | 0.06 | 0.14 | 0.68 | 0.08 |
| 4 | monitor | 0.02 | 0.04 | 0.08 | 0.16 | 0.55 | 0.15 |
| 4 | treat_mild | 0.03 | 0.08 | 0.15 | 0.22 | 0.38 | 0.14 |
| 4 | wait | 0.01 | 0.02 | 0.05 | 0.14 | 0.45 | 0.33 |
| 4 | evacuate | 0.04 | 0.08 | 0.14 | 0.25 | 0.38 | 0.11 |
| 5 | prevent | 0.00 | 0.02 | 0.04 | 0.08 | 0.18 | 0.68 |
| 5 | monitor | 0.01 | 0.03 | 0.05 | 0.10 | 0.22 | 0.59 |
| 5 | treat_mild | 0.02 | 0.05 | 0.10 | 0.15 | 0.28 | 0.40 |
| 5 | wait | 0.00 | 0.01 | 0.03 | 0.08 | 0.23 | 0.65 |
| 5 | evacuate | 0.02 | 0.05 | 0.10 | 0.18 | 0.30 | 0.35 |

### Lower Transition Probabilities $\underline{\mathbf{p}}(s'|s,a)$

Computed as 0.68-0.78x the upper bounds: $\underline{p} = f_a \cdot \bar{p}$ where $f = [0.78, 0.72, 0.68, 0.70, 0.75]$.

---

## Solved Policies

After running the BWC dual-primal analysis, the optimal robust policies are:

| Model | State → Action |
|-------|----------------|
| A | mild → prevent, severe → treat |
| B | mild → prevent, moderate → monitor, bad → treat, worse → wait |
| C | mild → prevent, moderate → monitor, bad → treat_mild, worse → treat_mild, worst → wait, critical → evacuate |

All policies are **robust** — the same actions are optimal across both worst-case and best-case parameter realizations.

---

## Implementation

All model definitions are in a single canonical file:

- `src/toy_models.py` — Contains `ToyModel` dataclass and `MODEL_A`, `MODEL_B`, `MODEL_C` instances, plus `ALL_MODELS` list and `get_model(letter)` function.
