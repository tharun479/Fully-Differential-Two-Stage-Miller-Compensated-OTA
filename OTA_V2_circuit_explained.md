# How the OTA_V2 circuit works

A fully-differential two-stage Miller OTA with an on-chip bias generator, designed in SCL 180 nm (`ts18sl`), VDD = 1.8 V, CL = 1 pF per output.

This document explains the circuit from the top down: what each block does, why it is built that way, how the numbers come out, and why particular devices were chosen. The schematics it refers to are in `report/schematics/` (`sch_top.png`, `sch_bias.png`, `sch_tb.png`); the device names used here (M1–M9, MC1–MC5, MB, MNM, MBP …) are the ones on those sheets. Appendix A maps them to the instance names in your Cadence schematic.

---

## 1. What the circuit has to do

| Requirement | Value |
|---|---|
| Differential DC gain A0 | 72 dB (≈ 4000 V/V) |
| −3 dB bandwidth | 100 kHz |
| Phase margin | > 60° |
| Load | 1 pF on each output |
| Supply | 1.8 V |
| Robustness | roughly constant over 5 process corners × 8 temperatures × 3 supplies, and Monte Carlo |
| Operating region | every transistor in saturation |
| Testbench | inductors from each input to the opposite output |
| v2 rule | no ideal current or voltage sources: the 20 µA bias and the 0.5 V common-mode reference must be generated on chip |

Two numbers follow directly from the spec:

- **Gain–bandwidth product.** For a single dominant pole, GBW = A0 · f−3dB = 4000 × 100 kHz ≈ **400 MHz**. The unity-gain frequency (UGF) must therefore be about 400–450 MHz.
- **Gain per stage.** 72 dB is too much for one stage in 180 nm at reasonable lengths (one stage gives roughly 30–40 dB), so two stages of about 36 dB each are used.

---

## 2. Block diagram

```
          ┌────────────────────── OTA_V2 (top cell) ──────────────────────┐
 vinp ──► │ Stage 1: PMOS diff pair M1/M2  ──x1/x2──►  Stage 2: NMOS CS    │──► voutp
 vinn ──► │          tail M5, loads M3/M4              M6/M7, loads M8/M9   │──► voutn
          │            ▲ cmfb                 Rz–Cc Miller compensation    │
          │            │                                                   │
          │   CMFB amplifier MC1–MC5  ◄── cms ◄── Rcm/Ccm averaging ◄──────┤
          │            ▲ vcm                                               │
          │   MB (diode, bus pb) ◄── MNM ◄── dn ─┐                         │
          └──────────────────────────────────────┼─────────────────────────┘
                                                 │
          ┌──────────────── OTA_V2_bias ─────────┴─────────────────────────┐
          │ PTAT β-multiplier ─┐                                           │
          │                    ├─► combiner ─► dn  (Ibias = 20 µA)         │
          │ CTAT Vth/R source ─┘                                           │
          │ PTAT + CTAT currents into Rv ─────────► vcm (0.5 V)            │
          └────────────────────────────────────────────────────────────────┘
```

Signal path: the input pair converts the differential input voltage to a current, the stage-1 loads turn it into a voltage at x1/x2, and the stage-2 common-source devices amplify it again to the outputs.

Support circuits:
- **Compensation** (Rz, Cc) makes the two-stage amplifier stable.
- **CMFB** sets the output common-mode voltage, which nothing else defines in a fully-differential circuit.
- **The bias generator** supplies all currents and the 0.5 V reference.

---

## 3. Stage 1: PMOS differential pair

**Devices.** M1/M2 (60/0.5 µm, 8 fingers), tail current source M5 (30/0.5, 15 fingers), NMOS loads M3/M4 (6.5/0.65, 4 fingers).

**How it works.**
- M5 is a PMOS current source; its gate is on the bias bus `pb`. M5 is 7.5× wider than the reference diode MB (30 vs 4 µm, same L), so it carries 7.5 × 20 µA = **150 µA**.
- That current splits between M1 and M2 (75 µA each at balance).
- A differential input steers current from one side to the other: Δi = gm1·vin,diff/2 on each side.
- M3/M4 are NMOS current sinks whose gate voltage (`cmfb`) is set by the CMFB loop. At the drains x1/x2 the steered current meets the high output resistance (ro1 ∥ ro3), producing a large voltage swing.

**Gain.**

  Av1 = gm1 · (ro1 ∥ ro3)

With ID = 75 µA in moderate inversion (gm/ID ≈ 11 V⁻¹), gm1 ≈ 0.8 mS. Stage-1 gain is roughly 35–40 dB.

**Bulk = source (`tail`).** The PMOS pair sits in its own n-well, and the well is tied to the common source node `tail`. This removes the body effect (Vth does not change with the input common mode) and also removes the well-to-source parasitic from the signal path. Only PMOS can do this in a p-substrate process without a deep n-well. NMOS bulks are the shared p-substrate and must stay at GND.

