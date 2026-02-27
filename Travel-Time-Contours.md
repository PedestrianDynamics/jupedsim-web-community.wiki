# Travel Distance Contours in Web-Based-JuPedSim

This document explains how to use travel-based contours in simulation playback and how to interpret them for evacuation analysis.


<img width="903" height="714" alt="Screenshot 2026-02-27 at 06 40 56" src="https://github.com/user-attachments/assets/e409e3cd-cae8-4fb1-bb17-2b3bd2271713" />
## Scope and prerequisites

- This guide applies to the simulation contour controls in the current Web-Based-JuPedSim UI.
- The metrics discussed here are available through `Contour Overlay`.
- Interpretation assumes a completed simulation run when using `Travel Distance (Remaining)`.

## Metric definitions

For an agent $a$ with positions $(x_{a,k}, y_{a,k})$ sampled at frames $k = 0, \dots, t$:

$$
T_a(t)=\sum_{k=1}^{t}\sqrt{(x_{a,k}-x_{a,k-1})^2+(y_{a,k}-y_{a,k-1})^2}
$$

$T_a(t)$ is `Travel Distance (Total)` at frame $t$.

Let $t_f$ be the last frame where agent $a$ exists in the realized run:

$$
R_a(t)=\max\left(0,\;T_a(t_f)-T_a(t)\right)
$$

$R_a(t)$ is `Travel Distance (Remaining)` at frame $t$.

### Practical meaning

- `Travel Distance (Total)`: how much distance an agent has already walked up to the current frame.
- `Travel Distance (Remaining)`: how much distance that same agent will still walk before its final frame in this run.
- `Travel Distance (Remaining)` is post-processed and run-dependent. It is not a geometric shortest-path-to-exit field.

## What these contours help you diagnose

### 1. Detour and route inefficiency

Higher travel totals in specific regions can indicate:

- forced rerouting around congestion,
- poor exit distribution,
- geometry that introduces looping or backtracking,
- interaction-heavy weaving that increases path tortuosity.

### 2. Delay versus extra walking

Use travel metrics together with time and density signals:

- High travel + normal exit-time trend: longer route, limited delay.
- Normal travel + high exit-time trend: queueing or capacity issue.
- High travel + high exit-time trend: both detour and congestion effects.

### 3. Straggler localization

`Travel Distance (Remaining)` highlights where occupants with large future walking burden are located at each frame. This helps identify zones that clear late.




## Recommended analysis workflow

1. Enable `Contour Overlay` and start with `Travel Distance (Remaining)`.
2. Scrub through time and identify regions where remaining distance decreases slowly.
3. Switch to `Density` and compare the same timestamps.
4. Use occupant-level views to inspect whether outliers are waiting, rerouting, or both.
5. Compare before/after design or routing changes using the same scenario setup.

## Interpretation guardrails

- Do not treat `Travel Distance (Remaining)` as a static map distance.
- Treat contour values as a spatial visualization of per-agent scalars, not exact values at every point.
- For root cause analysis, pair travel contours with density and time-based outputs.
