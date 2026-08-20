# 3D Threat-Aware A* Path Planning for Low-Altitude Rotorcraft in IADS-Contested Theaters

A complete mathematical framework and trajectory optimization engine for low-altitude military rotorcraft operating in Anti-Access/Area-Denial (A2/AD) operational environments with Integrated Air Defense Systems (IADS).

---

## 📌 Project Overview

Traditional shortest-path algorithms minimize purely Euclidean distance, routing aircraft through lethal radar Line-of-Sight (LOS) visibility cones and Surface-to-Air Missile (SAM) envelopes. This project formulates a 5-module autonomous mission planner that exploits natural topographic shielding (Nap-of-the-Earth / NOE flight) to achieve maximum survivability.

---

## 🚀 Key Mathematical & Algorithmic Modules

### 1. Continuous-to-Discrete Topographic Digital Elevation Model (DEM)
- Mapped a $12\text{ km} \times 12\text{ km}$ operational airspace onto a $120 \times 120$ computational grid ($\Delta x = \Delta y = 100\text{ m}$).
- Synthesized terrain elevation $z_{\text{DEM}}(x, y)$ via multi-peak Gaussian ridge distributions combined with high-frequency deterministic roughness.

### 2. 3D Radar Line-of-Sight (LOS) Ray-Tracing
- Parameterized 3D ray vectors $r_t(s)$ from emitter antenna masts to the rotorcraft at constant clearance ($h_{\text{AGL}} = 40\text{ m}$).
- Evaluated continuous terrain elevation beneath rays via bilinear surface interpolation to identify terrain-masked radar shadow corridors ($V_t(\mathbf{n}) = 0$).

### 3. Composite Heterogeneous IADS Potential Field
- Formulated distance-squared threat intensity attenuation $\Phi(\mathbf{n})$ for mixed air defense networks (Early Warning Radars and SA-11 SAM batteries).

### 4. Energy-Penalized $A^*$ Graph Search
- Implemented an 8-connected discrete kinematic lattice $\mathcal{M}$ incorporating:
  - Horizontal step distances $d_{\text{step}}(\mathbf{n}, \mathbf{n}')$
  - Gravitational potential climb energy penalty ($w_{\text{climb}} = 0.05\text{ m}^{-1}$)
  - Terrain-masked threat field $\Phi(\mathbf{n}')$
- Admissible Euclidean heuristic guaranteeing deterministic global optimality.

### 5. $C^2$-Continuous Cubic $B$-Spline Trajectory Smoothing
- Smooths piecewise-linear waypoints into continuous curves $\mathbf{S}(u)$ using Cox-de Boor basis functions.
- Enforces curvature constraints $\kappa(u) \le \frac{g \tan \phi_{\max}}{V_{\text{cruise}}^2}$ respecting rotorcraft maximum bank-angle dynamics ($V_{\text{cruise}} = 65\text{ m/s}$).

---

## 📊 Benchmark Simulation Results (12 km x 12 km Alpine Theater)

| Performance Metric | Direct Geodesic Flight | Threat-Aware Masked Route | Operational Impact |
| :--- | :---: | :---: | :---: |
| **Straight-Line Distance** | $12.04\text{ km}$ | $12.04\text{ km}$ | Baseline |
| **Planned 3D Trajectory** | $12.04\text{ km}$ | $14.88\text{ km}$ | $+23.59\%$ Detour Overhead |
| **Estimated Flight Time** | $3.08\text{ min}$ | $3.82\text{ min}$ | $+44.4\text{ seconds}$ |
| **Cumulative Threat Exposure** | $78.40$ (Lethal) | **$4.12$ (Safe)** | **$-94.74\%$ Exposure Reduction** |
| **SAM Engagement Status** | Target Destroyed | **$100\%$ Mission Success** | **Complete Evasion** |
| **Algorithmic Execution Time** | $1.42\text{ ms}$ | **$38.65\text{ ms}$** | **Real-Time Capable** |

---

## 🛠️ Tools & Technologies
- **Language & Modeling:** MATLAB, Python
- **Algorithms:** $A^*$ Graph Search, Ray-Tracing LOS, Bilinear Interpolation, Cubic $B$-Splines, Potential Fields
- **Domain:** Guidance, Navigation, and Control (GNC), Path Planning, Avionics
