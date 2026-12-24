# Day 3 Lab: CMOS Inverter VTC and Delay (SKY130, tt corner)

[← Back to main README (theory)](../README.md#day-3-cmos-inverter-switching-threshold-and-delay)

| | |
|---|---|
| **Circuit** | CMOS inverter with a 50 fF load |
| **PMOS** | `sky130_fd_pr__pfet_01v8`, **W = 0.84 µm, L = 0.15 µm** (W/L = 5.6) |
| **NMOS** | `sky130_fd_pr__nfet_01v8`, **W = 0.36 µm, L = 0.15 µm** (W/L = 2.4) |
| **Wp / Wn** | 0.84 / 0.36 = **2.33** |
| **Supply / Corner / Temp** | Vdd = 1.8 V / tt / 27 °C |
| **Netlists** | `day3_inv_vtc_Wp084_Wn036.spice`, `day3_inv_tran_Wp084_Wn036.spice` |
| **Tool** | ngspice (Ubuntu VM, Oracle VirtualBox) |

**Lab flow:** VTC netlist → Plot VTC and estimate Vm → Transient netlist → Plot waveform → Measure rise delay → Measure fall delay → Summary

---

## Key Commands

| Command | Purpose |
|---|---|
| `cd ~/Desktop/sky130CircuitDesignWorkshop/design` | Go to the netlist folder (the `.lib` path is relative) |
| `ngspice <file>.spice` | Run the simulation |
| `plot out vs in` | Plot the VTC (Vout against Vin) |
| `plot out vs time in` | Plot the transient waveforms of `out` and `in` |
| Cursor in the plot window | Click on the curve to print `x0` and `y0` in the terminal |

---

## Step 1: VTC Netlist

<p align="center">
  <img src="lab3/vtc_TABEL.png" width="560" alt="VTC netlist in vim">
</p>

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15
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

| Line | Explanation |
|---|---|
| `XM1 out in vdd vdd ... pfet_01v8 w=0.84 l=0.15` | PMOS: D = out, G = in, S = vdd, B = vdd |
| `XM2 out in 0 0 ... nfet_01v8 w=0.36 l=0.15` | NMOS: D = out, G = in, S = GND, B = GND |
| `Cload out 0 50fF` | 50 fF load from the output to ground |
| `.dc Vin 0 1.8 0.01` | Sweep Vin from 0 to 1.8 V in 10 mV steps (181 points) |

File: `day3_inv_vtc_Wp084_Wn036.spice` (34 lines, 393 bytes).

---

## Step 2: Run and Plot the VTC

```bash
cd ~/Desktop/sky130CircuitDesignWorkshop/design
ngspice day3_inv_vtc_Wp084_Wn036.spice
```

At the ngspice prompt:

```text
plot out vs in
```

<p align="center">
  <img src="lab3/VTC_GRAPH.png" width="800" alt="VTC of the inverter with zoom windows">
</p>

The two small windows are zooms on the steep part of the curve.

| Observation | What it means |
|---|---|
| `Vout = 1.8 V` for Vin from 0 up to about 0.7 V | NMOS off or barely on, PMOS pulls the output to Vdd |
| Sharp fall between about 0.8 V and 1.0 V | Both transistors in saturation, **high gain** |
| `Vout ≈ 0 V` for Vin above about 1.2 V | PMOS off, NMOS holds the output at ground |
| Gain near the middle of about **−10** | Read from the zoom windows (about −11 V/V), approximate |

**Estimating Vm.** The cursor readout in the terminal is `x0 = 0.872806` and `y0 = 0.913938`, so at Vin = 0.873 V the output is 0.914 V. That is slightly **above** the Vin = Vout line, which means Vm is just above 0.873 V. With the slope near the middle, the estimate is **Vm ≈ 0.88 V**, close to the ideal **Vdd/2 = 0.9 V**.

> **Tip for a more exact Vm:** at the ngspice prompt, plot `plot out in vs in`. The second trace is the Vin = Vout line, and Vm is where the two curves cross.

---

## Step 3: Transient Netlist

<p align="center">
  <img src="lab3/tran_tabel.png" width="560" alt="Transient netlist in vim">
</p>

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in 0 PULSE(0V 1.8V 0 0.1ns 0.1ns 2ns 4ns)

*simulation commands
.tran 1n 10n

.control
run
.endc

.end
```

**Only changes from the VTC netlist:** the `Vin` source becomes a pulse, and `.dc` becomes `.tran`.

| `PULSE(V1 V2 TD TR TF PW PER)` | Value | Meaning |
|---|---|---|
| V1 / V2 | 0 V / 1.8 V | Low and high levels |
| TD | 0 | No initial delay |
| TR / TF | 0.1 ns / 0.1 ns | Rise and fall time of the input |
| PW | 2 ns | Time spent at the high level |
| PER | 4 ns | Period |

The input therefore moves like this:

| Edge | Time | **50% crossing (0.9 V)** |
|---|---|---|
| Rising | 0 to 0.1 ns | 0.05 ns |
| Falling | 2.1 to 2.2 ns | **2.15 ns** |
| Rising | 4.0 to 4.1 ns | **4.05 ns** |
| Falling | 6.1 to 6.2 ns | 6.15 ns |

`.tran 1n 10n` sets a 1 ns print step and a 10 ns stop time.

---

## Step 4: Run and Plot the Transient

```bash
ngspice day3_inv_tran_Wp084_Wn036.spice
```

At the ngspice prompt:

```text
plot out vs time in
```

Output `out` is the red trace and input `in` is the blue trace.

| Observation | What it means |
|---|---|
| `out` is the inverted copy of `in` | Inverter behaviour |
| Full swing, 0 to 1.8 V | Rail-to-rail output |
| `out` edges are slower and rounded compared with `in` | The 50 fF load charges and discharges through the transistors (RC effect) |

---

## Step 5: Measure the Rise Delay

<p align="center">
  <img src="lab3/tans_rise_tabel%280.8-1.0%29.png" width="800" alt="Rise delay measurement with a zoom window">
</p>

The zoom window (Vout between 0.80 and 1.00 V) lets you place the cursor right at the 50% level.

| Reading | Time | Level |
|---|---|---|
| Input falls through 0.9 V | **2.14839 ns** | 0.8995 V |
| Output rises through 0.9 V | **2.48172 ns** | 0.8995 V |

```text
Rise delay = 2.48172 ns − 2.14839 ns = 0.33333 ns ≈ 333 ps
```

---

## Step 6: Measure the Fall Delay

<p align="center">
  <img src="lab3/trans_fall_%281.0-0.8%29.png" width="800" alt="Fall delay measurement with a zoom window">
</p>

| Reading | Time | Level |
|---|---|---|
| Input rises through 0.9 V | **4.04957 ns** | 0.8985 V |
| Output falls through 0.9 V | **4.33333 ns** | 0.8985 V |

```text
Fall delay = 4.33333 ns − 4.04957 ns = 0.28376 ns ≈ 284 ps
```

> **Optional, without cursors:** add these lines in the `.control` block after `run`. They should print about 0.333 ns and 0.284 ns. If ngspice reports an error, keep the cursor method above.
>
> ```text
> meas tran t_rise TRIG v(in) VAL=0.9 FALL=1 TARG v(out) VAL=0.9 RISE=1
> meas tran t_fall TRIG v(in) VAL=0.9 RISE=2 TARG v(out) VAL=0.9 FALL=2
> ```

---

## Step 7: Results and Interpretation

| Quantity | Measured | Note |
|---|---|---|
| **Vm** | about **0.88 V** | Estimated from the cursor readout (Step 2) |
| **Rise delay** | about **333 ps** | PMOS charging 50 fF |
| **Fall delay** | about **284 ps** | NMOS discharging 50 fF |
| **Rise / Fall** | about **1.17** | |
| **Wp / Wn** | 2.33 | |

**Link to the theory:**
- With the PMOS 2.33 times wider than the NMOS, the rise and fall delays are within about 17% of each other. In the course example, Wp with equal widths gave a rise delay about 2 times the fall delay, and about 2 times Wn/Ln gave nearly equal delays (80 vs 76 ps).
- Vm (about 0.88 V) sits very close to Vdd/2 (0.9 V), as the theory predicts for a PMOS that is wider than the NMOS.
- The absolute delays here (hundreds of ps) are larger than the course example (tens to 148 ps) because this lab uses a **50 fF** load, 5 times the 10 fF in the course deck. Delay grows with the load.
- A small PMOS width increase would close the remaining 17% gap. That is an optional experiment: change `w` on `XM1`, re-run and re-measure.

---

## Lab Summary

- The same transistor models from Days 1 and 2 were combined into a CMOS inverter.
- The **VTC** has a sharp, high-gain transition, and **Vm ≈ 0.88 V** is close to Vdd/2.
- The **transient** simulation gave a rise delay of about **333 ps** and a fall delay of about **284 ps** at the 50% points.
- A PMOS about 2.33 times wider than the NMOS gives nearly balanced switching, as the theory in the [main README](../README.md#day-3-cmos-inverter-switching-threshold-and-delay) predicts.

**Next:** Day 4, noise margin.
