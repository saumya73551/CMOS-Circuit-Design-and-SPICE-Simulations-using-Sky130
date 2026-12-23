# Day 1 Lab: NMOS Id–Vds Simulation (SKY130, tt corner)

[← Back to main README (theory)](../README.md#day-1-nmos-theory-and-id-vds-characteristics)

| | |
|---|---|
| **Device** | `sky130_fd_pr__nfet_01v8`, **W = 5 µm, L = 2 µm** (W/L = 2.5) |
| **Corner / Temp** | tt / 27 °C |
| **Netlist** | `day1_nfet_idvds_L2_W5.spice` |
| **Tool** | ngspice (Ubuntu VM, Oracle VirtualBox) |
| **Output** | Id vs Vds for Vgs = 0 to 1.8 V |

**Lab flow:** Clone → Explore library → Inspect model parameters → Check bins → Write netlist → Simulate → Analyse

---

## Step 1: Clone the Workshop Files

<p align="center">
  <img src="labday1/cloing_command.png" width="800" alt="Cloning the workshop repository">
</p>

```bash
git clone https://github.com/kunalg123/sky130CircuitDesignWorkshop.git
cd sky130CircuitDesignWorkshop/design/
cd sky130_fd_pr/cells/nfet_01v8/
less sky130_fd_pr__nfet_01v8__tt.corner.spice
cd ../../models/
```

| Command | Purpose |
|---|---|
| `git clone` | Downloads the workshop netlists and SKY130 model files |
| `cd .../nfet_01v8/` | NMOS folder with one model file per corner (`tt`, `ff`, `ss`, `sf`, `fs`) |
| `less <file>` | Read a file safely (`q` to quit) |
| `cd ../../models/` | Holds `sky130.lib.spice`, the entry point for all models |

**Result:** 175 objects (about 1.75 MiB) cloned. `design/` holds the Day 1 to Day 5 netlists.

---

## Step 2: Common Library File

<p align="center">
  <img src="labday1/common_library_file.png" width="800" alt="sky130.lib.spice contents">
</p>

```spice
.lib tt
.include "../cells/nfet_01v8/sky130_fd_pr__nfet_01v8__tt.corner.spice"
.include "../cells/pfet_01v8/sky130_fd_pr__pfet_01v8__tt.corner.spice"
.include "all.spice"
```

**Observation:** `sky130.lib.spice` has one section per corner (`tt`, `sf`, `ff`, ...). The `tt` section includes the NMOS and PMOS corner files, the mismatch files and `all.spice`.

**Takeaway:** change `tt` to another corner name in the netlist to re-run at a different corner.

---

## Step 3: NMOS Model Parameters

<p align="center">
  <img src="labday1/model_parameter.png" width="800" alt="NMOS model parameters">
</p>

Found in `sky130_fd_pr__nfet_01v8__tt.corner.spice`.

| Parameter | Value | Links to theory |
|---|---|---|
| `level` / `version` | 54 / 4.5 | BSIM4 model |
| `vth0` | ≈ 0.519 | **Vto**, the threshold voltage |
| `toxm` | 4.148e-9 | Oxide thickness, which sets **Cox** |
| `epsrox` | 3.9 | SiO₂ permittivity |
| `ndep` | 1.7e17 | Channel doping **NA** (affects γ and Vt) |
| `.param l=1 w=1 ... mult=1 nf=1` | defaults | Overridden by the netlist (`w=5 l=2`) |

---

## Step 4: Geometry Bins

<p align="center">
  <img src="labday1/W%26L_differnt_value.png" width="800" alt="Geometry bins for different W and L">
</p>

The header of the `tt.pm3` file states **63 bins**. The screenshot shows **Bin 000 (W = 1.26 µm, L = 0.15 µm)**:

| Parameter | Value |
|---|---|
| `vth0_diff_0` | −0.024441 |
| `u0_diff_0` | −0.0034894 |
| `vsat_diff_0` | 594.41 |
| `nfactor_diff_0` | 0.37668 |

Global values above the bins: `overlap_mult = 0.9642`, `dlc_diff = -.61492e-9`.

**Takeaway:** Bin 000 is a different size from our device, so ngspice picks another bin for W = 5 µm, L = 2 µm.

---

## Step 5: Netlist

<p align="center">
  <img src="labday1/idvsvds_value_tt_case.png" width="800" alt="Day 1 netlist in vim">
</p>

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2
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

| Line | Explanation |
|---|---|
| `.lib "..." tt` | Loads the library at the **typical** corner |
| `XM1 Vdd n1 0 0 ... w=5 l=2` | D = Vdd, G = n1, S = GND, B = GND |
| `R1 n1 in 55` | Gate series resistor, so **Vgs = Vin** (the gate draws no DC current) |
| `.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2` | Inner sweep Vds 0 to 1.8 V (0.1 V step), outer sweep Vgs 0 to 1.8 V (0.2 V step) |
| `.control ... .endc` | `run` starts the sweep, `display` lists vectors, `setplot dc1` selects the DC results |

---

## Step 6: Run the Simulation

```bash
cd ~/sky130CircuitDesignWorkshop/design
ngspice day1_nfet_idvds_L2_W5.spice
```

Then, at the ngspice prompt:

```text
plot -vdd#branch
```

Run it from the `design/` folder, because the `.lib` path in the netlist is relative. `-vdd#branch` flips the sign of the supply current so Id appears positive.

---

## Step 7: Result: Id vs Vds

<p align="center">
  <img src="labday1/IdvsVds_diffvalue_ofvgs.png" width="800" alt="Id vs Vds for different Vgs">
</p>

- **X-axis:** Vds, 0 to 1.8 V. **Y-axis:** Id in µA.
- **Each curve:** one Vgs value (0 to 1.8 V in 0.2 V steps).
- The smaller window is a zoom on the flat region at high Vds.

| Observation | Region | Matches theory |
|---|---|---|
| Lowest-Vgs curves stay near 0 µA | Cutoff / weak inversion | Vgs at or below Vt (about 0.5 V) |
| Steep rise from the origin | Linear | `Id = kn[(Vgs−Vt)Vds − Vds²/2]` |
| Bend in each curve | Pinch-off | Knee at `Vds = Vgs − Vt` |
| Flat plateau | Saturation | `Id = (kn/2)(Vgs−Vt)²` |
| Higher Vgs gives a higher plateau | Saturation | Id grows with `(Vgs − Vt)²` |
| Top curve (Vgs = 1.8 V) | Saturation | About **380 µA** (read visually, approximate) |
| Plateaus nearly flat | Saturation | Small λ because L = 2 µm is long |

---

## Lab Summary

- The workshop files were cloned and the SKY130 library structure was explored (corner, cell, bin).
- A nested DC sweep produced the full family of Id–Vds curves in one run.
- Cutoff, linear, pinch-off and saturation are all visible, with the knee at **Vds = Vgs − Vt**.
- The results match the theory in the [main README](../README.md#day-1-nmos-theory-and-id-vds-characteristics).

**Next:** Day 2, Id vs Vgs and threshold voltage.