### 3.1 Why a PMOS input pair with a PMOS current source, instead of an NMOS pair with an NMOS current sink

The tail source is PMOS because the input pair is PMOS. The tail must be the same type as the pair it feeds: a PMOS pair hangs from VDD through a PMOS source, while an NMOS pair would sit on an NMOS sink to GND. So the question is really why the input stage is PMOS. Five reasons, in order of importance:

1. **The input common mode is low (0.5 V).**
   - The testbench's DC feedback makes the input common mode equal the output common mode, which the CMFB sets to vcm = 0.5 V. The low output CM is chosen to give the NMOS second stage room.
   - An NMOS pair with an NMOS tail needs Vin,cm ≥ Vgs,n + Vdsat,tail ≈ 0.65 + 0.2 ≈ 0.85 V, so at 0.5 V the tail sink would be in triode and the pair would barely conduct.
   - A PMOS pair needs Vin,cm ≤ VDD − |Vgs,p| − |Vdsat,tail| ≈ 1.8 − 0.57 − 0.3 ≈ 0.93 V. It works comfortably at 0.5 V, with Vsd of M5 ≈ 0.73 V of headroom: the `tail` node sits at about 1.07 V.
2. **The second stage wants to be NMOS.** NMOS has about 3× the mobility of PMOS, so for the same current and size an NMOS common-source stage gives the largest gm6. gm6 sets the second (non-dominant) pole, p2 ≈ gm6/CL, and therefore the phase margin. An NMOS second stage needs its gate (x1/x2) at about Vgs,n ≈ 0.63 V above ground, which is exactly where the drains of an NMOS-loaded PMOS pair naturally sit. The two stages fit together with no level shifting. With an NMOS input pair, the first-stage outputs would sit near VDD and the second stage would have to be PMOS (slower, lower gm per µA).
3. **Lower 1/f noise.** In this technology, as in most, PMOS devices have a lower flicker-noise coefficient than NMOS (holes are less likely to be trapped at the oxide interface). The input pair dominates input-referred noise, and the integrated noise band (1 Hz–100 kHz) is mostly 1/f, so a PMOS pair directly lowers the 26 µVrms result.
4. **Body-effect-free pair.** As explained above, only the PMOS pair can have bulk tied to its own source without a deep n-well.
5. **Better supply and substrate isolation.** The PMOS tail source sits on VDD inside an n-well, isolated from the noisy p-substrate that every NMOS and the digital ground share.

The same logic applies to M8/M9 (PMOS current-source loads of stage 2) and MC5 (PMOS tail of the CMFB amplifier). They are all PMOS mirrors of the bus `pb`, so one diode (MB) biases every current source in the OTA.

---

## 4. Stage 2: NMOS common-source stage

**Devices.** M6/M7 (92/0.32 µm, 16 fingers) driven by x1/x2; PMOS current-source loads M8/M9 (240/0.5 µm, 24 fingers), gate on `pb`.

**How it works.**
- M8/M9 are 60× MB, so each output branch carries **1.2 mA**.
- M6/M7 convert the stage-1 voltage into current (gm6·vx), and that current flows into ro6 ∥ ro8 at the output.

**Gain.**

  Av2 = gm6 · (ro6 ∥ ro8)

Stage-2 gain is about 35 dB. Together, A0 = Av1 · Av2 ≈ 72 dB (Spectre TT: **72.03 dB**).

**Why these sizes.**
- **M6 L = 0.32 µm** (short) maximises gm6 per unit capacitance at x1. This keeps p2 high (good phase margin) without loading stage 1.
- **M8/M9 L = 0.5 µm** gives enough output resistance for the gain. Their width (240 µm) keeps Vov ≈ 0.3 V so that, with the outputs at 0.5 V, |Vds| ≈ 1.3 V ≫ Vdsat: deep saturation and a large output swing.
- **The second stage takes about 90 % of the power** (2 × 1.2 mA). That current buys a high gm6, which keeps the second pole well above 400 MHz.

---

## 5. Frequency compensation (Rz + Cc)

**The problem.** A two-stage amplifier has two low-frequency poles, one at x1/x2 and one at the outputs. Each contributes up to 90° of phase lag, so with 72 dB of gain the loop would oscillate in feedback.

**Miller capacitor Cc = 300 fF** (from x1 through Rz to the output on each side) does pole splitting:
- Seen from x1, Cc is multiplied by the second-stage gain (Miller effect). This creates a very low dominant pole:

    p1 ≈ 1 / (2π · R1 · Av2 · Cc)   →   f−3dB ≈ **100 kHz**

- The same Cc ties the output node to x1 at high frequency, pushing the output pole up:

    p2 ≈ gm6 / (2π · (CL + Cout,parasitic))   (≈ GHz range)

