# Premovement Time Calculations

This page documents how premovement times are computed and applied in Web-Based-JuPedSim.

## Scope

- Audience: contributors maintaining simulation logic or user-facing docs.
- Outcome: understand exactly how a premovement delay is generated, stored, activated, and exported.
- Source of truth: implementation in backend/frontend code and closed issue [#2](https://github.com/PedestrianDynamics/Web-Based-Jupedsim-issues/issues/2).

## Prerequisites and assumptions

- At least one distribution area has premovement enabled (`use_premovement=true`).
- This page describes current `main` behavior in repository code paths listed below.
- Premovement delays are sampled for immediate spawn distributions; flow spawning behavior is listed in [Current behavior notes](#current-behavior-notes).

## Where premovement is configured

Premovement is configured per distribution area in the `Distribution Editor`:

- Toggle: `use_premovement`
- Distribution type: `gamma`, `lognormal`, `weibull`, `uniform`
- Parameters: `premovement_param_a`, `premovement_param_b`
- Optional seed: `premovement_seed`

Frontend defaults are defined in `frontend/src/utils/distributionParameters.js`.

## Distribution sampling formulas

Backend sampling is implemented in `backend/utils/premovement_distributions.py`.

For each agent $i$, a delay $t_i$ (seconds) is sampled as:

- Gamma: $$t_i \sim \Gamma(a, b)$$ (shape $a$, scale $b$)
- Lognormal: $$t_i \sim \rm{LogNormal}(a, b)$$ (normal-space $\mu=a$, $\sigma=b$)
- Weibull: $$t_i = a \cdot W_i,\; W_i \sim \rm{Weibull}(b)$$ (scale $a$, shape $b$)
- Uniform: $$t_i \sim U(a, b)$$

Default presets:

- `gamma`: `a=1.291`, `b=103.901`
- `lognormal`: `a=4.586`, `b=0.967`
- `weibull`: `a=139.285`, `b=1.195`
- `uniform`: `a=0.0`, `b=60.0`

If both custom parameters are not provided for a distribution, preset values are used.

## Mean value formulas shown in the UI

The `Distribution Editor` displays an `Expected Mean` preview (frontend-only calculation):

- Gamma: $\mathbb{E}[T] = a \cdot b$
- Lognormal: $\mathbb{E}[T] = \exp\left(a + \frac{b^2}{2}\right)$
- Weibull: $\mathbb{E}[T] = a \cdot \Gamma\left(1 + \frac{1}{b}\right)$
- Uniform: $\mathbb{E}[T] = \frac{a+b}{2}$

In the current UI code, the Weibull gamma function is approximated numerically.

## Initialization and storage

Premovement assignment is created during agent initialization in `backend/utils/simulation_init.py`:

1. Premovement times are sampled for agents in premovement-enabled immediate distributions.
2. Agents are inserted with initial speed `v0 = 0.0`.
3. The sampled original speed is stored as `desired_speed`.
4. Per-agent state is stored in `spawning_info["premovement_times"]` as:
   - `premovement_time`
   - `desired_speed`
   - `activated` (initially `False`)

Seed handling:

- If `premovement_seed` is set, it is used directly.
- Otherwise a derived seed is used (`seed + ... + 1000`, depending on initialization path).

## Runtime activation rule

Activation is handled in `backend/services/simulation_service.py`.

At each simulation step:

1. Read `current_time = simulation.elapsed_time()`.
2. For each not-yet-activated agent with premovement data, compare:
   - activate when `current_time >= premovement_time`.
3. On activation, restore the agent's movement speed from `desired_speed`.
4. Set `activated = True` so activation happens once.

This is a threshold rule, not a gradual ramp.

## Exported values

`backend/routes/simulation.py` includes premovement data in `agents.csv`:

- `premovement_time`: sampled per-agent delay from `premovement_times`
- `evacuation_time`: computed from final frame index as `last_frame * dt` with `dt=0.1`

`evacuation_time` is not adjusted by subtracting `premovement_time`.

## Example usage 

```
PRESETS = {
    "GammaDistribution, "params": {"a": 1.0, "b": 2.0}},      # mean=2s
    "GammaDistribution, "params": {"a": 2.0, "b": 3.0}},      # mean=6s
    "UniformDistribution, "params": {"a": 0.5, "b": 5.0}},  # 0.5-5s
    "UniformDistribution, "params": {"a": 5.0, "b": 15.0}}, # 5-15s
    "WeibullDistribution, "params": {"a": 2.0, "b": 2.0}},  # mean≈1.8s
    "WeibullDistribution, "params": {"a": 5.0, "b": 1.0}},  # mean=5s
    "LognormalDistribution, "params": {"a": 0.0, "b": 0.5}},  # median≈1.6s
    "LognormalDistribution, "params": {"a": 1.5, "b": 0.9}},  # median≈7s
}
```
<img width="5370" height="2954" alt="premovement" src="https://github.com/user-attachments/assets/6d1bee9e-f30d-4c84-92a0-1b39abb1b324" />

