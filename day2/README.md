# Day 2 Lab: Short-Channel NMOS Id–Vds and Id–Vgs (SKY130, tt corner)

[← Back to main README (theory)](../README.md#day-2-short-channel-effects-and-velocity-saturation)

| | |
|---|---|
| **Device** | `sky130_fd_pr__nfet_01v8`, **W = 0.39 µm, L = 0.15 µm** (W/L = 2.6) |
| **Corner / Temp** | tt / 27 °C |
| **Netlists** | `day2_nfet_idvds_L015_W039.spice`, `day2_nfet_idvgs_L015_W039.spice` |
| **Tool** | ngspice (Ubuntu VM, Oracle VirtualBox) |
| **Output** | Id vs Vds (Vgs = 0 to 1.8 V) and Id vs Vgs (Vds = 1.8 V) |

**Lab flow:** Id–Vds netlist → Simulate and plot → Id–Vgs netlist → Simulate and plot → Compare with Day 1

---

## Key Commands

| Command | Purpose |
|---|---|
| `cd ~/Desktop/sky130CircuitDesignWorkshop/design` | Go to the folder with the netlists (the `.lib` path is relative) |
| `vim <file>.spice` | Edit the netlist (`i` insert, `Esc` then `:wq` save and quit) |
| `ngspice <file>.spice` | Run the simulation |
| `plot -vdd#branch` | Plot the supply current, which equals the drain current Id with the sign flipped |
| `display` / `setplot dc1` | List vectors / select the DC sweep results (already in the netlist) |

---

## Step 1: Id–Vds Netlist (L = 0.15 µm, W = 0.39 µm)

<p align="center">
  <img src="labday2/Screenshot%202026-12-21%20124044.png" width="560" alt="Id-Vds netlist in vim">
</p>

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=0.39 l=0.15
R1 n1 in 55
Vdd vdd 0 1.8V
Vin in 0 1.8V

*simulation commands
.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc

.end
```

| What | Detail |
|---|---|
| **Only change from Day 1** | `w=0.39 l=0.15` (was `w=5 l=2`) |
| `R1 n1 in 55` | Gate series resistor, so Vgs = Vin |
| `.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2` | Inner sweep Vds 0 to 1.8 V (0.1 V step), outer sweep Vgs 0 to 1.8 V (0.2 V step) |

---

## Step 2: Run and Plot Id–Vds

```bash
cd ~/Desktop/sky130CircuitDesignWorkshop/design
ngspice day2_nfet_idvds_L015_W039.spice
```

At the ngspice prompt:

```text
plot -vdd#branch
```

<p align="center">
  <img src="labday2/Screenshot%202026-12-21%20135813.png" width="800" alt="Id vs Vds for L = 0.15 um, W = 0.39 um">
</p>

**Cursor readout in the terminal:** `x0 = 1.79556`, `y0 = 0.000196721`, so the top curve reaches **about 196.7 µA** at Vds ≈ 1.8 V.

| Observation | What it means |
|---|---|
| Top curve (Vgs = 1.8 V) ends near **197 µA** | About half of Day 1's top curve, at almost the same W/L |
| Curves are **evenly spaced**, about 40 µA per 0.2 V step | `Id` is roughly linear in Vgs: **velocity saturation** |
| Each curve bends **early**, near Vds ≈ 0.5 V | Saturates well before `Vgs − Vt` |
| After the knee, `Id` **keeps rising** with Vds | Stronger channel-length modulation and other short-channel effects |
| Lowest curves stay near 0 µA | Cutoff, since Vgs is below the threshold |

All values are read visually from the plot, so they are approximate.

---

## Step 3: Id–Vgs Netlist

<p align="center">
  <img src="labday2/Screenshot%202026-12-21%20140958.png" width="560" alt="Id-Vgs netlist in vim">
</p>

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=0.39 l=0.15
R1 n1 in 55
Vdd vdd 0 1.8V
Vin in 0 1.8V

*simulation commands
.op
.dc Vin 0 1.8 0.1

.control
run
display
setplot dc1
.endc

.end
```

| What | Detail |
|---|---|
| File | `day2_nfet_idvgs_L015_W039.spice` (31 lines, 329 bytes) |
| **Only change from Step 1** | `.dc Vin 0 1.8 0.1` |
| Effect | Vdd stays fixed at **1.8 V** (so Vds = 1.8 V, saturation) while Vgs sweeps 0 to 1.8 V in 0.1 V steps, which gives 19 data points |

---

## Step 4: Run and Plot Id–Vgs

```bash
vim day2_nfet_idvgs_L015_W039.spice
ngspice day2_nfet_idvgs_L015_W039.spice
```

At the ngspice prompt:

```text
plot -vdd#branch
```

<p align="center">
  <img src="labday2/Screenshot%202026-12-21%20141318.png" width="800" alt="Id vs Vgs for L = 0.15 um, W = 0.39 um">
</p>

> **Note:** typing `-vdd#branch` on its own gives `no such command available in ngspice`, as the terminal shows. The command must start with `plot`.

| Observation | What it means |
|---|---|
| `Id` stays at 0 until about **0.6 V** | Cutoff, then the device turns on (visual estimate of the onset) |
| Curve turns up gently between about 0.7 V and 0.9 V | Turn-on region |
| From about **1.0 V up it is almost a straight line** | Linear in Vgs: velocity saturation, not a parabola |
| Reaches about **197 µA at Vgs = 1.8 V** | Matches the top curve of the Id–Vds plot (same Vgs and Vds) |

Approximate values read from the plot:

| Vgs (V) | 0.8 | 1.0 | 1.2 | 1.4 | 1.6 | 1.8 |
|---|---|---|---|---|---|---|
| Id (µA) | ≈ 10 | ≈ 40 | ≈ 80 | ≈ 120 | ≈ 160 | ≈ 197 |

Each 0.2 V step adds about **40 µA**, so the slope (`gm`) is about 200 µA/V and stays nearly constant. A square-law device would show growing steps instead.

---

## Step 5: Day 1 vs Day 2 Comparison

| | Day 1 (long channel) | Day 2 (short channel) |
|---|---|---|
| **W / L** | 5 µm / 2 µm (**2.5**) | 0.39 µm / 0.15 µm (**2.6**) |
| **Top-curve current (Vgs = Vds = 1.8 V)** | about 380 µA | about 197 µA |
| Curve spacing | Growing (square law) | Roughly equal (linear) |
| Knee in Id–Vds | Late, near `Vgs − Vt` | Early, near 0.5 V |
| Flatness after the knee | Nearly flat | Keeps rising |

**Key takeaway:** the two devices have almost the **same W/L**, yet the short one delivers **about half the current**. W/L alone cannot predict the current of a short-channel transistor. This matches the course observation slide (about 410 µA vs 210 µA at the same W/L).

---

## Lab Summary

- The same netlist template simulated a short-channel NMOS (L = 0.15 µm) by changing only `w` and `l`.
- The Id–Vds curves are evenly spaced, bend early and keep rising, which are short-channel and velocity-saturation signs.
- The Id–Vgs curve is close to a straight line above about 1 V (about 200 µA/V), not a parabola.
- At the same W/L, the short device gives about half the long device's current.
- The theory behind each result is in the [main README](../README.md#day-2-short-channel-effects-and-velocity-saturation).

**Next:** Day 3, the CMOS inverter.