- Between the two poles the gain falls at 20 dB/decade and crosses 0 dB at

    UGF ≈ gm1 / (2π · Cc)   →   Spectre TT **442 MHz**

  With gm1 ≈ 0.8 mS and Cc = 0.3 pF this is about 420 MHz.

**Nulling resistor Rz = 700 Ω.** Cc also creates a feed-forward path from x1 to the output. That path produces a zero at gm6/Cc in the right half plane, which adds phase lag (like a pole) while raising the gain, which is bad for stability. A resistor in series with Cc moves the zero to

  z = 1 / (Cc · (1/gm6 − Rz))

With Rz > 1/gm6 (1/gm6 is about 100 Ω for 1.2 mA) the zero moves to the left half plane. It then adds phase lead near the UGF, which recovers phase margin. Rz was tuned so the LHP zero sits roughly 1.5–2× above the UGF.

**Result.** PM = **62.2°** at TT (target > 60°).

**What limits PM over PVT.** p2 depends on gm6 and on the drain-junction capacitance of the very wide M6/M8 devices. In fast-NMOS and hot corners the UGF moves relative to p2 and the zero, and PM drops to 57.7° (FF, 125 °C), with 39 of the 120 corners below 60°.

**The trade-off.** More Cc (or a larger Rz) restores the margin everywhere but lowers GBW: the bandwidth drops, or the PM spread widens. The structural fix is a stronger second stage (more gm6 per unit of capacitance).

**Why the PM is lower than a simple hand estimate.** The Cadence PDK cells automatically add drain/source junction area for each finger. These capacitances sit on x1/x2 and on the outputs and lower p2. A hand estimate that counts only CL and the gate capacitances misses them. See section 11 for more on fingers.

---

## 6. Common-mode feedback (CMFB)

**Why it is needed.**
- In a fully-differential amplifier, the differential gain is controlled by the input, but nothing defines the output common mode (CM).
- The outputs sit between two high-impedance current sources: PMOS M8/M9 pushing 1.2 mA, NMOS M6/M7 pulling a current set by x1.
- Any tiny mismatch between those currents, multiplied by the huge output resistance, drives both outputs to a rail.
- A separate feedback loop must measure the output CM and correct it.

**Sensing (`cms`).**
- Rcm1/Rcm2 (200 kΩ each, `rphpoly2t`) connect voutp and voutn to node `cms`, so V(cms) = (Vout+ + Vout−)/2: the output CM.
- For a differential signal, cms is a virtual ground, so the resistors only load the outputs lightly. 200 kΩ is large compared with the ≈ 30 kΩ output resistance, so the loss of differential gain is small.
- Ccm1/Ccm2 (100 fF) bypass the resistors at high frequency. This gives the CMFB loop a fast feed-forward path (without them the 200 kΩ and the MC1 gate capacitance would form a slow pole) and keeps the CM loop stable.

**Error amplifier (MC1–MC5).**
- MC1/MC2 (PMOS pair, bulk = `ctail`, tail MC5 = 40 µA) compare V(cms) with vcm (0.5 V from the bias generator).
- MC3 (diode on `cmfb`) and MC4 (diode on `c2`) are the loads. MC3 is also the master of a current mirror whose slaves are M3/M4: the gate voltage of M3/M4 *is* `cmfb`.

**Loop polarity (negative feedback):**
1. The outputs drift up, so cms rises above vcm.
2. Less current flows in MC1 and more in MC2.
3. With less current in diode MC3, V(cmfb) falls.
4. M3/M4 sink less current, so x1/x2 rise (M1/M2 still deliver 75 µA each).
5. M6/M7 sink more current.
6. The outputs come back down.

**Systematic CM error.**
- The loop forces cms ≈ vcm, apart from the offset of the CMFB pair.
- That offset depends on how well the M3/M4 : MC3/MC4 current ratio matches the M5 : MC5 ratio.
- In Spectre, M3/M4 are 4 narrow fingers (1.625 µm) and MC3/MC4 a single 1.85 µm device. Narrow-width effects make the ratio slightly off, so Vout,cm = 0.487 V against vcm = 0.506 V (about −20 mV).
- This is harmless here: every device keeps its saturation margin.

---

## 7. The bias bus: MB and MNM

**MB** (PMOS diode, 4/0.5) sits at the top of the OTA. MNM (NMOS, 4/1, gate = `dn` from the bias generator) pulls the on-chip bias current Ibias ≈ 20 µA out of it. MB's gate/drain node is the bias bus `pb` (≈ 1.07 V at TT).

**Every PMOS current source in the OTA mirrors MB** (same L = 0.5 µm, width ratio = current ratio):

| Device | W (µm) | Ratio to MB | Current at TT |
|---|---|---|---|
| M5 (tail) | 30 | 7.5 | 150 µA |
| M8, M9 (stage-2 loads) | 240 each | 60 | 1.2 mA each |
| MC5 (CMFB tail) | 8 | 2 | 40 µA |

