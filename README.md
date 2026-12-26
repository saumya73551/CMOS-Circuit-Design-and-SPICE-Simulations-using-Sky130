# ⚡ CMOS Circuit Design and SPICE Simulations using SKY130

**From a single NMOS to a full CMOS inverter, using open-source tools (ngspice + SkyWater SKY130 PDK).**

| | |
|---|---|
| **Author** | Saumya |
| **Simulator** | ngspice 44 |
| **Platform** | Ubuntu in Oracle VirtualBox |
| **PDK** | SkyWater SKY130 (130 nm) |
| **Workshop** | [kunalg123/sky130CircuitDesignWorkshop](https://github.com/kunalg123/sky130CircuitDesignWorkshop) |

## Overview

This repository documents a five-day SPICE workshop on the SkyWater SKY130 process. It starts with the physics of a single NMOS and builds up to the robustness of a complete CMOS inverter. Every day has two parts:

- **Theory** in this README, written in plain language with analogies, equations and the course slides.
- **Lab** in the day's own folder, with the netlists, commands, simulation plots and an analysis of the results.

## Contents

| Day | Topic | Key question | Theory | Lab |
|---|---|---|---|---|
| **Day 1** | NMOS theory and Id–Vds characteristics | How much current flows in an NMOS, and why? | [Theory](#day-1-nmos-theory-and-id-vds-characteristics) | [Day 1 Lab](day1/README.md) |
| **Day 2** | Short-channel effects and velocity saturation | What changes when the channel is short? | [Theory](#day-2-short-channel-effects-and-velocity-saturation) | [Day 2 Lab](day2/README.md) |
| **Day 3** | CMOS inverter: switching threshold and delay | When does the inverter flip, and how fast? | [Theory](#day-3-cmos-inverter-switching-threshold-and-delay) | [Day 3 Lab](DAY3/README.md) |
| **Day 4** | Noise margin of the CMOS inverter | How much noise can it tolerate? | [Theory](#day-4-noise-margin-of-the-cmos-inverter) | [Day 4 Lab](day4/README.md) |
| **Day 5** | Supply scaling and device variation | What if the supply or the silicon is not ideal? | [Theory](#day-5-supply-scaling-and-device-variation) | [Day 5 Lab](day_5/README.md) |

## Key Results at a Glance

| Day | Main result from the lab |
|---|---|
| **Day 1** | Long-channel NMOS (W/L = 2.5): about **380 µA** at Vgs = Vds = 1.8 V, with classic linear and saturation regions |
| **Day 2** | Short-channel NMOS (W/L = 2.6): about **197 µA** at the same bias, roughly half, with evenly spaced curves (velocity saturation) |
| **Day 3** | Inverter with Wp/Wn = 2.33 and a 50 fF load: **Vm ≈ 0.88 V**, rise delay **≈ 333 ps**, fall delay **≈ 284 ps** |
| **Day 4** | Inverter with Wp/Wn = 2.78: **NMH ≈ 0.76 V**, **NML ≈ 0.60 V**, undefined region about 0.19 V |
| **Day 5** | Supply 1.8 V down to 0.8 V: **Vm tracks Vdd/2** and switching energy falls to about **20%**. A mismatched PMOS/NMOS pair moved Vm to about **0.99 V** |

> **Note:** Values are read from the plots and cursor readouts of each lab, so treat them as approximate. See each lab README for how every number was obtained.

## Repository Structure

```text
.
├── README.md                          ← this file (theory for Days 1 to 5)
├── day1/
│   ├── README.md                      ← Day 1 lab
│   ├── labday1/                       ← lab screenshots
│   └── theoryday1_drain_voltage/      ← theory slides
├── day2/
│   ├── README.md
│   ├── labday2/
│   └── theoryday2_graph/
├── DAY3/
│   ├── README.md
│   ├── lab3/
│   └── theory_evaluting_cmos_roubustness3/
├── day4/
│   ├── README.md
│   ├── lab4/
│   └── theory_Noise_margin/
└── day_5/
    ├── README.md
    ├── lab5/
    ├── theoryday5power_scalling/
    ├── theoryday5_itching_variation/
    └── theoryday5_device variation/
```

## How to Reproduce

```bash
git clone https://github.com/kunalg123/sky130CircuitDesignWorkshop.git
cd sky130CircuitDesignWorkshop/design
ngspice <netlist>.spice
```

Run ngspice from the `design` folder, because the `.lib` path inside each netlist is relative. At the ngspice prompt, plot the result with the command given in each lab (for example `plot -vdd#branch` or `plot out vs in`).

| Day | Netlists in the `design` folder |
|---|---|
| Day 1 | `day1_nfet_idvds_L2_W5.spice` |
| Day 2 | `day2_nfet_idvds_L015_W039.spice`, `day2_nfet_idvgs_L015_W039.spice` |
| Day 3 | `day3_inv_vtc_Wp084_Wn036.spice`, `day3_inv_tran_Wp084_Wn036.spice` |
| Day 4 | `day4_inv_noisemargin_wp1_wn036.spice` |
| Day 5 | `day5_inv_supplyvariation_Wp1_Wn036.spice`, `day5_inv_devicevariation_wp7_wn042.spice` |

---

# Day 1 NMOS Theory and Id-Vds Characteristics

**Lab:** [Day 1 Lab](day1/README.md) · [↑ Back to contents](#contents)

## 1.1 The Big Picture

Every chip is built from transistors. Before manufacturing, engineers **simulate** them. Day 1 answers one question:

> **"If I apply voltages to an NMOS, how much current flows, and why?"**

We first understand the physics (threshold, linear, pinch-off, saturation), then confirm it by simulating the SKY130 NMOS in ngspice.

---

## 1.2 How SPICE Simulation Works

<table align="center">
  <tr>
    <td align="center"><img src="day1/theoryday1_drain_voltage/region.png" width="440" alt="SPICE setup"><br><sub>(a) SPICE setup</sub></td>
    <td align="center"><img src="day1/theoryday1_drain_voltage/Screenshot%202026-12-23%20172015.png" width="440" alt="Threshold voltage"><br><sub>(b) Threshold voltage</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 1: (a) SPICE setup, (b) threshold voltage and strong inversion</em></p>

SPICE needs **two ingredients** (Figure 1a):

| Ingredient | What it is | Example |
|---|---|---|
| **Netlist** | The circuit as text: components, connections, voltage sources | NMOS + gate resistor + two voltage sources |
| **Model parameters** | The transistor's physics, supplied by the foundry | `Vto`, `γ`, `Kn'`, `λ` (circled on the slide) |

SPICE combines both, solves the circuit, and produces the **Id–Vds curves**, one curve per Vgs value.

> **Analogy:** The netlist is the *recipe*. The model parameters are the *ingredient quality*. Same recipe with different ingredients gives a different dish.

The four circled parameters are exactly the ones this day's theory explains:

| Parameter | Role | Where it appears |
|---|---|---|
| **Vto** | Threshold voltage at zero body bias | Threshold voltage equation |
| **γ (gamma)** | Body-effect coefficient | Threshold voltage equation |
| **Kn' = µn·Cox** | Process transconductance | Current equations |
| **λ (lambda)** | Channel-length modulation | Saturation equation |

---

## 1.3 Threshold Voltage (Vt): When Does the NMOS Turn On?

*(See Figure 1b above.)*

1. **Vgs = 0, with source, drain and body at ground.** The n⁺ source and drain form p–n junctions (diodes) with the p-substrate. Both are at 0 V bias, so both are **off**. The source-to-drain resistance is **very high**.
2. **Apply a positive Vgs.** The gate pushes the positive holes in the p-substrate **away** from the surface and pulls electrons toward it.
3. **Keep increasing Vgs.** At one special voltage the surface flips from p-type to **n-type**. This is called **strong inversion**.
4. **That Vgs value is the threshold voltage, Vt.**
5. **Increase Vgs further.** The depletion layer width stops changing. Extra electrons come from the heavily doped n⁺ source and fill the region under the gate. A **continuous n-channel** now connects source to drain, and Vgs controls how conductive it is.

> **Analogy:** The substrate is a dry field and the gate is a rain cloud. Below Vt the soil stays dry. At Vt a thin continuous stream (the channel) forms between two lakes (source and drain). More Vgs makes the stream wider and deeper.

---

## 1.4 Body Effect: Why Vt Is Not a Fixed Number

<table align="center">
  <tr>
    <td align="center"><img src="day1/theoryday1_drain_voltage/Screenshot%202026-12-23%20172250.png" width="440" alt="Body effect"><br><sub>(a) Body effect</sub></td>
    <td align="center"><img src="day1/theoryday1_drain_voltage/VT%20eqn.png" width="440" alt="Threshold voltage equation"><br><sub>(b) Threshold voltage equation</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 2: (a) body effect (Vsb = 0 vs Vsb &gt; 0), (b) threshold voltage equation</em></p>

When the source is **not** at the same potential as the body (Vsb > 0), the threshold voltage **rises**:

| Case | Condition | Surface inverts at |
|---|---|---|
| Left in Figure 2a | Vsb = 0 | Vgs = **Vto** |
| Right in Figure 2a | Vsb = positive | Vgs = **Vto + V1** (higher) |

```text
Vt = Vto + γ ( √|−2Φf + Vsb| − √|−2Φf| )
```

| Symbol | Meaning |
|---|---|
| **Vto** | Threshold voltage at Vsb = 0. Set by the manufacturing process. |
| **γ** | Body-effect coefficient, `γ = √(2·q·NA·εsi) / Cox`. Unit: V^0.5 |
| **Φf** | Fermi potential, `Φf = −ΦT · ln(NA / ni)` |
| **εsi** | Relative permittivity of silicon (11.7) |
| **NA** | Substrate doping concentration |
| **Cox** | Gate oxide capacitance per unit area |
| **Vsb** | Source-to-body voltage |

> **Analogy:** The body is a heavy door spring. Raise the source above the body and the spring gets stiffer, so you must push the gate harder (higher Vgs) to open the door.

**Why it matters:** in stacked transistors (a NAND gate, for example) the upper NMOS has Vsb > 0, so it turns on later and conducts less.

---

## 1.5 Linear (Resistive) Operation and the Current Equation

<table align="center">
  <tr>
    <td align="center"><img src="day1/theoryday1_drain_voltage/vt2.png" width="440" alt="Resistive operation"><br><sub>(a) Resistive operation</sub></td>
    <td align="center"><img src="day1/theoryday1_drain_voltage/Screenshot%202026-12-23%20172741.png" width="440" alt="First order analysis"><br><sub>(b) First-order analysis</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 3: (a) resistive operation, (b) first-order analysis of drain current</em></p>

Once Vgs > Vt, how much charge is in the channel? Figure 3a uses **Vgs = 1 V, Vds = 0.05 V, Vt = 0.45 V**.

- The induced channel charge is proportional to **how far Vgs is above Vt**.
- At a point `x` along the channel the local voltage is `V(x)`, so the gate-to-channel voltage there is `Vgs − V(x)`.

```text
Qi(x) = −Cox · ( [Vgs − V(x)] − Vt )
```

Near the **source** (`V(x) = 0`) the channel is thick. Near the **drain** (`V(x) = Vds`) it is slightly thinner. With a **small Vds** the difference is tiny, so the channel is almost uniform and acts like a **resistor** whose resistance is set by Vgs.

**Deriving the current (Figure 3b) in plain words:**

1. **Charge per unit area:** `Qi(x) = −Cox ([Vgs − V(x)] − Vt)`
2. **Current = charge × velocity × width.** Velocity is `µn · dV/dx`, so `Id = µn · Cox · W · ([Vgs − V(x)] − Vt) · dV/dx`
3. **Rearrange:** `Id · dx = µn · Cox · W · ([Vgs − V(x)] − Vt) · dV`
4. **Integrate** along the length (0 to L) on the left and over voltage (0 to Vds) on the right:

```text
Id = µn · Cox · (W/L) · [ (Vgs − Vt)·Vds − Vds²/2 ]
```

Compact forms used on the slide:

```text
Id = kn' · (W/L) · [ (Vgs − Vt)·Vds − Vds²/2 ]     kn' = µn·Cox    (process transconductance)
Id = kn · [ (Vgs − Vt)·Vds − Vds²/2 ]              kn  = kn'·(W/L) (gain factor)
```

| Term | Meaning | Who controls it |
|---|---|---|
| **kn'** | How good the process is at making current | Foundry (fixed) |
| **W/L** | Shape of the transistor | **You, the designer** |
| **kn** | Total gain factor | Both |

> **Analogy:** A wider road (large W) and a shorter road (small L) carry more traffic (current) for the same push.

---

## 1.6 Pinch-Off and Saturation

<table align="center">
  <tr>
    <td align="center"><img src="day1/theoryday1_drain_voltage/pinchoff.png" width="440" alt="Pinch-off"><br><sub>(a) Pinch-off condition</sub></td>
    <td align="center"><img src="day1/theoryday1_drain_voltage/draincurrent.png" width="440" alt="Saturation drain current"><br><sub>(b) Saturation drain current</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 4: (a) pinch-off condition, (b) saturation drain current</em></p>

### Pinch-off (Figure 4a)

As Vds grows, the voltage at the drain end of the channel rises, so the gate-to-channel voltage there, `Vgs − Vds`, falls. When it reaches Vt, the channel at the drain end **vanishes**.

```text
Pinch-off condition:   Vgs − Vds ≤ Vt     (equivalently  Vds ≥ Vgs − Vt)
```

For **Vgs = 1 V, Vt = 0.45 V**:

| Vds (V) | Vgs − Vds (V) | Compared with Vt = 0.45 V | State |
|---|---|---|---|
| 0.05 to 0.45 | 0.95 to 0.55 | **>** | Channel exists everywhere (linear) |
| **0.55** | **0.45** | **=** | **Exactly at pinch-off** |
| 0.65 to 0.95 | 0.35 to 0.05 | **<** | Pinched off near the drain (saturation) |

So for this example `Vdsat = Vgs − Vt = 1 − 0.45 = 0.55 V`.

```text
 Linear (Vds small)           Pinch-off (Vds = Vgs − Vt)     Saturation (Vds large)

 Gate ═══════════             Gate ═══════════               Gate ═══════════
 n+│██████████│n+             n+│█████████▓▒░│n+             n+│███████▓▒░ · │n+
   uniform channel              channel thins to zero          pinch-off point moves
   from S to D                  at the drain edge              toward the source
```

### Saturation (Figure 4b)

Beyond pinch-off the current stops depending on Vds. Replacing Vds with **(Vgs − Vt)** in the linear equation gives:

```text
Id = kn · [ (Vgs − Vt)(Vgs − Vt) − (Vgs − Vt)²/2 ]
   = (kn / 2) · (Vgs − Vt)²                      ← no more function of Vds

Id = (kn' / 2) · (W/L) · (Vgs − Vt)²
```

**Why does Vds stop mattering?** Extra Vds is dropped across the tiny pinched-off gap at the drain, not across the channel. The channel still sees `Vgs − Vt`, so the current stays the same.

> **Analogy:** A river reaching a waterfall. Once the water goes over the edge, the flow depends on how wide the river is upstream (Vgs), not on how tall the waterfall is (Vds).

### Not perfectly flat: channel-length modulation (λ)

With more Vds the pinch-off point creeps toward the source and the effective channel becomes slightly shorter:

```text
Id = (kn'/2) · (W/L) · (Vgs − Vt)² · [ 1 + λ·Vds ]
```

A **longer L** gives a smaller λ and flatter curves. This is why Day 1 uses **L = 2 µm**.

---

## 1.7 All Regions at a Glance

| Region | Condition | Channel | Current | Behaves like |
|---|---|---|---|---|
| **Cutoff** | Vgs < Vt | None | About 0 | Open switch |
| **Linear** | Vgs > Vt and Vds < Vgs − Vt | Uniform | `kn[(Vgs−Vt)Vds − Vds²/2]` | Voltage-controlled **resistor** |
| **Pinch-off** | Vds = Vgs − Vt | Zero at the drain edge | Boundary (the knee) | Transition |
| **Saturation** | Vds > Vgs − Vt | Pinched | `(kn/2)(Vgs−Vt)²(1+λVds)` | Voltage-controlled **current source** |

**What the Id–Vds family should look like** (each curve is one Vgs):

```text
 Id ▲
    │              ┌─────────────  Vgs high  (high plateau)
    │          ┌───┘
    │       ┌──┘ ───────────────   Vgs medium
    │     ┌─┘
    │   ┌─┘     ─────────────────  Vgs low
    │ ┌─┘
    └─┴────────────────────────► Vds
      │ Linear │   Saturation
            knee at Vds = Vgs − Vt
```

---

## 1.8 Why This Matters (Design Impact)

| Behaviour | Impact |
|---|---|
| `Id ∝ (Vgs − Vt)²` in saturation | A small change in Vgs gives a large change in current. This is the origin of **amplifier gain**. |
| Flat Id in saturation | The NMOS works as a **current source** with high output resistance. |
| Resistor-like behaviour in linear | Used in **digital switches** and pass gates. |
| `Id ∝ W/L` | You **size** transistors for the current you need. |
| Body effect (Vsb > 0 raises Vt) | Stacked transistors turn on later and conduct less. |
| Longer L | Flatter curves, but lower current and a slower device. |

---

## 1.9 From Theory to SKY130 Model Files

| Theory symbol | In the SKY130 model |
|---|---|
| **Vto** | `vth0 ≈ 0.519` (base threshold voltage) |
| **Cox** | Set by gate oxide thickness `toxm = 4.148e-9` (about 4.1 nm) |
| **kn' · (W/L)** | Mobility and geometry: `u0`, `w`, `l` in the netlist |
| **Doping NA** | `ndep = 1.7e17` |

Other concepts you meet in the lab files:

- **Process corners:** `tt` (typical), `ff` (fast), `ss` (slow), `sf` and `fs` (mixed). One word in the netlist changes the whole process.
- **Subcircuit:** the NMOS is `.subckt sky130_fd_pr__nfet_01v8 d g s b`, wrapping a **BSIM4 (level 54)** model.
- **Binning:** one equation set cannot fit every transistor size, so SKY130 has **63 geometry bins** for this NMOS, each with small correction terms (`vth0_diff`, `u0_diff`, ...). ngspice picks the bin that matches your W and L.
- **Mismatch terms** (`vth0_slope/√(L·W)`): larger transistors match better because random variation averages out.

---

## 1.10 Day 1 Theory Summary

1. **Vt** is the Vgs at which the surface inverts and a channel forms. It rises with body bias (**body effect**).
2. **Linear:** `Id = kn[(Vgs−Vt)Vds − Vds²/2]`, so the NMOS acts as a resistor.
3. **Pinch-off** occurs at `Vds = Vgs − Vt`, and the channel vanishes at the drain edge.
4. **Saturation:** `Id = (kn/2)(Vgs−Vt)²(1+λVds)`, so the NMOS acts as a current source.
5. SPICE needs a **netlist** plus **model parameters** (Vto, γ, Kn', λ) to reproduce all of this.

### 👉 Now see it in action

**[Day 1 Lab: simulation, commands and results](day1/README.md)**

---

# Day 2 Short-Channel Effects and Velocity Saturation

**Lab:** [Day 2 Lab](day2/README.md) · [↑ Back to contents](#contents)

## 2.1 The Big Picture

On Day 1 we simulated a **long** transistor (L = 2 µm) and it followed the textbook square law, with nice flat curves. On Day 2 we shrink it to **L = 0.15 µm (150 nm)**, the smallest length in the model bins we saw on Day 1. Three questions drive this day:

1. Does a **short** transistor still follow the same square-law?
2. How do its **Id–Vds** and **Id–Vgs** graphs change?
3. Why does this matter for the **CMOS inverter** we build in later days?

---

## 2.2 Why These Curves Matter: the CMOS Inverter as Two Switches

<p align="center">
  <img src="day2/theoryday2_graph/cmos_1.png" width="760" alt="Figure 5: CMOS inverter and its switch model">
  <br><em>Figure 5: CMOS inverter (PMOS on top, NMOS at the bottom) and its switch model</em>
</p>

A CMOS inverter is one PMOS and one NMOS sharing the same input (Vin) and output (Vout), with a load capacitor **CL** at the output (Figure 5).

| Vin | Vout | Which transistor is ON | What happens |
|---|---|---|---|
| **Vdd** (high) | 0 | **NMOS** | `IdsN` discharges CL to ground through the NMOS resistance **Rn** |
| **0** (low) | Vdd | **PMOS** | `IdsP` charges CL from Vdd through the PMOS resistance **Rp** |

Slide notation: `G` = gate, `S` = source, `D` = drain, `Vgs` = gate-source voltage, `Vds` = drain-source voltage, and `P` / `N` mean PMOS / NMOS.

> **Analogy:** Two taps and a bucket. The bucket is the load capacitor CL. One tap fills it (PMOS), the other drains it (NMOS). How fast the output switches depends on **how much current each tap can deliver**.

Roughly, the time to charge or discharge is `t ≈ CL · ΔV / I`. More current means a faster inverter. That is why we study the **drain current of a single transistor** first.

---

## 2.3 Long Channel vs Short Channel

<p align="center">
  <img src="day2/theoryday2_graph/opern_mode.png" width="480" alt="Figure 6: Operation modes of long and short channel devices">
  <br><em>Figure 6: operation modes of long-channel and short-channel devices</em>
</p>

| Long channel (> 250 nm) | Short channel (< 250 nm) |
|---|---|
| Cutoff | Cutoff |
| Resistive (linear) | Resistive (linear) |
| *(nothing here)* | **Velocity saturation** |
| Saturation | Saturation |

Short-channel devices get an **extra operating mode: velocity saturation**. Our Day 1 device (L = 2000 nm) is long-channel. Our Day 2 device (L = 150 nm) is short-channel.

---

## 2.4 What Is Velocity Saturation?

Current is **how much charge** is in the channel times **how fast** it moves:

```text
Current  =  (charge in the channel)  ×  (speed of the electrons)  ×  (width)
```

- **Charge** is set by the gate: more `Vgs − Vt` means more electrons.
- **Speed** depends on the electric field along the channel, `E = Vds / L`.

**Long channel:** the same Vds is spread over a long distance, so the field is modest and electron speed grows with the field (`v = µ·E`).

**Short channel:** the same Vds is squeezed into a tiny distance, so the field is huge. For 1 V:

| Channel length | Field for Vds = 1 V |
|---|---|
| L = 2 µm | about 0.5 MV/m |
| L = 0.15 µm | about 6.7 MV/m (more than 13 times larger) |

At such fields the electrons hit a **speed limit**, roughly 10⁷ cm/s in silicon. Pushing harder no longer makes them faster. This is **velocity saturation**.

> **Analogy:** A highway with a speed limit. Pressing the accelerator harder (more field) does not make the cars go faster once they reach the limit. The traffic flow now depends only on **how many cars are on the road** (the charge, set by Vgs).

### What it changes

```text
Long channel (square law):       Id = (kn'/2) · (W/L) · (Vgs − Vt)²          → quadratic in Vgs
Velocity saturated (first order): Id ≈ W · Cox · vsat · (Vgs − Vt)            → linear in Vgs
```

Two surprises hide in the second equation:
1. `Id` grows **linearly** with Vgs, not quadratically.
2. `L` has almost **no effect** on the current, so shrinking L does not double the current the way the square law predicts.

The device also saturates **earlier**. The knee sits at a Vds smaller than `Vgs − Vt`, because the speed limit is reached before the channel pinches off.

```text
 Long channel (square law)           Short channel (velocity saturation)
 Id ▲                 ·              Id ▲                  ╱
    │               ·                   │                ╱
    │            ·                      │              ╱
    │         ·                         │            ╱
    │  · · ·                            │ · · ·  ╱
    └─────────────► Vgs                 └─────────────► Vgs
      curve bends upward                  straight line after Vt
```

### Long vs short channel at a glance

| Feature | Long channel (Day 1, L = 2 µm) | Short channel (Day 2, L = 0.15 µm) |
|---|---|---|
| `Id` vs `Vgs` | Quadratic, curve spacing grows | About linear, curve spacing roughly equal |
| Where the Id–Vds curve bends | At `Vds = Vgs − Vt` | Earlier, at a smaller Vds |
| Dependence on L | `Id ∝ 1/L` | Weak |
| Flatness after the knee | Very flat | Keeps rising slowly (higher output slope) |
| Current for the same W/L | Higher | Lower (about half in our data) |

> The slope after the knee is larger because short channels see stronger channel-length modulation (λ from Day 1) and other short-channel effects such as **DIBL**, where the drain voltage lowers the threshold.

---

## 2.5 Reading the Observation Slides

<table align="center">
  <tr>
    <td align="center"><img src="day2/theoryday2_graph/obser_1.png" width="440" alt="Observation 1"><br><sub>(a) Observation 1</sub></td>
    <td align="center"><img src="day2/theoryday2_graph/observ_2.png" width="440" alt="Observation 2"><br><sub>(b) Observation 2</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 7: Id–Vds of a larger device (W = 1.8 µ, L = 1.2 µ) and a smaller device (W = 0.375 µ, L = 0.25 µ)</em></p>

The slide compares two devices (`u` means µm):

| | Device 1 | Device 2 |
|---|---|---|
| W / L | 1.8 µm / 1.2 µm | 0.375 µm / 0.25 µm |
| **W/L ratio** | **1.5** | **1.5** |
| Peak current (slide) | about **410 µA** | about **210 µA** |

The slide writes "um" for the peak currents, but the plot axis is µA.

**Key insight:** both devices have the **same W/L = 1.5**. The square law depends on W/L, so it would predict similar behaviour. Instead the smaller device delivers **about half the current**. The slide's explanation is that velocity saturation makes the short device saturate early.

**Curve spacing (read from the slide, approximate):**

| Device | Current levels at the right edge (µA) | Gaps between curves | Meaning |
|---|---|---|---|
| Larger (L = 1.2 µ) | about 0, 50, 140, 270, 410 | about 50, 90, 130, 140 (**growing**) | Quadratic, square law |
| Smaller (L = 0.25 µ) | about 3, 47, 100, 155, 205 | about 45 to 55 (**roughly equal**) | Linear, velocity saturation |

---

## 2.6 Two Simulations: Id–Vds and Id–Vgs

| | Id–Vds (output curves) | Id–Vgs (transfer curve) |
|---|---|---|
| **Sweep** | Vds, with Vgs stepped | Vgs |
| **Hold fixed** | Each curve has its own Vgs | Vds (here 1.8 V, in saturation) |
| **Shows** | Regions, knee, flatness | Threshold, shape of the law, slope |
| **Netlist change** | `.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2` | `.dc Vin 0 1.8 0.1` |

The slope of the Id–Vgs curve is the **transconductance**, `gm = ΔId / ΔVgs`, the current gained per extra volt on the gate.

- **Long channel:** the curve bends upward, so `gm` grows as Vgs increases.
- **Short channel (velocity saturated):** the curve is almost straight, so `gm` stays about constant.

---

## 2.7 Why This Matters (Design Impact)

| Behaviour | Impact |
|---|---|
| Id is about linear in Vgs | You cannot predict short-channel current from the Day 1 square law. Simulate it. |
| Current depends weakly on L | Making L smaller does not double the current, but it still costs leakage and output flatness. |
| Early saturation | The transistor enters its constant-current region at lower Vds, which affects voltage headroom. |
| Curves slope after the knee | Short devices make weaker current sources than long ones. |
| Inverter speed (`t ≈ CL·ΔV/I`) | Drive current decides delay, so these curves feed straight into the inverter work of Days 3 to 5. |
| `vsat_diff_0` in the Day 1 bin file | That is the model's velocity-saturation parameter. This is where the effect lives in the SKY130 model. |

---

## 2.8 Day 2 Theory Summary

1. A CMOS inverter is a PMOS and an NMOS acting as switches that charge and discharge CL. Drive current sets speed.
2. Short-channel devices (L below about 250 nm) have a fourth mode: **velocity saturation**.
3. Electron speed hits a limit, so `Id ≈ W·Cox·vsat·(Vgs − Vt)`, which is **linear** in Vgs.
4. The device saturates **earlier**, and two devices with the **same W/L** can deliver very different currents.
5. Id–Vds shows the regions and the knee. Id–Vgs shows the threshold and the slope (`gm`).

### 👉 Now see it in action

**[Day 2 Lab: Id–Vds and Id–Vgs of a short-channel NMOS](day2/README.md)**

---

# Day 3 CMOS Inverter Switching Threshold and Delay

**Lab:** [Day 3 Lab](DAY3/README.md) · [↑ Back to contents](#contents)

## 3.1 The Big Picture

Days 1 and 2 studied one transistor at a time. Day 3 joins a **PMOS and an NMOS into a CMOS inverter** and asks two "robustness" questions:

1. **Static:** at what input voltage does the output flip? (the voltage transfer characteristic, VTC, and the switching threshold **Vm**)
2. **Dynamic:** how fast does the output follow the input? (**rise delay** and **fall delay**)

One design knob controls both answers: the width ratio **Wp/Wn**.

**Why the PMOS needs to be wider.** Holes move slower than electrons, so a PMOS is a weaker switch than an NMOS of the same size. The clock-buffer slide quotes **Ron(PMOS) ≈ 2.5 × Ron(NMOS)**, for example 100 kΩ vs 40 kΩ in a 0.25 µm technology at 1 V.

> **Analogy:** A tug-of-war. The PMOS pulls the output up to Vdd, and the NMOS pulls it down to ground. If one team is weaker, the knot slides toward the stronger team. You fix that by giving the weaker team more people (more width).

---

## 3.2 The Voltage Transfer Characteristic (VTC)

<p align="center">
  <img src="DAY3/theory_evaluting_cmos_roubustness3/behavior_cmos_switching.png" width="600" alt="Figure 8: Inverter VTC with the operating region of each transistor">
  <br><em>Figure 8: inverter VTC with the operating region of each transistor</em>
</p>

The VTC plots **Vout against Vin** while Vin slowly sweeps from 0 to Vdd. Figure 8 marks five points, and each transistor changes region along the way:

| Vin | PMOS | NMOS | Vout |
|---|---|---|---|
| Low (about 0) | linear (ON) | off | about Vdd |
| A little higher | linear | saturation | still high, starts to drop |
| **Middle (near Vm)** | **saturation** | **saturation** | **falls very steeply** |
| Higher | saturation | linear | low, flattening out |
| High (about Vdd) | off | linear | about 0 |

**Why the middle is so steep.** Near Vm both transistors act as current sources, so a tiny change in Vin makes a big change in Vout. That large gain is what gives a digital inverter a sharp, clean switching edge.

> **Analogy:** A seesaw balanced exactly in the middle. A tiny push tips it all the way to one side.

---

## 3.3 Switching Threshold Vm

<table align="center">
  <tr>
    <td align="center"><img src="DAY3/theory_evaluting_cmos_roubustness3/switchin_calulation_1.png" width="440" alt="Vm derivation"><br><sub>(a) Vm derivation</sub></td>
    <td align="center"><img src="DAY3/theory_evaluting_cmos_roubustness3/switching_calculation_2.png" width="440" alt="Vm and sizing equation"><br><sub>(b) Vm and the sizing equation</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 9: (a) deriving Vm from the current balance, (b) Vm formula and the Wp/Wn sizing equation</em></p>

**Definition:** **Vm is the input voltage at which Vin = Vout.**

**Derivation in plain steps:**

1. At Vm the input and output voltages are equal. For the NMOS that means `Vgs = Vds` (the box on the slide), so the NMOS is in **saturation**. The same holds for the PMOS.
2. The output node holds steady, so the current the PMOS pushes in equals the current the NMOS pulls out: **`IdsP = − IdsN`**, or `IdsP + IdsN = 0`.
3. Insert the short-channel current expressions from Day 2 (written with `Vdsat`) and solve for Vm.

```text
Vm = R · Vdd / (1 + R)

R = (Kp · Vdsatp) / (Kn · Vdsatn) = [ (Wp/Lp) · Kp' · Vdsatp ] / [ (Wn/Ln) · Kn' · Vdsatn ]
```

| R | Vm | Meaning |
|---|---|---|
| R = 1 | **Vdd/2** | PMOS and NMOS perfectly balanced |
| R < 1 (PMOS weaker, e.g. Wp = Wn) | below Vdd/2 | NMOS wins, curve shifts **left** |
| R > 1 (PMOS wider) | above Vdd/2 | PMOS wins, curve shifts **right** |

Figure 9b also gives the **sizing equation**, so you can pick a target Vm and solve for the width ratio (written with the slide's sign convention):

```text
(Wp/Lp) / (Wn/Ln)  =  Kn' · Vdsatn · ( [Vm − Vt] − Vdsatn/2 )  /  Kp' · Vdsatp · ( [−Vm + Vdd + Vt] + Vdsatp/2 )
```

> **Analogy:** The knot on the tug-of-war rope sits in the middle only if both teams are equally strong. A wider PMOS is a bigger team, so the knot (Vm) moves toward Vdd.

### Two cases from the course (SPICE deck: 0.25 µm model, Vdd = 2.5 V, Cload = 10 fF)

<table align="center">
  <tr>
    <td align="center"><img src="DAY3/theory_evaluting_cmos_roubustness3/Screenshot%202026-12-21%20154054.png" width="440" alt="SPICE deck"><br><sub>(a) SPICE deck</sub></td>
    <td align="center"><img src="DAY3/theory_evaluting_cmos_roubustness3/cmos_switching%20analysis.png" width="440" alt="Two VTCs with Vm marked"><br><sub>(b) Two VTCs, Vm marked</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 10: (a) SPICE deck of the inverter, (b) VTC for equal widths vs a wider PMOS</em></p>

| | Case A | Case B |
|---|---|---|
| Wn / Ln | 0.375 µ / 0.25 µ = 1.5 | 0.375 µ / 0.25 µ = 1.5 |
| Wp / Lp | 0.375 µ / 0.25 µ = 1.5 (**Wp = Wn**) | 0.9375 µ / 0.25 µ = **3.75** (2.5 × Wn/Ln) |
| **Vm** | **about 0.98 V** | **about 1.2 V** |
| Ideal Vdd/2 | 1.25 V | 1.25 V |

Widening the PMOS moves Vm from 0.98 V to 1.2 V, very close to the ideal 1.25 V.

> **Note:** One slide title writes "Wp/Lp = 2.5". The actual ratio for Wp = 0.9375 µ is 3.75, which is **2.5 times** Wn/Ln.

---

## 3.4 Rise Delay and Fall Delay

**Definition:** delay is measured between the **50% points**: the time from Vin crossing Vdd/2 to Vout crossing Vdd/2.

| | When it happens | Who does the work |
|---|---|---|
| **Rise delay** | Output goes low to high | PMOS charges CL through Rp |
| **Fall delay** | Output goes high to low | NMOS discharges CL through Rn |

A simple RC model gives `delay ≈ 0.69 · R · CL`, so with Rp ≈ 2.5 Rn and equal widths the rise is much slower than the fall.

<table align="center">
  <tr>
    <td align="center"><img src="DAY3/theory_evaluting_cmos_roubustness3/Rise_delay.png" width="440" alt="Rise delay calculation"><br><sub>(a) Rise delay</sub></td>
    <td align="center"><img src="DAY3/theory_evaluting_cmos_roubustness3/fall_delay.png" width="440" alt="Fall delay calculation"><br><sub>(b) Fall delay</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 11: measuring the delays from the cursor readouts (Wp = Wn, Vdd = 2.5 V, 50% level = 1.25 V)</em></p>

| | Input crosses 1.25 V | Output crosses 1.25 V | Delay |
|---|---|---|---|
| **Rise** (Figure 11a) | 1.01446 ns | 1.16277 ns | 0.14831 ns, about **148 ps** |
| **Fall** (Figure 11b) | 2.00486 ns | 2.07653 ns | 0.07167 ns, about **71.7 ps** |

With Wp = Wn the rise is about **2 times slower** than the fall. That matches the 2.5 times resistance gap quoted above.

### What happens when the PMOS is widened

<p align="center">
  <img src="DAY3/theory_evaluting_cmos_roubustness3/all_values_of_rise_and_fall.png" width="600" alt="Figure 12: rise delay, fall delay and Vm for different Wp/Lp">
  <br><em>Figure 12: rise delay, fall delay and Vm as Wp/Lp grows</em>
</p>

| Wp/Lp | Rise delay | Fall delay | Rise / Fall | Vm |
|---|---|---|---|---|
| 1 × Wn/Ln | 148 ps | 71 ps | 2.08 | 0.99 V |
| **2 × Wn/Ln** | **80 ps** | **76 ps** | **1.05** | **1.2 V** |
| 3 × Wn/Ln | 57 ps | 80 ps | 0.71 | 1.25 V |
| 4 × Wn/Ln | 45 ps | 84 ps | 0.54 | 1.35 V |
| 5 × Wn/Ln | 37 ps | 88 ps | 0.42 | 1.4 V |

- **Rise delay falls** from 148 ps to 37 ps, about 4 times faster, because a bigger PMOS has a lower resistance.
- **Fall delay creeps up** from 71 ps to 88 ps. A wider PMOS adds more of its own drain capacitance to the output node and keeps fighting the NMOS for longer.
- **Vm climbs** from 0.99 V toward 1.4 V, as the Vm formula predicts.
- **At about 2 ×, rise and fall are nearly equal** (80 vs 76 ps), the "typical characteristics for a clock inverter/buffer" on the slide.

**The trade-off:** a wider PMOS costs area, input capacitance (the previous stage gets slower) and power. You widen it only as far as you need.

---

## 3.5 Why Equal Rise and Fall Matters: a Taste of Clock Trees

<table align="center">
  <tr>
    <td align="center"><img src="DAY3/theory_evaluting_cmos_roubustness3/cts.png" width="440" alt="H-tree clock distribution"><br><sub>(a) H-tree clock distribution</sub></td>
    <td align="center"><img src="DAY3/theory_evaluting_cmos_roubustness3/data_path.png" width="440" alt="Setup analysis"><br><sub>(b) Setup analysis</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 13: (a) clock buffers spread the clock across the chip, (b) buffer delays enter the setup check</em></p>

**Clock buffers (Figure 13a).** The clock reaches every flip-flop through a tree of buffers, and each buffer is two inverters. The slide sizes the clock buffer so the **PMOS resistance is about the same as the NMOS resistance**. Then the high-to-low delay and the low-to-high delay are both D1, and the clock pulse keeps its width as it travels through many stages. With unbalanced inverters the pulse would shrink or stretch at every stage.

**Setup check (Figure 13b).** Data leaves the launch flop, crosses the logic cloud and must reach the capture flop before the next clock edge:

```text
Data arrival   = Θ + Δ1                         (Θ: logic delay, Δ1: clock delay to the launch flop)
Data required  = (T + Δ2 + 3x) − S − SU         (T: clock period, Δ2: clock delay to the capture flop,
                                                  3x: three extra buffers of delay x, S and SU: margins)
Slack          = Data required − Data arrival   (must be ≥ 0)
```

The slide uses T = 1 ns (1 GHz), and the yellow buffers in the capture clock path add delay on purpose, which increases the data required time.

**The connection to this lab:** inverter delay becomes buffer delay, buffer delay becomes the clock arrival times Δ1 and Δ2, and those decide the slack. That is why we measure rise and fall delay so carefully.

---

## 3.6 Why This Matters (Design Impact)

| Behaviour | Impact |
|---|---|
| High gain near Vm | Sharp switching edge and good noise margins |
| Vm = R·Vdd/(1+R) | You can **tune** the switching point with Wp/Wn |
| Rp ≈ 2.5 Rn | PMOS must be about 2 to 2.5 times wider for balanced delays |
| Rise and fall delay unequal | Clock pulse width distorts, hurting timing |
| Wider PMOS | Faster rise, but more area, power and input load |
| Delay ≈ 0.69·R·CL | Delay grows with load, so check the load capacitance |

---

## 3.7 Day 3 Theory Summary

1. A CMOS inverter's **VTC** has five zones, and both transistors are saturated near the steep middle.
2. **Vm** is where Vin = Vout, and it follows `Vm = R·Vdd/(1+R)`.
3. A **wider PMOS** raises R and moves Vm up, toward Vdd/2.
4. **Rise delay** (PMOS) and **fall delay** (NMOS) are measured at the 50% points. With Wp = Wn the rise is about 2 times slower.
5. At about **2 × Wn/Ln** the delays match, which is what clock buffers need.

### 👉 Now see it in action

**[Day 3 Lab: VTC and transient simulation of an SKY130 inverter](DAY3/README.md)**

---

# Day 4 Noise Margin of the CMOS Inverter

**Lab:** [Day 4 Lab](day4/README.md) · [↑ Back to contents](#contents)

## 4.1 The Big Picture

Day 3 asked **when** the inverter flips (Vm) and **how fast** (delay). Day 4 asks a third robustness question:

> **"How much electrical noise can a logic signal pick up before the inverter misreads it?"**

That safety buffer is the **noise margin**. Real wires pick up noise from neighbouring wires (crosstalk), from the supply and ground lines, and from coupling. A good inverter must still read a "1" as 1 and a "0" as 0 despite it.

> **Analogy:** Two people talk in a room with background chatter. As long as the chatter is quieter than the gap between a clear "yes" and a clear "no", you never confuse the two. The noise margin is the size of that gap.

---

## 4.2 Ideal vs Real Inverter

<table align="center">
  <tr>
    <td align="center"><img src="day4/theory_Noise_margin/Screenshot%202026-12-21%20182859.png" width="440" alt="Ideal vs finite slope inverter"><br><sub>(a) Ideal (infinite slope) vs finite slope</sub></td>
    <td align="center"><img src="day4/theory_Noise_margin/Screenshot%202026-12-21%20182917.png" width="440" alt="Actual inverter characteristic with slope = -1 points"><br><sub>(b) Actual characteristic, slope = −1 points</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 14: (a) ideal vs real inverter, (b) the two points where the slope is −1</em></p>

| | Ideal inverter | Real inverter |
|---|---|---|
| Transition at Vdd/2 | A perfect vertical step (infinite slope) | A smooth curve with a **finite slope** |
| Output levels | Exactly Vdd and 0 | Slightly short of the rails: **VOH** and **VOL** |
| Noise margin | Vdd/2 on each side | Smaller, because of the sloped transition |

**VOL** is the *output low voltage*: any output between 0 and VOL is treated as logic 0.

---

## 4.3 The Four Key Voltages: VIL, VIH, VOH, VOL

The real VTC is a curve, so we need a rule for where "logic 0" ends and "logic 1" begins. The rule is the **unity-gain points**, where the slope of the VTC is **−1** (Figure 14b).

**Why slope = −1?** The slope is the gain, `ΔVout / ΔVin`.

- **|Gain| < 1:** noise at the input comes out **smaller**. The signal is safe.
- **|Gain| > 1:** noise at the input comes out **bigger**. The signal is unreliable.

The two points where |gain| = 1 therefore mark the edges of the reliable regions.

| Symbol | Name | How to read it on the VTC |
|---|---|---|
| **VIL** | Highest input still read as logic 0 | Input at the **first** slope = −1 point |
| **VIH** | Lowest input still read as logic 1 | Input at the **second** slope = −1 point |
| **VOH** | Output high voltage | Output value at **Vin = VIL** |
| **VOL** | Output low voltage | Output value at **Vin = VIH** |

All four are voltages, so they stack on one scale: **VOL < VIL < VIH < VOH**, with Vm sitting between VIL and VIH.

---

## 4.4 Noise Margins NMH and NML

<table align="center">
  <tr>
    <td align="center"><img src="day4/theory_Noise_margin/Screenshot%202026-12-21%20182943.png" width="440" alt="Noise margin definitions"><br><sub>(a) NMH, NML and the undefined region</sub></td>
    <td align="center"><img src="day4/theory_Noise_margin/Screenshot%202026-12-21%20182950.png" width="440" alt="Noise margin summary"><br><sub>(b) Noise bumps at different levels</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 15: (a) the voltage levels and noise margins, (b) what a noise bump does at each level</em></p>

```text
NMH = VOH − VIH      (noise margin for a HIGH signal)
NML = VIL − VOL      (noise margin for a LOW signal)
```

| Region (Figure 15a) | Meaning |
|---|---|
| **VOH down to VIH** (NMH) | Valid logic **1**, and NMH is the buffer above VIH |
| **VIH down to VIL** | **Undefined region.** Any signal here gives an indefinite logic level |
| **VIL down to VOL** (NML) | Valid logic **0**, and NML is the buffer below VIL |

**What a noise bump does (Figure 15b):**

| Bump height lies between | Result |
|---|---|
| VOL and VIL | Still read as logic **0** |
| VIL and VIH | Output logic **undefined** |
| VIH and VOH | Still read as logic **1** |

So a signal is a safe 0 or 1 only if it stays inside the **NML** or **NMH** range.

> **Analogy:** A car driving in a lane. NML and NMH are the gaps between the car and the lane markings. A bump in the road (noise) smaller than the gap keeps you in the lane. A bigger bump pushes you into the undefined area between lanes.

---

## 4.5 Digital Design vs Analog Design

<table align="center">
  <tr>
    <td align="center"><img src="day4/theory_Noise_margin/Screenshot%202026-12-21%20182718.png" width="440" alt="Digital design region of the VTC"><br><sub>(a) Digital design</sub></td>
    <td align="center"><img src="day4/theory_Noise_margin/Screenshot%202026-12-21%20182729.png" width="440" alt="Analog design region of the VTC"><br><sub>(b) Analog design</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 16: (a) digital circuits use the flat ends of the VTC, (b) analog circuits use the steep middle</em></p>

| | Digital design | Analog design |
|---|---|---|
| Where it operates | The **flat ends**: output parked near Vdd (logic 1) or near 0 (logic 0) | The **steep middle** of the VTC |
| Why | Flat ends give stable levels and big noise margins | The steep part has **high gain**, which is what an amplifier needs |
| Transition | Crossed quickly, only while switching | Biased there on purpose |

---

## 4.6 Effect of Wp/Wn on the Noise Margins

<p align="center">
  <img src="day4/theory_Noise_margin/Screenshot%202026-12-21%20182647.png" width="600" alt="Figure 17: NMH, NML and Vm versus Wp/Lp">
  <br><em>Figure 17: NMH, NML and Vm as Wp/Lp grows (course data)</em>
</p>

| Wp/Lp | NMH | NML | Vm |
|---|---|---|---|
| 1 × Wn/Ln | 0.30 V | 0.30 V | 0.99 V |
| **2 × Wn/Ln** | **0.35 V** | **0.30 V** | **1.2 V** |
| 3 × Wn/Ln | 0.40 V | 0.30 V | 1.25 V |
| 4 × Wn/Ln | 0.42 V | 0.27 V | 1.35 V |
| 5 × Wn/Ln | 0.42 V | 0.27 V | 1.4 V |

- As the PMOS gets wider, **Vm climbs** (0.99 V to 1.4 V), as Day 3 predicted.
- **NMH rises** from 0.30 V to 0.42 V, while **NML dips slightly** from 0.30 V to 0.27 V. So the two margins trade against each other.
- At **2 ×**, the size that gave balanced delays on Day 3, both margins are at least 0.30 V.

> **Note:** These numbers come from a 0.25 µm technology at Vdd = 2.5 V, and the course reads the levels from its own plots. Compare the **trend**, not the absolute values, with the SKY130 lab.

---

## 4.7 Why This Matters (Design Impact)

| Behaviour | Impact |
|---|---|
| Large NMH and NML | The circuit tolerates crosstalk and supply bounce |
| Sharp VTC (high gain in the middle) | Narrow undefined region, so cleaner logic levels |
| Wider PMOS | Shifts Vm and trades NMH against NML |
| Lower supply voltage | Every margin shrinks, so low-voltage design is harder |
| Digital stays at the flat ends | Logic levels stay stable, noise does not accumulate |

---

## 4.8 Day 4 Theory Summary

1. A real inverter has a finite-slope VTC, so logic levels need a clear rule.
2. **VIL** and **VIH** are the points where the VTC slope is **−1**. **VOH** and **VOL** are the outputs at those points.
3. `NMH = VOH − VIH` and `NML = VIL − VOL`. Between VIL and VIH lies the **undefined region**.
4. Noise that keeps a signal inside NMH or NML cannot flip the logic value.
5. Digital design uses the **flat ends** of the VTC. Analog design uses the **steep middle**.
6. Widening the PMOS moves Vm up and trades NMH against NML.

### 👉 Now see it in action

**[Day 4 Lab: noise margin of an SKY130 inverter](day4/README.md)**

---

# Day 5 Supply Scaling and Device Variation

**Lab:** [Day 5 Lab](day_5/README.md) · [↑ Back to contents](#contents)

## 5.1 The Big Picture

Days 3 and 4 tested the inverter at one supply voltage, built from perfect, matched transistors. Day 5 stress-tests it against three things no real chip can avoid:

1. **Supply scaling:** what happens to energy, gain and speed if Vdd is lowered?
2. **Device variation:** the PMOS and NMOS do not always come out equally strong. What happens to the switching point and noise margins?
3. **Etching variation:** one physical cause of that variation. The etching step never carves perfect shapes, so W and L wobble.

All three are robustness questions: does the inverter still behave when conditions, or the silicon itself, are not ideal?

---

## 5.2 The Power Supply Scaling Experiment

<p align="center">
  <img src="day_5/theoryday5power_scalling/powerscaling.png" width="600" alt="Figure 18: the same inverter at Vdd = 2.5 V and Vdd = 1 V">
  <br><em>Figure 18: the same inverter (Wp = 0.9375 µ, Wn = 0.375 µ) simulated at Vdd = 2.5 V and Vdd = 1 V</em>
</p>

The transistor sizes stay **fixed** (Wp/Wn = 2.5) while only the supply changes. The slides plot five VTC curves, one per supply:

<table align="center">
  <tr>
    <td align="center"><img src="day_5/theoryday5power_scalling/energy1.png" width="440" alt="VTC family with the 2.5 V energy formula"><br><sub>(a) Energy at 2.5 V</sub></td>
    <td align="center"><img src="day_5/theoryday5power_scalling/energy2.png" width="440" alt="VTC family with the 0.5 V energy formula"><br><sub>(b) Energy at 0.5 V</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 19: VTC family for five supplies, with the energy formula at 2.5 V and at 0.5 V</em></p>

| Curve | Supply | Switching point Vm (read by eye) |
|---|---|---|
| dc1 (green) | 2.5 V | about 1.2 V |
| dc2 (red) | 2.0 V | about 0.97 V |
| dc3 (blue) | 1.5 V | about 0.7 V |
| dc4 (yellow) | 1.0 V | about 0.47 V |
| dc5 (purple) | 0.5 V | about 0.22 V |

Each lower supply squeezes the VTC into a smaller box, and Vm moves left roughly **in proportion to Vdd** (it stays near 45% to 48% of Vdd).

---

## 5.3 Advantage 1: Energy

Charging the load capacitance costs energy that grows with the **square** of the supply:

```text
Energy = ½ · C · V²          (the slide's formula)
```

| Vdd | Energy relative to 2.5 V | Saving |
|---|---|---|
| 2.5 V | 100% | |
| 2.0 V | 64% | 36% |
| 1.5 V | 36% | 64% |
| 1.0 V | 16% | 84% |
| **0.5 V** | **4%** | **96%** |

The slide says "close to 90% improvement" for 0.5 V. The formula itself gives `1 − (0.5/2.5)² = 96%`.

> **Analogy:** Filling a bucket from a height. With a lower supply you store **less water** (Q = C·V) **and** lift it through a **smaller height** (V). Both factors shrink, so the cost falls as V².

> **Note:** Per switching event the supply delivers `C·V²`, and half of it is stored on the load as `½·C·V²`. Either way the energy scales as V².

---

## 5.4 Advantage 2: Gain

<table align="center">
  <tr>
    <td align="center"><img src="day_5/theoryday5power_scalling/gain_1.png" width="440" alt="Gain at 2.5 V"><br><sub>(a) |gain| at 2.5 V</sub></td>
    <td align="center"><img src="day_5/theoryday5power_scalling/gain2.png" width="440" alt="Gain at 0.5 V"><br><sub>(b) |gain| at 0.5 V</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 20: the steepest slope of the VTC at 2.5 V and at 0.5 V</em></p>

| Supply | Maximum \|gain\| (steepest point of the VTC) |
|---|---|
| 2.5 V | **7.38** |
| 0.5 V | **11.53** |

That is a **56% improvement** (11.53 / 7.38 = 1.56), which the first slide rounds to "close to 50%".

A steeper VTC means a sharper switching edge. The slide does not explain why the gain rises. A likely reason is that at 0.5 V the supply is close to the transistor threshold voltages, so the devices work near weak inversion where the current changes very quickly with the gate voltage.

---

## 5.5 The Disadvantage: Speed

<table align="center">
  <tr>
    <td align="center"><img src="day_5/theoryday5power_scalling/risefalldelay2.5.png" width="290" alt="Delays at 2.5 V"><br><sub>2.5 V: delays</sub></td>
    <td align="center"><img src="day_5/theoryday5power_scalling/risefalldelay1.png" width="290" alt="Delays at 1 V"><br><sub>1.0 V: delays</sub></td>
    <td align="center"><img src="day_5/theoryday5power_scalling/risefalldelay0.5.png" width="290" alt="Delays at 0.5 V"><br><sub>0.5 V: delays</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="day_5/theoryday5power_scalling/risefalldelay2.5graph.png" width="290" alt="Transient at 2.5 V"><br><sub>2.5 V: waveform</sub></td>
    <td align="center"><img src="day_5/theoryday5power_scalling/risefalldelay1graph.png" width="290" alt="Transient at 1 V"><br><sub>1.0 V: waveform</sub></td>
    <td align="center"><img src="day_5/theoryday5power_scalling/risefalldelay0.5graph.png" width="290" alt="Transient at 0.5 V"><br><sub>0.5 V: waveform</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 21: rise and fall delay (top) and the matching transient waveforms (bottom) at three supplies</em></p>

| Supply | Rise delay | Fall delay |
|---|---|---|
| 2.5 V | **66 ps** | **78 ps** |
| 1.0 V | **220 ps** | **165 ps** |
| 0.5 V | no value on the slide | the output cannot finish its swing in the 1 ns half period (Figure 21, bottom right) |

- From 2.5 V to 1.0 V the rise delay grows **about 3.3 times** (220 / 66) and the fall delay **about 2.1 times** (165 / 78).
- **Why:** the delay is roughly `C · V / I`. Lowering Vdd shrinks the voltage swing only linearly, but it shrinks the drive current much faster, because `Vgs − Vt` falls. So the delay grows.
- **Balance shifts:** at 2.5 V the rise (66 ps) is a little faster than the fall (78 ps). At 1.0 V the order flips (220 ps vs 165 ps). A Wp/Wn that was balanced at one supply is no longer balanced at another.
- At **0.5 V** the output only moves between about 210 mV and 520 mV in the 4 ns simulation. The circuit is far too slow for this input.
- The small spikes above Vdd and below 0 V at each input edge are typically caused by the input edge coupling to the output through the gate-drain capacitance.

---

## 5.6 The Supply Scaling Trade-Off

| | At a 0.5 V supply |
|---|---|
| **Advantage 1** | Gain up by about 50% (56% measured) |
| **Advantage 2** | Energy down by about 90% (96% by the formula) |
| **Disadvantage** | Performance (speed) impact. The slide calls it the prime topic of the next course, "Circuit design and SPICE simulation - Dynamic" |
| From Day 4 | Absolute noise margins shrink too, because the whole voltage range gets smaller |

> **Analogy:** Walking instead of driving. You burn far less fuel (energy) and see the road more precisely (gain), but you arrive later (delay).

---

## 5.7 Device Variation: When PMOS and NMOS Are Not Matched

On a real chip the PMOS and NMOS do not vary together. One can come out **stronger** than the other, which is the same idea as the mixed corners (`sf`, `fs`) from Day 1. The course imitates this by changing the widths:

<table align="center">
  <tr>
    <td align="center"><img src="day_5/theoryday5_device%20variation/Screenshot%202026-12-22%20181803.png" width="440" alt="Strong PMOS weak NMOS to weak PMOS strong NMOS"><br><sub>(a) The two extremes</sub></td>
    <td align="center"><img src="day_5/theoryday5_device%20variation/Screenshot%202026-12-22%20181636.png" width="440" alt="VTC family with shift in Vm and variation in NMH and NML"><br><sub>(b) The resulting VTC family</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 22: (a) strong PMOS / weak NMOS to weak PMOS / strong NMOS, (b) the five VTC curves in between (Vdd = 2.5 V)</em></p>

| | Strong PMOS, weak NMOS | Weak PMOS, strong NMOS |
|---|---|---|
| Wp | 1.875 µ | 0.375 µ |
| Wn | 0.375 µ | 1.875 µ |
| **Wp / Wn** | **5** | **0.2** |

The five curves dc1 to dc5 step between these extremes (dc1 = strong PMOS, dc5 = strong NMOS).

**What the slide shows (Figure 22b, read by eye):**

| Curve | Vm |
|---|---|
| dc1 (green, strong PMOS) | about 1.37 V |
| dc2 (red) | about 1.16 V |
| dc3 (blue, balanced) | about 1.0 V |
| dc4 (yellow) | about 0.88 V |
| dc5 (purple, strong NMOS) | about 0.75 V |

- **Shift in Vm:** Vm moves by about **0.6 V**, roughly a quarter of the 2.5 V supply.
- **Variation in NMH:** the upper pair of dashed lines (about 2.13 V and 2.37 V) shows how much the output level at the edge of the transition moves, so NMH changes from curve to curve.
- **Variation in NML:** the lower pair (about 0.14 V and 0.27 V) does the same for NML.

**Why it happens:** from Day 3, `Vm = R·Vdd/(1+R)` and R grows with Wp/Wn. A stronger PMOS raises R, so Vm moves up. A stronger NMOS lowers R, so Vm moves down.

| Situation | Vm | Switching speed (from Day 3) |
|---|---|---|
| Strong PMOS, weak NMOS | Higher | Faster rise, slower fall |
| Balanced | Near the middle | Rise and fall similar |
| Weak PMOS, strong NMOS | Lower | Slower rise, faster fall |

> **Analogy:** The tug-of-war from Day 3, except the strength of each team changes from day to day. The knot (Vm) slides toward the stronger team, and the safe zone on either side of it shrinks or grows.

---

## 5.8 Sources of Variation: Etching Process Variation

**What is etching?** After the layout is printed onto the wafer, chemicals or plasma **etch away** the unwanted material, leaving the shapes of the gate (poly) and diffusion. On paper those shapes have perfect straight edges.

### Anatomy of a single inverter

<table align="center">
  <tr>
    <td align="center"><img src="day_5/theoryday5_itching_variation/ecthingvarition2.png" width="440" alt="Single inverter layout"><br><sub>(a) Single inverter: symbol, schematic, layout</sub></td>
    <td align="center"><img src="day_5/theoryday5_itching_variation/ecthingvarition3.png" width="440" alt="Inverter chain layout"><br><sub>(b) Inverter chain</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 23: (a) one inverter drawn as symbol, schematic and layout, (b) a chain of inverters between two flip-flops</em></p>

In the layout of Figure 23a:

| Layer | Colour | Role |
|---|---|---|
| **Poly** | red | The gate, shared by the PMOS and the NMOS. Its width is **L** |
| **P Diff** | green | The PMOS channel region |
| **N Diff** | light green | The NMOS channel region |
| Metal | blue | Vdd and Vss rails, `In` and `Out` wires |
| **W** | | The diffusion width where the poly crosses it |

In the chain (Figure 23b) the gates in the middle have the **same structure on either side**, so they print alike. The gates at the two ends see a different neighbourhood and can print slightly differently.

### Ideal mask vs actual mask

<table align="center">
  <tr>
    <td align="center"><img src="day_5/theoryday5_itching_variation/ecthingvarition4.png" width="440" alt="Ideal mask versus actual mask"><br><sub>(a) Ideal mask vs actual mask</sub></td>
    <td align="center"><img src="day_5/theoryday5_itching_variation/ecthingvarition6.png" width="440" alt="Drain current with W over L circled"><br><sub>(b) The W/L term in the drain current</sub></td>
  </tr>
</table>
<p align="center"><em>Figure 24: (a) perfect rectangles become rough, wobbly shapes after etching, (b) that changes W/L and so the current</em></p>

Figure 24a shows the ideal rectangles turning into shapes with **rough, uneven edges**, so the real **L** and **W** differ from the drawn ones. Figure 24b links this to the current equation, with **W/L** circled:

```text
Id = µ · Cox · (W/L) · [ (Vgs − Vt) · Vds − Vds²/2 ]
```

| What varies | Effect on the current | Effect on the circuit |
|---|---|---|
| **L** larger than drawn | Less current | Slower (longer delay) |
| **L** smaller than drawn | More current | Faster, but leakier |
| **W** larger than drawn | More current | Faster |
| **W** smaller than drawn | Less current | Slower |

> **Illustration (not from the slides):** For a 150 nm gate, a 5 nm edge wobble is 3.3% of L. On a 360 nm wide device, the same wobble is 1.4% of W. Devices are so small that a few nanometres of roughness is a noticeable fraction.

> **Link to Day 2:** In a velocity-saturated short device the current depends less on L, but it still depends directly on W.

> **Analogy:** Cutting a shape out of paper with rough scissors. The drawing is perfect, but the cut edges wobble, so every cut-out ends up slightly different.

**Chain effect:** every inverter in a chain has its own small W/L error, so every stage has a slightly different delay. The chain delay is the sum of all these small differences. This is why the clock-tree timing check from Day 3 keeps an **uncertainty** margin.

---

## 5.9 Why This Matters (Design Impact)

| Behaviour | Impact |
|---|---|
| Energy ∝ V² | Lowering the supply is the strongest tool for saving power |
| Higher gain at low Vdd | Sharper switching edge |
| Delay grows quickly at low Vdd | Speed is the price of low power, so the supply must be chosen for the speed target |
| Rise and fall balance shifts with Vdd | Wp/Wn is tuned for one supply and should be rechecked when it changes |
| PMOS/NMOS strength mismatch | Vm shifts and NMH and NML become unequal |
| Etching roughness changes W and L | Identical inverters get different current and delay |
| Variation accumulates along a chain | Timing needs margin (uncertainty) |

---

## 5.10 Day 5 Theory Summary

1. **Energy** follows `½·C·V²`, so going from 2.5 V to 0.5 V saves about **96%**.
2. The VTC gain rises from **7.38 to 11.53** (about 56%) at 0.5 V.
3. **Delay** grows quickly as Vdd falls. With fixed sizes, the rise and fall delays were 66 ps and 78 ps at 2.5 V, and 220 ps and 165 ps at 1.0 V. At 0.5 V the output cannot finish its swing in 1 ns.
4. **Device variation:** a stronger PMOS or NMOS shifts **Vm** (about 0.75 V to 1.37 V on the slide) and changes NMH and NML.
5. **Etching** turns perfect rectangles into rough shapes, so W, L and **W/L** vary, and the variation adds up along an inverter chain.

### 👉 Now see it in action

**[Day 5 Lab: supply variation and device variation in SPICE](day_5/README.md)**

---

## References and Credits

- Workshop repository by Kunal Ghosh (VSD): [kunalg123/sky130CircuitDesignWorkshop](https://github.com/kunalg123/sky130CircuitDesignWorkshop)
- Theory slides: VLSI System Design course material (vlsisystemdesign.com), used for learning.
- SkyWater SKY130 PDK models, © The SkyWater PDK Authors, licensed under Apache License 2.0.
- ngspice: <https://ngspice.sourceforge.io/>

> The SKY130 model files and course slides are third-party material. This repository contains only my own screenshots, simulations, notes and analysis.
