# Two-Stage Op-Amp Design using gm/ID Methodology and Common Centroid Layout

EE517 Analog VLSI Lab — Endsem Project, IIT Guwahati (TSMC 180nm)

Design and layout of a two-stage operational amplifier using the gm/ID design methodology, with a common-centroid layout technique applied for device matching. Pre- and post-layout (parasitic-extracted) performance were simulated and compared in Cadence Virtuoso.

## Specifications
- Supply Voltage: 1.8 V
- Slew Rate: ≥ 5 V/µs
- Phase Margin: ≥ 60°
- Load Capacitance: 1 pF
- Gain: ≥ 50 dB
- Gain-Bandwidth Product: ≥ 150 MHz
- Power Consumption: ≤ 1 mW

## Performance Summary (Pre- vs Post-Layout)

| Parameter | Pre Layout | Post Layout | Variation |
|---|---|---|---|
| DC Gain | 60.6303 dB | 58.5168 dB | slight decrease |
| Unity Gain Frequency | 167 MHz | 146 MHz | reduced |
| Phase Margin | 56.61249° | 58.6023° | slightly increased |
| Slew Rate | 176.6 V/µs | 148.998 V/µs | reduced |
| Common Mode Gain | -11.1724 dB | -22.0746 dB | improved |
| CMRR | 67.785 dB | 80.6769 dB | improved |

## Contents
- Schematic design (2-stage op-amp) sized using gm/ID methodology
- Common-centroid layout for the differential pair, current mirrors, and active loads
- DRC/LVS-clean layout, parasitic extraction, and post-layout resimulation
- Full report: [AIC_project.pdf](./AIC_project.pdf)

## Team
- Yuvraj Singh (254102419)
- Aritra Sarkar (254102420)
- Ameya S Moghe (254102404)
- Allen Joseph Jose (254102403)

Department of EEE, IIT Guwahati