So the whole OTA scales with one current, and the bias generator controls that current over temperature.

---

## 8. The on-chip bias generator (OTA_V2_bias)

### 8.1 What it must produce
1. **Ibias ≈ 20 µA**, deliberately **decreasing with temperature** (≈ −2500 ppm/°C). Section 8.5 explains why.
2. **vcm ≈ 0.5 V**, nearly independent of temperature, for the CMFB.

There are no ideal sources: everything comes from transistor physics and on-chip resistors. The generator combines a PTAT current (rises with T) and a CTAT current (falls with T).

### 8.2 PTAT current: β-multiplier (constant-gm cell)

**Devices.** MBP/MBD (PMOS mirror, 4/0.5), MBN1 (NMOS diode, 4/1), MBN2 (NMOS, 16/1, i.e. K = 4 × MBN1), Rs = 4.68 kΩ (`rpmpoly2t`) in MBN2's source.

**How it works.**
- The PMOS mirror forces equal currents in both branches. MBN2 is 4× wider than MBN1, so it needs less Vgs for the same current.
- The difference appears across Rs:

    Vgs(MBN1) − Vgs(MBN2) = I · Rs

- Solving the square law gives

    I = 2 / (μn·Cox·(W/L)1 · Rs²) · (1 − 1/√K)²

  The current depends only on Rs and device ratios, not on VDD or Vth.
- The current rises with temperature because the mobility μn ∝ T^(−1.5) appears in the denominator. Simulated slope: about +4000 ppm/°C.
- This cell also makes gm of MBN1 ≈ constant over process: gm = 2(1 − 1/√K)/Rs.

**Start-up (MS1, MS2, MS3).**
- The β-multiplier has a second stable state with zero current (every device off).
- MS3 is a very weak PMOS (0.42/10, gate = GND). If `nb` is low (no current), MS2 is off and MS3 pulls node `su` high.
- `su` turns on MS1, which connects `pp` to `nb`. That forces current into the loop and it starts.
- Once running, `nb` ≈ 0.61 V turns MS2 on hard. MS2 pulls `su` to about 15 mV, which switches MS1 off.
- So in normal operation MS1 is off, and MS2/MS3 are a switch and a weak pull-up in triode. These are the expected "not saturated" devices.

### 8.3 CTAT current: Vth-referenced self-biased source

**Devices.** MPR1/MPR2 (PMOS mirror, 32/1), MR1 (NMOS, 12.5/1), MR2 (NMOS follower, 40/0.5), RR = 25.6 kΩ (`rpmpoly2t`).

**How it works.**
- MR1's gate is on node `rb`, the top of RR. MR2 is a source follower driving `rb`, with its gate on `ra`, the drain of MR1.
- The loop settles where MR1 carries the mirror current I, so V(rb) = Vgs(MR1) at that current. The current in RR, which is MR2's current mirrored by MPR2 back into MPR1, is then

    I = Vgs(MR1) / RR ≈ (Vth + small Vov) / RR = 0.51 V / 25.6 kΩ ≈ 20 µA

- Vth falls by about 1–2 mV/°C and the poly resistor has a very small temperature coefficient, so I falls with temperature: about −1200 ppm/°C.
- MR2 is wide and runs in weak inversion (Spectre region 3). That is intended: it only needs to buffer.
- The current is almost independent of VDD (Vth and RR only).

**Start-up (MT1, MT2, MT3)** works the same way as in the PTAT cell:
- With no current, `rb` = 0, MT2 is off, and weak pull-up MT1 lifts `tu`.
- MT3 then pulls `pc` (the PMOS mirror gate) down, turning on the mirror.
- Once running, `rb` ≈ 0.51 V turns MT2 on, `tu` drops to about 40 mV, and MT3 turns off.

### 8.4 Combiner: shaping the temperature coefficient

**Devices.** MPC (PMOS, 39.92/1, mirrors MPR2), MNP (NMOS, 1.2/1, mirrors MBN1), MND (NMOS diode, 4/1), and MNM in the OTA (mirrors MND).

**How it works.**
- MPC is 1.248× MPR2, so it sources 1.248 · I_CTAT into node `dn`.
- MNP is 0.3× MBN1, so it sinks 0.3 · I_PTAT from `dn`.
- The difference flows into the diode MND:

    Ibias = 1.248 · I_CTAT − 0.3 · I_PTAT ≈ 25 µA − 6 µA ≈ 20 µA

- MNM (same size as MND) copies it into MB.
- Subtracting a little PTAT current from a scaled-up CTAT current makes the slope more negative than the CTAT cell alone. The result is about −2500 ppm/°C: 23.7 µA at −40 °C, 19.3 µA at 27 °C, 13.5 µA at 125 °C (Spectre PVT).

### 8.5 Why the bias current should fall with temperature

