# Day 4 Lab: CMOS Inverter Noise Margin (SKY130, tt corner)

[← Back to main README (theory)](../README.md#day-4-noise-margin-of-the-cmos-inverter)

| | |
|---|---|
| **Circuit** | CMOS inverter with a 50 fF load |
| **PMOS** | `sky130_fd_pr__pfet_01v8`, **W = 1 µm, L = 0.15 µm** (W/L = 6.7) |
| **NMOS** | `sky130_fd_pr__nfet_01v8`, **W = 0.36 µm, L = 0.15 µm** (W/L = 2.4) |
| **Wp / Wn** | 1 / 0.36 = **2.78** |
| **Supply / Corner / Temp** | Vdd = 1.8 V / tt / 27 °C |
| **Netlist** | `day4_inv_noisemargin_wp1_wn036.spice` |
| **Tool** | ngspice (Ubuntu VM, Oracle VirtualBox) |

**Lab flow:** Netlist → Plot the VTC → Read VIL, VOH, VIH, VOL → Calculate NMH and NML → Check the slope → Summary

---

## Key Commands

| Command | Purpose |
|---|---|
| `cd ~/Desktop/sky130CircuitDesignWorkshop/design` | Go to the netlist folder (the `.lib` path is relative) |
| `ngspice <file>.spice` | Run the simulation |
| `plot out vs in` | Plot the VTC (Vout against Vin) |
| Cursor in the plot window | Click on the curve to print `x0` and `y0` in the terminal |
| `plot deriv(out)` | Plot the slope of the VTC, to confirm the slope = −1 points |

---

## Step 1: Netlist

<p align="center">
  <img src="lab4/Screenshot%202026-12-22%20130256.png" width="560" alt="Noise margin netlist in vim">
</p>

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=1 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in 0 1.8V

*simulation commands
.op

.dc Vin 0 1.8 0.01

.control
run
setplot dc1
display
.endc

.end
```

| What | Detail |
|---|---|
| Only change from Day 3 | PMOS width `w=1` (it was `0.84`), and the netlist only sweeps the VTC |
| `.dc Vin 0 1.8 0.01` | Vin sweeps 0 to 1.8 V in 10 mV steps (181 points) |
| `Cload out 0 50fF` | 50 fF load from the output to ground |

---

## Step 2: Run and Plot the VTC

```bash
cd ~/Desktop/sky130CircuitDesignWorkshop/design
ngspice day4_inv_noisemargin_wp1_wn036.spice
```

At the ngspice prompt:

```text
plot out vs in
```

<p align="center">
  <img src="lab4/Screenshot%202026-12-22%20132312.png" width="800" alt="VTC with the cursor readouts for VIL, VOH, VIH and VOL">
</p>

| Observation | What it means |
|---|---|
| `Vout = 1.8 V` for Vin up to about 0.6 V | NMOS off, the PMOS holds the output at Vdd |
| Sharp fall between about 0.8 V and 1.0 V | Both transistors saturated, **high gain** |
| `Vout ≈ 0 V` for Vin above about 1.2 V | PMOS off, NMOS holds the output at ground |

---

## Step 3: Read VIL, VOH, VIH and VOL

Two cursor readings appear in the terminal:

| Cursor | Vin (`x0`) | Vout (`y0`) | Meaning |
|---|---|---|---|
| 1 (upper knee) | **0.765714 V** | **1.71818 V** | **VIL** = 0.766 V and **VOH** = 1.718 V |
| 2 (lower knee) | **0.96 V** | **0.163636 V** | **VIH** = 0.96 V and **VOL** = 0.164 V |

I treated cursor 1 as the first slope = −1 point and cursor 2 as the second, as in the theory: VOH is the output at VIL, and VOL is the output at VIH. Step 5 shows how to confirm the slopes.

---

## Step 4: Calculate the Noise Margins

```text
NMH = VOH − VIH = 1.71818 − 0.96     = 0.75818 V ≈ 0.76 V
NML = VIL − VOL = 0.765714 − 0.163636 = 0.60208 V ≈ 0.60 V
Undefined region = VIH − VIL = 0.96 − 0.7657 ≈ 0.19 V
```

| Quantity | Value | As a share of Vdd (1.8 V) |
|---|---|---|
| **NMH** | about **0.76 V** | about 42% |
| **NML** | about **0.60 V** | about 33% |
| Undefined region | about 0.19 V | about 11% |

The order **VOL (0.16) < VIL (0.77) < VIH (0.96) < VOH (1.72)** holds, and the transition midpoint sits near Vdd/2 = 0.9 V.

---

## Step 5: Confirm the Slope = −1 Points (Optional)

The values above depend on where the cursor was placed. To check them, plot the slope of the VTC:

```text
plot deriv(out)
```

The curve dips to a large negative value in the middle and crosses **−1** twice. The input values at those two crossings are the exact VIL and VIH. Then read `out` at those inputs to get VOH and VOL, and recompute NMH and NML. If the slope at the cursor points is not close to −1, use the new readings.

---

## Step 6: Interpretation

| Result | Link to the theory |
|---|---|
| A short undefined region (about 0.19 V) | High gain in the middle gives a sharp transition |
| NMH (0.76 V) larger than NML (0.60 V) | With a wider PMOS the course table also shows NMH above NML (0.40 V vs 0.30 V at 3 ×, and our Wp/Wn is 2.78) |
| Margins of about 42% and 33% of Vdd | Large margins, since SKY130 gain is high near Vm |
| Absolute values differ from the course table (0.3 V) | The course uses a 0.25 µm technology at 2.5 V and reads the levels from its own plots, so compare trends only |

**Optional extension:** change `w` on `XM1` to 0.36, 0.72, 1.08, 1.44 and 1.8 µm (1 to 5 times Wn), repeat Steps 2 to 4, and fill in a table of NMH, NML and Vm. This reproduces the trend of the course table on SKY130.

---

## Lab Summary

- The inverter VTC was simulated and the four key voltages were read from the cursor: **VIL ≈ 0.77 V, VOH ≈ 1.72 V, VIH ≈ 0.96 V, VOL ≈ 0.16 V**.
- The noise margins are **NMH ≈ 0.76 V** and **NML ≈ 0.60 V**, with a narrow undefined region of about 0.19 V.
- A wider PMOS gives NMH above NML, which agrees with the trend in the course table.
- The theory behind each step is in the [main README](../README.md#day-4-noise-margin-of-the-cmos-inverter).

**Next:** Day 5, device and supply variation.
