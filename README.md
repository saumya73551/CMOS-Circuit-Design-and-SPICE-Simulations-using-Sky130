# SKY130 CMOS Circuit Design Workshop: Day 1

**NMOS I-V characterization on the SkyWater SKY130 PDK using ngspice**

![PDK](https://img.shields.io/badge/PDK-SkyWater%20SKY130-blue)
![Simulator](https://img.shields.io/badge/Simulator-ngspice-green)
![Device](https://img.shields.io/badge/Device-nfet__01v8-orange)
![Corner](https://img.shields.io/badge/Corner-tt%20(27%C2%B0C)-lightgrey)

---

## Table of Contents
1. [Setup](#1-setup-clone-the-workshop-files)
2. [Model Library](#2-understanding-the-model-library)
3. [Model Parameters](#3-model-parameters-bsim4)
4. [Binning](#4-binning-parameters-change-with-w-and-l)
5. [Simulation](#5-simulation-id-vs-vds-of-an-nmos)
6. [Result](#6-result-id-vs-vds-curves)
7. [Deep Dive: Regions and Drain Current](#7-deep-dive-nmos-operating-regions-and-drain-current)
8. [Key Takeaways](#8-key-takeaways)

## Objective
Set up the SKY130 SPICE models, understand how the model library is organised, and simulate the **Id vs Vds** characteristics of an NMOS transistor at different gate voltages. Then explain which region each curve belongs to and how each parameter changes the drain current.

## Tools
| Tool | Purpose |
|---|---|
| ngspice | Circuit simulation |
| SKY130 PDK (`sky130_fd_pr`) | Device models |
| Git | Cloning the workshop files |
| Vim / Linux terminal | Editing netlists and running simulations |

---

## 1. Setup: Clone the Workshop Files
```bash
git clone https://github.com/kunalg123/sky130CircuitDesignWorkshop.git
cd sky130CircuitDesignWorkshop/design
ls
```
The `design/` folder holds the day-wise netlists and the `sky130_fd_pr` model folder (`cells/` and `models/`).

<img src="day1/cloing_command.png" width="800">

---

## 2. Understanding the Model Library
`models/sky130.lib.spice` is the single entry point to the PDK. Each **corner** is a `.lib` section that includes the matching NFET and PFET models, the mismatch models and `all.spice`.

| Corner | Meaning |
|---|---|
| `tt` | Typical NMOS, typical PMOS |
| `ff` | Fast NMOS, fast PMOS |
| `ss` | Slow NMOS, slow PMOS |
| `sf` / `fs` | Slow-fast / fast-slow |

Each device folder (for example `cells/nfet_01v8/`) contains one `.corner.spice` and one `.pm3.spice` file per corner, plus a mismatch file.

<img src="day1/common_library_file.png" width="800">

---

## 3. Model Parameters (BSIM4)
The `nfet_01v8` model is a **BSIM4** model (`level = 54`, `version = 4.5`).

- The `.subckt sky130_fd_pr__nfet_01v8 d g s b` wrapper takes `l`, `w`, `nf`, `mult` and the area/perimeter parameters.
- Process parameters include `toxm = 4.148e-9` and `epsrox = 3.9`.
- Threshold voltage: `vth0 = 0.519 + slope term / sqrt(L·W·mult)`.
- Mismatch variation uses `toxe`, `vth0` and `voff` slope parameters (Gaussian).

<img src="day1/model_parameter.png" width="800">

---

## 4. Binning: Parameters Change with W and L
The library has **63 geometry bins** (`binunit = 2`). Each bin has its own `*_diff` parameters (`vth0_diff`, `k2_diff`, `u0_diff`, `nfactor_diff`, ...), valid for one W/L range.
Example: **Bin 000** covers **W = 1.26 µm, L = 0.15 µm**.

The same device therefore behaves differently for different W and L, and ngspice picks the right bin automatically.

<img src="day1/W%26L_differnt_value.png" width="800">

---

## 5. Simulation: Id vs Vds of an NMOS
**Netlist:** `day1_nfet_idvds_L2_W5.spice`

```spice
.param temp=27
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2
R1  n1 in 55
Vdd vdd 0 1.8V
Vin in  0 1.8V

.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2
```

| Parameter | Value |
|---|---|
| Device | `sky130_fd_pr__nfet_01v8` |
| W / L | 5 µm / 2 µm (W/L = 2.5) |
| Corner / temperature | tt / 27 °C |
| Inner sweep (Vdd → drain, Vds) | 0 to 1.8 V, step 0.1 V |
| Outer sweep (Vin → gate, Vgs) | 0 to 1.8 V, step 0.2 V |
| Series gate resistor | 55 Ω |

<img src="day1/idvsvds_value_tt_case.png" width="800">

**Run:**
```bash
ngspice day1_nfet_idvds_L2_W5.spice
```

---

## 6. Result: Id vs Vds Characteristics

<img src="day1/IdvsVds_diffvalue_ofvgs.png" width="800">

**Run command**
```bash
ngspice day1_nfet_idvds_L2_W5.spice
```

**Setup:** `sky130_fd_pr__nfet_01v8`, W/L = 5 µm / 2 µm, tt corner, 27 °C. Vds is swept 0 to 1.8 V (X-axis) for each Vgs from 0 to 1.8 V in 0.2 V steps. Id is the Y-axis in µA. Ngspice plots `-vdd#branch` because the current flows out of the Vdd source, so the sign is flipped.

### How Id depends on Vds and Vgs

| Region | Condition | Drain current |
|---|---|---|
| Cutoff | Vgs < Vth | Id ≈ 0 |
| Triode | Vgs > Vth, Vds < Vgs − Vth | Id = μnCox·(W/L)·[(Vgs − Vth)·Vds − Vds²/2] |
| Saturation | Vgs > Vth, Vds ≥ Vgs − Vth | Id = ½·μnCox·(W/L)·(Vgs − Vth)²·(1 + λVds) |

- **Id vs Vds:** rises almost linearly at low Vds (triode), then flattens at Vds ≥ Vgs − Vth (saturation).
- **Id vs Vgs:** in saturation Id grows with the **square** of the overdrive (Vgs − Vth), so a small rise in Vgs gives a large rise in Id.
- **Id vs W/L:** Id ∝ W/L, so a wider or shorter device carries more current.

### Measured drain current in saturation (Vds = 1.8 V, read from plot)

| Vgs (V) | Overdrive Vgs − Vth (V) | Id (µA) | √Id | Region |
|---|---|---|---|---|
| 0 – 0.6 | ≤ 0.1 | ≈ 0 | – | Cutoff |
| 0.8 | 0.3 | ≈ 20 | 4.5 | Saturation |
| 1.0 | 0.5 | ≈ 60 | 7.7 | Saturation |
| 1.2 | 0.7 | ≈ 120 | 11.0 | Saturation |
| 1.4 | 0.9 | ≈ 195 | 14.0 | Saturation |
| 1.6 | 1.1 | ≈ 281 | 16.8 | Saturation |
| 1.8 | 1.3 | ≈ 380 | 19.5 | Saturation |

Vth ≈ 0.5 V is estimated from the plot. The 281 µA value comes from the ngspice cursor (Vds = 1.518 V), and the other currents are read by eye.

### Observations
1. **Square-law behaviour:** √Id increases almost linearly with Vgs (about 3 per 0.2 V step), which confirms Id ∝ (Vgs − Vth)². Extrapolating √Id to zero gives **Vth ≈ 0.5 V**.
2. **Drive strength:** raising Vgs from 1.0 V to 1.8 V increases Id from ≈ 60 µA to ≈ 380 µA, about **6×**, while Vgs rises only 1.8×.
3. **Saturation knee moves right:** the knee sits at Vds = Vgs − Vth, from about 0.3 V (Vgs = 0.8 V) to about 1.3 V (Vgs = 1.8 V).
4. **Flat output, high output resistance:** in saturation Id is almost independent of Vds. The slight upward slope is channel-length modulation (λ), small here because L = 2 µm.
5. **Cutoff:** for Vgs ≤ 0.6 V, Id ≈ 0 and the device is OFF.
6. **Slight deviation from the ideal square law:** the √Id step shrinks from about 3.3 to 2.7 at high Vgs, which indicates mobility degradation (a BSIM4 effect).
7. **Design use:** saturation suits amplifiers and current sources, triode suits switches, and cutoff is the digital OFF state.

## 8. Key Takeaways
1. One library file (`sky130.lib.spice`) selects the PVT corner with `.lib <corner>`.
2. SKY130 NMOS models are BSIM4 and are **binned by W and L**.
3. A DC double sweep (`.dc Vdd … Vin …`) gives the full family of Id-Vds curves in one run.
4. NMOS has three regions (cutoff, triode, saturation). Vgs − Vth sets where saturation begins, and Id ∝ (W/L)·(Vgs − Vth)² in saturation.

## Repository Structure
```
.
├── README.md
└── day1/
    ├── cloing_command.png
    ├── common_library_file.png
    ├── model_parameter.png
    ├── W&L_differnt_value.png
    ├── idvsvds_value_tt_case.png
    └── IdvsVds_diffvalue_ofvgs.png
```

## Reference
Workshop files: [kunalg123/sky130CircuitDesignWorkshop](https://github.com/kunalg123/sky130CircuitDesignWorkshop)

---
*Author: Saumya · M.Tech, NIT Rourkela*