- With a constant bias current, rising temperature lowers mobility. That lowers gm1 (so UGF falls) and changes ro, so A0 and f−3dB = UGF/A0 would both drift.
- Simulation showed that a bias falling at about −2500 ppm/°C balances the two effects:
  - A0 still drops with temperature (76 dB cold → 70 dB hot);
  - f−3dB stays in a band around 100 kHz (79–114 kHz over all 120 corners);
  - the spec asks for results "approximately consistent" over PVT.
- A constant-gm (pure PTAT) bias was tried first. It made f−3dB swing from about 39 to 294 kHz.

### 8.6 Common-mode reference vcm

**Devices.** MPV (PMOS 16/1, mirrors the CTAT mirror: 0.5 · I_CTAT), MPP (PMOS 0.6/0.5, mirrors the PTAT mirror: 0.15 · I_PTAT), Rv = 36.6 kΩ (`rpmpoly2t`) to GND.

  vcm = Rv · (0.5 · I_CTAT + 0.15 · I_PTAT) ≈ 36.6 kΩ × 13.6 µA ≈ 0.50 V

The CTAT and PTAT drifts are weighted so they cancel, so vcm stays within 0.49–0.55 V over all 120 corners. It sets the input and output common mode of the OTA.

---

## 9. The testbench (OTA_V2_tb) and why it uses inductors

```
 Vd (ac 1) ─► E0 (×+0.5) ─► C0 = 1 F ─► vinp ──┬──► OTA ──► voutp ──┬── CL0 = 1 pF
                                              └── L0 = 1 GH ── voutn │
          └► E1 (×−0.5) ─► C1 = 1 F ─► vinn ──┬──► OTA ──► voutn ──┼── CL1 = 1 pF
                                              └── L1 = 1 GH ── voutp ┘
```

### 9.1 The problem the inductors solve
- To measure open-loop gain, the amplifier must have no feedback at the signal frequency. But an open-loop amplifier with 4000 V/V of gain has no well-defined DC operating point.
- An input offset of 1 mV becomes 4 V at the output, so in simulation (and in reality) the outputs slam into a rail. The "open-loop gain" measured there is that of a saturated circuit, not the real one.
- The inputs also need a DC common-mode voltage from somewhere, and in v2 no ideal voltage source may provide it.

### 9.2 How the inductors fix it
An inductor has impedance jωL: zero at DC, enormous at signal frequencies.

- **At DC**, L0 and L1 are short circuits.
  - Each input connects directly to the opposite output (vinp to voutn, vinn to voutp). That is negative feedback for a fully-differential amplifier, because voutn moves opposite to vinp.
  - The OTA becomes a unity-gain buffer at DC. The loop drives the differential output (and thus the offset) to about 0, and makes the input common mode equal the output common mode, which the CMFB holds at vcm ≈ 0.5 V.
  - So the DC operating point is exactly the one the OTA will see in a real closed-loop application, and every transistor is correctly biased.
- **At AC**, L = 1 GH has |Z| = 2π · f · 1 GH = 6.3 GΩ already at 1 Hz, so the feedback path is effectively open. The capacitors C0/C1 = 1 F (|Z| = 0.16 Ω at 1 Hz) pass the AC drive from the sources straight to the inputs.
  - The input divider (L to the output versus C to the source) has its corner at 1/(2π√(LC)) = 1/(2π√(1e9 · 1)) ≈ 5 µHz, far below the 0.1 Hz start of the sweep.
  - Over the whole sweep, the measured (voutp − voutn)/(vinp − vinn) is the true open-loop gain.
- The 1 F capacitors also block DC from the sources, so the sources never fight the feedback that sets the DC point.

### 9.3 Differential drive
- One AC source Vd (dc 0, ac 1) drives two ideal VCVS with gains +0.5 and −0.5. The inputs get exactly +vd/2 and −vd/2: purely differential, no common-mode component.
- The noise analysis uses Vd as the input source, so Spectre refers the output noise back to a differential input voltage.

### 9.4 What this means for the results
- A0, f−3dB, UGF and PM are read from the open-loop transfer function with the OTA biased exactly as in closed loop.
- Offset shows up as voutp − voutn at DC divided by the DC loop gain (≈ 1). That is why the Monte Carlo "output offset" (σ = 3.8 mV) is effectively the input-referred offset.

---

## 10. Why PDK resistors and capacitors (`rpmpoly2t`, `rphpoly2t`, `cmim_sq`) instead of analogLib `res`/`cap`

analogLib `res` and `cap` are ideal mathematical elements. They are fine in a testbench (the 1 F capacitors, the load capacitors, the 1 GH inductors are ideal on purpose), but they cannot be part of the circuit that is fabricated:

