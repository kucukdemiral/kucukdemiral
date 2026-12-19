# İbrahim Beklan Küçükdemiral

**Professor of Control Engineering & Autonomous Systems · Founder, *Robotics for the Common Good* · [kucukdemiral.github.io](https://kucukdemiral.github.io)**

Building **delay-robust, data-driven, and formally verified control software** for legged robots, autonomous aerial vehicles, and safety-critical cyber-physical systems — combining `1 kHz` **MuJoCo** multi-contact physics, convex optimization (**CVXPY / OSQP / CasADi**), **Koopman & DeePC** learning, **Adaptive Conformal Safety Tubes**, and machine-checked **Lean 4** proofs.

---

## Featured Robotics & Control Simulations

| ANYmal C (`45 kg`) Extreme 3D Parkour (`0–150 ms` Delay) | Crazyflie 2.1+ MuJoCo Autonomy Dojo (Live LiDAR Mapping) |
| :---: | :---: |
| [![ANYmal C Parkour](https://raw.githubusercontent.com/kucukdemiral/koopman-conformal-robotics/main/assets/anymal_parkour_light.gif)](https://github.com/kucukdemiral/koopman-conformal-robotics) | [![Crazyflie Dojo](https://raw.githubusercontent.com/kucukdemiral/crazyflie-mujoco-dojo/main/assets/dojo_reality_vs_brain.gif)](https://github.com/kucukdemiral/crazyflie-mujoco-dojo) |

| Unitree Go2 Multi-Stage 3D Parkour (`1 kHz` MuJoCo) | Koopman-DeePC Autonomous 3D Warehouse Quadrotor |
| :---: | :---: |
| [![Unitree Go2 Parkour](https://raw.githubusercontent.com/kucukdemiral/koopman-conformal-robotics/main/assets/go2_parkour_light.gif)](https://github.com/kucukdemiral/koopman-conformal-robotics) | [![Warehouse DeePC](https://raw.githubusercontent.com/kucukdemiral/deepc-warehouse-robotics/main/assets/warehouse_demo.gif)](https://github.com/kucukdemiral/deepc-warehouse-robotics) |

| Endoscopic Robotic Surgery (`Blender 4.5` + `MuJoCo`, Adaptive-Lasso CBF-DeePC) | V2V CAV Platoon (LMI Dynamic Event-Triggered Tube MPC) |
| :---: | :---: |
| [![Surgical CBF-DeePC](https://raw.githubusercontent.com/kucukdemiral/surgical-cbf-deepc/main/media/surgical_blender_endoscopic.gif)](https://github.com/kucukdemiral/surgical-cbf-deepc) | [![V2V Platoon DET-RMPC](https://raw.githubusercontent.com/kucukdemiral/v2v-platoon-dynamic-et-mpc/main/media/v2v_platoon_highway_demo.gif)](https://github.com/kucukdemiral/v2v-platoon-dynamic-et-mpc) |

---

## Selected Open-Source Repositories

| Repository | Focus & Highlights | Stack |
| :--- | :--- | :--- |
| [**`haptic-teleop-dd-hinf`**](https://github.com/kucukdemiral/haptic-teleop-dd-hinf) | Identification-free **Data-Driven Constrained $\mathcal{H}_\infty$ Control** via Full-Block S-Procedure & Nested Invariant Ellipsoids (*ISA Transactions* 2023) for **Master–Slave Haptic Surgical Palpation** — **`-31.0%` tighter $\gamma$-gap** & `10/10` feasibility vs. Berberich et al. (`8/10`), `2.0×` tighter depth sync than model-based CT $\mathcal{H}_\infty$, and a **2-Act Blender 4.5 Side-by-Side Stress Showdown** (`0` saturation / `0` perforations / `5.4×` tumor detection vs. Classical LQR's `164` saturations & `12` tissue perforations peaking at `19.56 mm`) (`CVXPY/Clarabel/MOSEK` + `MuJoCo 3.5` + `Blender 4.5` 1080p HD video + `3` TikZ diagrams + `8` tests). | `Python` · `CVXPY` · `MuJoCo` · `Blender` · `TikZ` · `pytest` |
| [**`surgical-cbf-deepc`**](https://github.com/kucukdemiral/surgical-cbf-deepc) | Model-free **Adaptive-Lasso Online DeePC** & **Discrete-Time CBF-QP** safety filter for laparoscopic robotic surgery in compliant soft-to-fibrotic tissue with breathing/pulsing vessels (*ISA Transactions* 2026) — **`-11.3%` MSE** ($p = 5.42 \times 10^{-6}$, 50-seed Monte Carlo), **`7.9×` finer fibrotic precision** than mismatched NMPC, all 4 biopsy targets `B1–B4` within `< 0.85 mm`, **`0/112` vessel punctures** (`MuJoCo 3.5` + `Blender 4.5` + `3` TikZ diagrams + `7` tests). | `Python` · `OSQP` · `MuJoCo` · `Blender` · `TikZ` · `pytest` |
| [**`v2v-platoon-dynamic-et-mpc`**](https://github.com/kucukdemiral/v2v-platoon-dynamic-et-mpc) | LMI-Synthesized Dynamic Event-Triggered Robust Tube MPC for a heterogeneous 5-vehicle **V2V CAV Platoon** (*IJRNC* 2026) — `-62.2%` tighter LMI vs. LQR RPI set, `-85%–89%` OCP & V2V packet savings, `8.2×` OSQP speedup, zero collisions across hills, gusts & emergency braking (`3` TikZ diagrams, animated highway benchmark & `5` tests). | `Python` · `CVXPY` · `OSQP` · `TikZ` · `pytest` |
| [**`koopman-conformal-robotics`**](https://github.com/kucukdemiral/koopman-conformal-robotics) | Switched Koopman-Conformal Control & Online ACI across `1 kHz` MuJoCo **ANYmal C**, **Unitree Go2**, **Unitree G1 Humanoid**, and **Crazyflie 2.1** (`42×–427×` faster than OSQP MPC, `22` unit tests). | `Python` · `MuJoCo` · `CVXPY` · `OSQP` · `pytest` |
| [**`unitree-go2-srbd-qp-backflip`**](https://github.com/kucukdemiral/unitree-go2-srbd-qp-backflip) | Pure `1 kHz` MuJoCo 360° backflip on `15.2 kg` **Unitree Go2** via Finite-Horizon Centroidal SRBD-MPC, `250 Hz` OSQP Whole-Body Friction-Cone & Jacobian Torque-Limited QP, and Ballistic Inertia Modulation — `3/3` pass across nominal, slippery ($\mu=0.50$), and `+2 kg` payload (with TikZ diagrams & `4` tests). | `Python` · `MuJoCo` · `OSQP` · `TikZ` · `pytest` |
| [**`crazyflie-mujoco-dojo`**](https://github.com/kucukdemiral/crazyflie-mujoco-dojo) | Firmware-grounded Bitcraze Crazyflie 2.1+ SE(3) NMPC & `1 kHz` MuJoCo 3D autonomy dojo with 360° LiDAR mapping, dynamic crate drops, A\*/MPPI replanning, and live WebSocket viewer. | `Python` · `MuJoCo` · `CasADi` · `OSQP` · `pytest` |
| [**`deepc-warehouse-robotics`**](https://github.com/kucukdemiral/deepc-warehouse-robotics) | Blind-commissioning autonomous X500 quadrotor in an unmapped 3D warehouse using `10 Hz` 3D LiDAR, Lazy Theta\*, Koopman-DeePC, and fault-injection safe braking (`8` tests). | `Python` · `OSQP` · `SciPy` · `pytest` |
| [**`adaptive-ccm-mpc-lean4`**](https://github.com/kucukdemiral/adaptive-ccm-mpc-lean4) | Gaussian-Process Adaptive Contraction-Metric MPC for nonlinear quadrotors & 2D cascades paired with machine-checked **Lean 4** proofs. | `Python` · `CVXPY` · `Lean 4` |
| [**`wksl-koopman-lifting`**](https://github.com/kucukdemiral/wksl-koopman-lifting) | Weighted Koopman Subspace Lifting & Auto-Bilinear SQP-DeePC library with automatic kernel discovery, gradient/recovery tests, and **Lean 4** proofs. | `Python` · `OSQP` · `Lean 4` · `pytest` |
| [**`data-driven-delay-control`**](https://github.com/kucukdemiral/data-driven-delay-control) | Direct data-driven stability & $H_\infty$ SDP synthesis for continuous-time delay systems with automated eigenvalue audits and a 6-module **Lean 4** proof suite. | `Python` · `SDP/LMI` · `Lean 4` |
| [**`sensor-driven-deepc-pacman`**](https://github.com/kucukdemiral/sensor-driven-deepc-pacman) | Zero-RL raycast-sensor autonomous agent learning unknown coupled dynamics & color valences online from scratch via Safety-Filtered DeePC (`100%` clear rate across 10 arenas). | `Python` · `NumPy` · `SciPy` |
| [**`MPC_LectureNotesProject`**](https://github.com/kucukdemiral/MPC_LectureNotesProject) | Open-access graduate textbook: *Model Predictive Control: From Foundations to Advanced Topics* (CC BY-NC 4.0). | `LaTeX` · `Control Theory` |

---

## Core Tech Stack

`Python` · `MuJoCo` · `NumPy / SciPy` · `CVXPY` · `OSQP / Clarabel / CasADi` · `Lean 4` · `MATLAB / Simulink` · `Git` · `pytest`
