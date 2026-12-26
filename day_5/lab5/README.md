# Day 5 Lab: Supply Variation and Device Variation (SKY130, tt corner)

[← Back to main README (theory)](../README.md#day-5-supply-scaling-and-device-variation)

| | |
|---|---|
| **Circuit** | CMOS inverter, SKY130 `pfet_01v8` + `nfet_01v8` |
| **Part A: supply variation** | `day5_inv_supplyvariation_Wp1_Wn036.spice` |
| **Part B: device variation** | `day5_inv_devicevariation_wp7_wn042.spice` |
| **Corner / Temp** | tt / 27 °C |
| **Tool** | ngspice (Ubuntu VM, Oracle VirtualBox) |

**Lab flow:** Run the supply sweep → Read Vm for each supply → Compute the energy saving → Estimate the gain → Run the device-variation case → Interpret

---

## Key Commands

| Command | Purpose |
|---|---|
| `cd ~/sky130CircuitDesignWorkshop/design` | Go to the netlist folder (the `.lib` path is relative) |
| `ls` | List the Day 1 to Day 5 netlists |
| `vim <file>.spice` | Open the netlist for editing |
| `ngspice <file>.spice` | Run the simulation |
| Cursor in the plot window | Click on a curve to print `x0` and `y0` in the terminal |
| `plot deriv(out)` | Plot the slope of the VTC, to get the exact gain |

---

# Part A: Supply Variation

## Step 1: Run the Supply Sweep

```bash
cd ~/sky130CircuitDesignWorkshop/design
ls
vim day5_inv_supplyvariation_Wp1_Wn036.spice
ngspice day5_inv_supplyvariation_Wp1_Wn036.spice
```

The terminal shows **six separate DC analyses** (`No. of Data Rows : 181` each). The `Wp1_Wn036` in the file name means Wp = 1 µm and Wn = 0.36 µm, the same sizes as Day 4.

## Step 2: The VTC Family

<p align="center">
  <img src="lab5/supply_variation1.png" width="800" alt="Inverter DC characteristics as a function of supply voltage">
</p>

The plot window is titled **"Inverter dc characteristics as a function of supply voltage"**. Each curve sits on its own supply rail:

| Curve | Supply (top rail) | Colour |
|---|---|---|
| dc1 | 1.8 V | red |
| dc2 | 1.6 V | blue |
| dc3 | 1.4 V | orange |
| dc4 | 1.2 V | green |
| dc5 | 1.0 V | white |
| dc6 | 0.8 V | dark red |

| Observation | What it means |
|---|---|
| Every output starts at its own Vdd and ends at 0 V | Each supply still gives a full rail-to-rail swing, even at 0.8 V |
| The transition moves left as Vdd drops | Vm scales down with the supply |
| All six curves keep a sharp, inverter-like shape | The circuit still works as a logic gate at the lowest supply tested |

Switching point Vm for each supply (read by eye, about ±0.03 V):

| Vdd | Vm (approx.) | Vdd / 2 |
|---|---|---|
| 1.8 V | 0.87 V | 0.90 V |
| 1.6 V | 0.79 V | 0.80 V |
| 1.4 V | 0.70 V | 0.70 V |
| 1.2 V | 0.61 V | 0.60 V |
| 1.0 V | 0.53 V | 0.50 V |
| 0.8 V | 0.44 V | 0.40 V |

Vm stays close to **Vdd/2** at every supply, as in the theory.

## Step 3: Energy Saving

Using `Energy ∝ ½·C·V²`:

| Vdd | Energy relative to 1.8 V | Saving |
|---|---|---|
| 1.8 V | 100% | |
| 1.6 V | 79% | 21% |
| 1.4 V | 60% | 40% |
| 1.2 V | 44% | 56% |
| 1.0 V | 31% | 69% |
| **0.8 V** | **20%** | **80%** |

Lowering the supply from 1.8 V to 0.8 V cuts the switching energy to about **one fifth**.

## Step 4: Estimate the Gain

<p align="center">
  <img src="lab5/supplyvarin_calgain.png" width="800" alt="Cursor readouts on the VTC family for the gain calculation">
</p>

Two cursor points on the 1.8 V curve (dc1) appear in the terminal:

| Point | Vin (`x0`) | Vout (`y0`) |
|---|---|---|
| A | 0.790598 V | 1.66818 V |
| B | 1.04701 V | 0.0545455 V |

```text
|gain| ≈ | (0.0545455 − 1.66818) / (1.04701 − 0.790598) | = 1.6136 / 0.2564 ≈ 6.3
```

This is the **average slope between two points** on the knees of the curve, so it is lower than the true maximum slope in the middle of the transition.

**For the exact maximum gain** of each supply, type this at the ngspice prompt, then repeat with `dc2` to `dc6` (the maximum gain is the most negative value):

```text
setplot dc1
let g = deriv(out)
print minimum(g)
```

The theory predicts that the gain rises as the supply falls (7.38 at 2.5 V to 11.53 at 0.5 V in the course). Compare the six printed values against that trend.

---

# Part B: Device Variation

## Step 5: Run the Device-Variation Case

```bash
ngspice day5_inv_devicevariation_wp7_wn042.spice
```

<p align="center">
  <img src="theoryday5_device%20variation/Screenshot%202026-12-22%20202402.png" width="800" alt="VTC of the device-variation inverter with a zoom window">
</p>

The plot is the VTC (`plot out vs in`) at **Vdd = 1.8 V**, with a zoom window on the steep part (Vin from 0.94 V to 1.04 V).

| Observation | What it means |
|---|---|
| Vout = 1.8 V until Vin is about 0.8 V | PMOS on, NMOS off |
| Fast fall between about 0.9 V and 1.1 V | High-gain transition |
| Vout ≈ 0 V above about 1.3 V | NMOS on, PMOS off |
| In the zoom window, Vout is about **0.89 V at Vin = 1.0 V** | Used to estimate Vm below |

Estimates read from the zoom window (approximate):

| Quantity | Value |
|---|---|
| Slope in the middle of the transition | about **−9** |
| **Vm** (where Vout = Vin) | about **0.99 V** |
| Vdd / 2 | 0.90 V |

## Step 6: Interpretation

| Result | Link to the theory |
|---|---|
| Vm (about 0.99 V) is above Vdd/2 (0.90 V) by about 0.09 V | The PMOS is relatively **stronger** than the NMOS in this run, so the switching point moved up (Section 5.7) |
| A shift of this size, about 10% of Vdd | Matches the course's picture of a Vm shift when PMOS and NMOS strength are mismatched |
| Expected effects of a higher Vm | Faster rise, slower fall (Day 3), and NMH and NML that are no longer equal (Day 4) |

**Optional extension:** run the device-variation netlist for several Wp and Wn combinations, from strong PMOS / weak NMOS to weak PMOS / strong NMOS, and tabulate Vm. This reproduces the five-curve picture from the course on SKY130.

---

## Lab Summary

- The supply was swept from **1.8 V down to 0.8 V** in six runs. Every run is a full-swing inverter, and **Vm tracks Vdd/2**.
- Lowering the supply to 0.8 V cuts the switching energy to about **20%**, an 80% saving by `½·C·V²`.
- The average gain between two points on the 1.8 V curve is about **6.3**. Use `deriv(out)` for the exact value at each supply.
- In the device-variation run **Vm ≈ 0.99 V**, about 0.09 V above Vdd/2, which shows the shift caused by mismatched PMOS and NMOS strength.
- The theory behind each step is in the [main README](../README.md#day-5-supply-scaling-and-device-variation).

**Done:** Days 1 to 5 complete.