| Issue | analogLib `res` / `cap` | PDK `rpmpoly2t` / `rphpoly2t` / `cmim_sq` |
|---|---|---|
| Can be fabricated / has a layout | No (no physical layer, no pcell) | Yes: parameterised layout cell (poly + silicide block + contacts; MIM top plate on the top metals) |
| LVS | No device to match. Calibre extracts the layout as a `rpmpoly2t` and finds nothing in the schematic | Same device on both sides, compared by w, l and segment count |
| Value from geometry | You type any value, even one that is impossible to draw | Value computed from w, segment length and number of segments using the real sheet resistance, contact and end resistance |
| Temperature coefficient | 0 | Real TC (`rpmpoly2t` −86 ppm/°C; `rphpoly2t` −987 ppm/°C) |
| Process corners and Monte Carlo | Not affected | Corner sections and `agauss` mismatch in the model (Pelgrom-type, depending on w·l) |
| Parasitics | None | Model and layout include contact resistance and plate/area capacitance; PEX extracts the rest |

### 10.1 Why each particular PDK device

- **`rpmpoly2t`** (P+ poly, about 310 Ω/sq, very low TC) for **Rs, RR, Rv, Rz**.
  - The bias currents are defined by resistors: I_PTAT ∝ 1/Rs², I_CTAT = Vgs/RR, vcm = I·Rv. A resistor TC would add directly to the temperature behaviour.
  - Its TC (−86 ppm/°C) is negligible next to the deliberate −2500 ppm/°C, so the designed temperature shaping comes from the transistors as intended.
  - Rz needs a well-controlled value relative to 1/gm6.
- **`rphpoly2t`** (high-resistance poly, about 1 kΩ/sq) for **Rcm1/Rcm2 = 200 kΩ**.
  - 200 kΩ in `rpmpoly2t` would be about 650 squares long. High-res poly needs about 3× fewer squares, so far less area and parasitic capacitance.
  - Its large TC does not matter here: both resistors are identical and only their ratio (the average of the two outputs) matters, and the value only has to stay much larger than the output resistance.
- **`cmim_sq`** (metal–insulator–metal, about 1 fF/µm², square) for **Cc and Ccm**.
  - **Linear.** Very small voltage coefficient (20 ppm/V), unlike a MOS gate capacitor whose value changes with bias.
  - **Stable.** Tight value control and low TC, so the Miller pole (and therefore f−3dB and PM) does not drift.
  - **Low parasitics.** It is built on the top metal layers, so its bottom-plate parasitic to substrate is small. Orientation still matters: the PLUS (top) plate is placed on the high-impedance side (z1/cms) so the bottom-plate parasitic lands on the low-impedance output node.

**Simulation note.**
- The PDK model files describe these three devices with a voltage-dependent value. Spectre turns that into behavioural sources that need a compiler (error VACOMP-1008 in the lab installation).
- `cadence/scl_passives_linear.lib` is a copy of the same models with only the tiny voltage coefficients removed (below 0.02 % effect).
- The devices are still the real PDK cells for schematic, layout and LVS; only their simulation model is linearised.

---

## 11. Why number of fingers (nf) instead of the multiplier (m)

Every wide transistor is entered as **one device with nf fingers** and m = 1. For example, M8 = 240 µm total, nf = 24, so each finger is 10 µm. It is not entered as a 10 µm device with m = 24. Both give the same total W/L, but they are not the same circuit.

### 11.1 What the two parameters mean
- **m (multiplier)** places m complete, separate transistors in parallel. Each has its own source and drain diffusion with its own contacts and its own diffusion "ends".
- **nf (fingers)** draws one transistor whose gate is split into nf parallel poly stripes. **Adjacent fingers share a diffusion region**: S D S D S… Each internal source or drain strip serves two gates.

### 11.2 Why fingers here
1. **Less junction capacitance on the signal nodes.**
   - With shared diffusion, an nf-finger device has about nf/2 drain strips instead of nf separate drains. Drain area and perimeter (AD, PD) are roughly halved compared with m separate devices.
   - The drains of M6/M7/M8/M9 are the outputs, and M1/M2/M3/M4 drains are x1/x2. These capacitances set the second pole and therefore the phase margin. Section 5 showed that diffusion capacitance alone costs about 6° of PM; with m instead of nf it would be roughly doubled.
2. **Matches the layout exactly, so LVS is clean.**
   - The layout draws each wide device as interdigitated or common-centroid fingers with shared diffusion. Calibre recognises a multi-finger structure as one device of total width W with nf fingers.
   - With nf in the schematic, the comparison is device for device: W, L and nf all match.
   - With m, LVS has to reduce parallel devices before it compares. That works only if the extracted widths add up exactly, and it hides finger-count mistakes.
3. **The simulation includes the real layout effects.**
   - The PDK CDF uses nf to compute AD/AS/PD/PS (with sharing) and finger-dependent parameters. Narrow-finger effects (Vth and mobility change for narrow W) are evaluated at the real finger width.
   - That is why the pre-layout Spectre run already showed the −20 mV CMFB offset (section 6) and the lower PM (section 5). With m and an unrealistically wide single device, the pre-layout results would be optimistic and would only be corrected after PEX.
