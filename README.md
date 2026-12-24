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

# Day 2 Short-Channel Effects and Velocity Saturation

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

*Theory slides: VLSI System Design course material (vlsisystemdesign.com), used for learning. SKY130 PDK © The SkyWater PDK Authors, Apache 2.0.*

---

*Theory slides: VLSI System Design course material (vlsisystemdesign.com), used for learning. SKY130 PDK © The SkyWater PDK Authors, Apache 2.0.*
