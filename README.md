# ⚡ CMOS Circuit Design and SPICE Simulations using SKY130

**From a single NMOS to a full CMOS inverter, using open-source tools (ngspice + SkyWater SKY130 PDK).**

| | |
|---|---|
| **Author** | Saumya |
| **Simulator** | ngspice (Ubuntu, Oracle VirtualBox) |
| **PDK** | SkyWater SKY130 (130 nm) |
| **Workshop** | [kunalg123/sky130CircuitDesignWorkshop](https://github.com/kunalg123/sky130CircuitDesignWorkshop) |

## 📚 Contents

| Day | Topic | Theory | Lab |
|---|---|---|---|
| **Day 1** | NMOS theory and Id–Vds characteristics (tt corner) | [Below](#day-1-nmos-theory-and-id-vds-characteristics) | [Day 1 Lab](day1/README.md) |
| Day 2 | Coming soon | | |
| Day 3 | Coming soon | | |
| Day 4 | Coming soon | | |
| Day 5 | Coming soon | | |

---

# Day 1 NMOS Theory and Id-Vds Characteristics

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

*Theory slides: VLSI System Design course material (vlsisystemdesign.com), used for learning. SKY130 PDK © The SkyWater PDK Authors, Apache 2.0.*