4. **Matching.**
   - Fingers of matched pairs (M1/M2, M3/M4, M6/M7, M8/M9, the mirrors) can be interleaved in common-centroid patterns (ABBA…). Process gradients then cancel, which is what keeps the Monte Carlo offset σ at 3.8 mV.
   - A long single finger cannot be interleaved.
5. **Gate resistance and model validity.**
   - A single 240 µm finger would have large distributed poly gate resistance, adding noise and a pole.
   - The models are characterised for finger widths up to about 100 µm.
   - 10 µm fingers keep gate resistance negligible and each finger inside the model's validity range.
6. **Area and aspect ratio.** Folding a 240 µm device into 24 × 10 µm gives a compact, near-square block instead of a 240 µm-long strip.

m is still the right choice for *identical separate devices that must be physically apart*, for example unit cells spread across an array. In this design every device is a single, folded transistor, so m = 1 everywhere.

---

## 12. Operating point at TT (tt_18, 27 °C, 1.8 V)

Node voltages (design values, used as Spectre node set):

| Node | V | Node | V | Node | V |
|---|---|---|---|---|---|
| vinp / vinn | 0.500 | pb | 1.067 | pp | 1.067 |
| voutp / voutn | 0.500 (Spectre: 0.487) | tail | 1.068 | nb | 0.609 |
| x1 / x2 (stage-2 gates) | 0.627 | ctail | 1.113 | pc | 1.242 |
| z1 / z2 | 0.627 | cmfb / c2 | 0.669 | ra | 1.053 |
| cms | 0.500 | vcm | 0.500 (Spectre: 0.506) | rb | 0.512 |
| dn | 0.606 | rs | 0.094 | su / tu | 0.015 / 0.042 |

Branch currents: tail 150 µA (75 µA per input device), 1.2 mA per output branch, CMFB tail 40 µA, PTAT 20 µA, CTAT 20 µA, Ibias 20 µA (Spectre 19.26 µA). Total power: 4.90 mW (Spectre).

Expected saturation-check result (Spectre `region`; confirm with your own DC operating-point printout):
- **Region 2 (saturation):** every signal and bias device.
- **Region 3 (subthreshold):** MR2, by design (Vds ≫ 4kT/q, so it is effectively saturated).
- **Start-up devices:** MS1/MT3 off (region 0); MS2/MT2/MS3/MT1 in triode (region 1). This is their job after start-up.
- **Dummies:** off.

---

## 13. Results summary (Spectre, pre-layout)

| Metric | Target | TT | PVT (120 corners) | Monte Carlo (2000 runs, μ ± σ) |
|---|---|---|---|---|
| A0 | 72 dB | 72.03 dB | 69.7 – 76.2 dB | 72.01 ± 0.84 dB |
| f−3dB | 100 kHz | 100.1 kHz | 79 – 114 kHz | 101.0 ± 12.5 kHz |
| UGF | – | 442 MHz | 283 – 704 MHz | 442 ± 21 MHz |
| PM | > 60° | 62.2° | 57.7 – 64.7° | 62.2 ± 0.64° (min 60.06°) |
| Power | – | 4.90 mW | 3.1 – 6.6 mW | 4.90 ± 0.27 mW |
| Ibias | 20 µA | 19.26 µA | 13.5 – 23.7 µA | – |
| vcm | 0.5 V | 0.506 V | 0.489 – 0.552 V | σ 14.7 mV |
| Vout,cm | 0.5 V | 0.487 V | 0.472 – 0.532 V | σ 17.9 mV |
| Input noise, 1 Hz–100 kHz | – | 26.2 µVrms | 22.2 – 28.0 µVrms | 26.2 ± 0.24 µVrms |
| Input noise density | – | 232 nV/√Hz @ 1 kHz, 24.5 @ 100 kHz, 9.4 @ 10 MHz | – | – |
| Output offset | – | 0 (symmetric) | – | σ 3.8 mV |

Plots: `report/plots/` (Bode, noise, PVT AC/DC/noise, Monte Carlo AC/DC/noise).

**Reading the PVT trends:**
- **A0** falls with temperature (gm·ro falls).
- **UGF** falls with temperature (mobility and the falling bias).
- **f−3dB** = UGF/A0 peaks near 50 °C and stays in 79–114 kHz, which is the purpose of the temperature-shaped bias.
- **PM** is lowest in hot and FF/SF corners.
- **Noise** rises slightly with temperature and is highest in SS, where gm is lowest.

---

## 14. Limitations and next steps

