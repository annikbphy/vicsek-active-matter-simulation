# 2D Vicsek Model — Active Matter Simulation

A from-scratch Python implementation of the **2D Vicsek Model** (1995) exploring collective motion, spontaneous symmetry breaking, and non-equilibrium phase transitions in self-propelled particle systems.

Built without black-box physics libraries to implement periodic boundary conditions, minimum image convention distance calculations, and vectorized angular averaging directly from first principles.

---

## Model & Equations

Each particle $i$ moves at a constant speed $v$ inside a 2D square box of size $L \times L$ with **periodic boundary conditions** (toroidal topology). At each discrete time step $\Delta t$, particle $i$ updates its heading $\theta_i$ to align with the average direction of all neighbors within an interaction radius $R$ (including itself), plus uniform angular noise $\eta$:

$$\theta_i(t + \Delta t) = \text{atan2}\left(\sum_{j \in R} \sin\theta_j(t),\; \sum_{j \in R} \cos\theta_j(t)\right) + \xi_i(t)$$

where $\xi_i(t) \in [-\eta/2,\; +\eta/2]$. Positions update via:

$$\mathbf{r}_i(t + \Delta t) = \left(\mathbf{r}_i(t) + v\,\Delta t\,(\cos\theta_i,\; \sin\theta_i)\right) \bmod L$$

### Order Parameter ($\Phi$)
Global flock alignment is measured using the normalized average velocity (Order Parameter $\Phi$):

$$\Phi(t) = \frac{1}{N} \left|\sum_{i=1}^{N} \hat{v}_i(t)\right| = \frac{1}{N}\sqrt{\left(\sum_{i=1}^{N} \cos\theta_i\right)^2 + \left(\sum_{i=1}^{N} \sin\theta_i\right)^2}$$

* $\Phi \approx 0$: Disordered (gas-like) phase
* $\Phi \approx 1$: Ordered (flocking) phase

---

## Simulation Parameters

| Parameter | Symbol | Value |
| :--- | :---: | :---: |
| Number of particles | $N$ | `100` |
| Box size | $L$ | `20` |
| Interaction radius | $R$ | `2.5` |
| Particle speed | $v$ | `0.5` |
| Time step | $\Delta t$ | `0.5` |
| Total steps | $T$ | `1000` |
| Noise sweep | $\eta$ | `0.0` to `6.0` |

---

## Results

### 1. Spontaneous Symmetry Breaking (Flock Snapshots)

| Initial State (Step 0 — Random) | Final State (Step 1000 — Aligned, $\eta = 0.2$) |
| :---: | :---: |
| ![Step 0 Random Flock](Random_State_Initial.png) | ![Step 1000 Aligned Flock](Aligned_state_after_500_steps.png) |

* Starting from uniformly random orientations ($\Phi \approx 0.22$), the particles interact locally and spontaneously break rotational symmetry, locking into a single cohesive flocking direction with no external bias.

### 2. Alignment Over Time ($\eta = 0.2$)
![Alignment Over Time](alignment_time_graph.png)
* Starting from random orientations ($\Phi \approx 0.22$), local clusters merge and spontaneously break symmetry over the first ~150–200 time steps, locking into a steady flocking plateau near $\Phi \approx 1.0$.

### 3. Phase Transition Curve ($\Phi$ vs. $\eta$)
![Phase Transition](phi_vs_eta_graph.png)
* **Ordered regime ($\eta = 0.0$–$2.0$):** High alignment ($\Phi \approx 1.0$ decaying smoothly as noise increases).
* **Critical transition ($\eta \approx 2.5$–$3.0$):** Sharp drop in order from $\Phi \approx 0.62$ down to $\Phi \approx 0.26$.
* **Disordered regime ($\eta = 4.0$–$6.0$):** Flattens near the expected finite-size random-walk floor of $\sim 1/\sqrt{N} = 1/\sqrt{100} = 0.10$.

---