- **PM over PVT.** It is 62.2° at TT and above 60° in every Monte Carlo run, but it drops to 57.7° in 39 of the 120 PVT corners (mainly FF and SF, hot). More Cc and Rz fixes the minimum but costs bandwidth and widens the PM spread. A higher-gm second stage, or less capacitance on x1 and the outputs, is the structural fix.
- **Output CM offset** of about −20 mV from narrow-finger mismatch between M3/M4 and MC3/MC4. Matching the finger widths of the CMFB mirror (or slightly widening M3/M4) removes it.
- **Post-layout.** Routing and junction parasitics from PEX will lower p2 further, so expect PM to fall by a few degrees. Run the extracted view through the same PVT set.

---

## Appendix A: name mapping to the Cadence schematic

OTA_V2 (top cell):

| This document | Cadence | | This document | Cadence |
|---|---|---|---|---|
| M1 / M2 (input pair) | M7 / M8 | | MC1 / MC2 | M14 / M15 |
| M3 / M4 (stage-1 loads) | M5 / M6 | | MC3 (cmfb diode) | M17 |
| M5 (tail) | M2 | | MC4 (c2 diode) | M16 |
| M6 / M7 (stage-2 drivers) | M9 / M10 | | MC5 (CMFB tail) | M13 |
| M8 / M9 (stage-2 loads) | M0 / M4 | | MB / MNM | M11 / M12 |
| Rz1 / Rz2 | R0 / R1 | | Cc1 / Cc2 | C0 / C1 |
| Rcm1 / Rcm2 | R2 / R3 | | Ccm1 / Ccm2 | C2 / C3 |

OTA_V2_bias:

| This document | Cadence | | This document | Cadence |
|---|---|---|---|---|
| MBD / MBP | M0 / M1 | | MR1 / MR2 | M9 / M10 |
| MBN1 / MBN2 | M3 / M2 | | MT1 / MT2 / MT3 | M11 / M12 / M13 |
| MS3 / MS2 / MS1 | M4 / M5 / M6 | | MPC / MNP / MND | M14 / M15 / M16 |
| MPR1 / MPR2 | M7 / M8 | | MPV / MPP | M17 / M18 |
| Rs / RR / Rv | R0 / R1 / R4 | | | |

## Appendix B: final device sizes

W = total width (µm), L (µm), nf = fingers, m = 1 for all.

| Device | Cell | W/L | nf | Device | Cell | W/L | nf |
|---|---|---|---|---|---|---|---|
| M1, M2 | pmos_18 | 60/0.5 | 8 | MBP, MBD | pmos_18 | 4/0.5 | 2 |
| M3, M4 | nmos_18 | 6.5/0.65 | 4 | MBN1 | nmos_18 | 4/1 | 2 |
| M5 | pmos_18 | 30/0.5 | 15 | MBN2 | nmos_18 | 16/1 | 8 |
| M6, M7 | nmos_18 | 92/0.32 | 16 | MPR1, MPR2 | pmos_18 | 32/1 | 8 |
| M8, M9 | pmos_18 | 240/0.5 | 24 | MR1 | nmos_18 | 12.5/1 | 4 |
| MC1, MC2 | pmos_18 | 10/0.5 | 4 | MR2 | nmos_18 | 40/0.5 | 8 |
| MC3, MC4 | nmos_18 | 1.85/0.65 | 1 | MPC | pmos_18 | 39.92/1 | 8 |
| MC5 | pmos_18 | 8/0.5 | 4 | MNP | nmos_18 | 1.2/1 | 1 |
| MB | pmos_18 | 4/0.5 | 2 | MND | nmos_18 | 4/1 | 2 |
| MNM | nmos_18 | 4/1 | 2 | MPV | pmos_18 | 16/1 | 4 |
| MS1 | nmos_18 | 1/0.5 | 1 | MPP | pmos_18 | 0.6/0.5 | 1 |
| MS2 | nmos_18 | 2/0.5 | 1 | MT1 | pmos_18 | 0.42/10 | 1 |
| MS3 | pmos_18 | 0.42/10 | 1 | MT2 / MT3 | nmos_18 | 2/0.5, 1/0.5 | 1 |

| Passive | Cell | Geometry | Value |
|---|---|---|---|
| Rz1, Rz2 | rpmpoly2t | w = 4 µm, 2 × 3.44 µm, series | 700 Ω |
| Rs | rpmpoly2t | w = 2 µm, 2 × 13.815 µm | 4.68 kΩ |
| RR | rpmpoly2t | w = 2 µm, 8 × 19.26 µm | 25.6 kΩ |
| Rv | rpmpoly2t | w = 2 µm, 12 × 18.33 µm | 36.6 kΩ |
| Rcm1, Rcm2 | rphpoly2t | w = 1 µm, 10 × 19.04 µm | 200 kΩ |
| Cc1, Cc2 | cmim_sq | 17.1 × 17.1 µm | 300 fF |
| Ccm1, Ccm2 | cmim_sq | 9.78 × 9.78 µm | 100 fF |

Plus 34 dummy transistors (gate, drain and source tied to the rail or to the neighbouring device's net) at the ends of every matched row in the layout. They keep the outer fingers' surroundings identical to the inner ones.
