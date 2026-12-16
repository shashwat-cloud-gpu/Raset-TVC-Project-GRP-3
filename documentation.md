# Class I210 Solid Rocket Motor (3-Segment BATES)

## 1. Dimensions

### Casing & Hardware Allowance
| Parameter | Dimension |
| :--- | :--- |
| **Outer Casing Diameter** | 40.0 mm (1.575 in) |
| **Total Motor Length** | 200.0 mm (7.874 in) |
| **Radial Wall + Liner** | 2.0 mm per side (1.2 mm Al 6061-T6 + 0.8 mm phenolic liner) |
| **Axial Hardware Allowance** | 38.0 mm total (30.0 mm bulkhead/nozzle + 8.0 mm inter-grain spacers) |

### Propellant Grain (BATES)
| Parameter | Dimension |
| :--- | :--- |
| **Grain Type** | Segmented BATES (3 Grains) |
| **Outer Diameter** | 36.0 mm (1.417 in) |
| **Single Segment Length** | 54.0 mm (2.126 in) |
| **Total Propellant Length** | 162.0 mm (6.378 in) |
| **Core Diameter** | 13.2 mm (0.520 in) |
| **Radial Web Thickness** | 11.4 mm (0.449 in) |
| **Inhibited Surfaces** | Outer wall only (segment ends open) |

### Nozzle
| Parameter | Dimension |
| :--- | :--- |
| **Throat Diameter** | 6.73 mm (0.265 in) |
| **Exit Diameter** | 12.70 mm (0.500 in) |
| **Expansion Ratio (Ae / At)** | 3.56 |
| **Throat Length** | 0.0 mm (0.000 in) |
| **Convergence Half-Angle** | 35.0° |
| **Divergence Half-Angle** | 15.0° |
| **Nozzle Efficiency** | 0.85 |
| **Erosion / Slag Coefficient** | 0.0 / 0.0 |

---

## 2. Simulated Performance

| Metric | Value | Metric | Value |
| :--- | :--- | :--- | :--- |
| **Motor Designation** | **I210 (0%)** | **Propellant** | Nakka - KNSB (65/35) |
| **Total Impulse** | 320.78 N·s | **Propellant Mass** | 0.25 kg (0.55 lb) |
| **Burn Time** | 1.50 s | **Volume Loading** | 86.53% |
| **Delivered Isp** | 131.05 s | **Port-to-Throat Ratio** | 3.33 |
| **Average Pressure** | 512.90 psi | **Peak Mass Flux** | 963.2 kg/(m²·s) [1.37 lb/(in²·s)] |
| **Peak Pressure** | 552.20 psi | **Delivered / Ideal Cf** | 1.47 / 1.51 |
| **Initial / Peak Kn** | 291.67 / 320.71 | **openMotor Warnings** | 0 |

Thrust jumps to ~212 N at ignition, peaks at ~231 N around 0.60 s, and holds ~185 N right up to burnout at 1.47-1.50 s. Unlike offset-core grains that lose thrust during a slow sliver tail-off, this 3-segment BATES keeps thrust strictly above 150 N across the entire burn while clearing the 320.01 N·s Class I floor with zero simulation warnings.

---

## 3. Propellant Selection & Feasibility

We used Nakka - KNSB (65% KNO₃ / 35% Sorbitol) instead of baseline KNDX. Replacing dextrose with sorbitol lowers the linear burn rate by roughly 25-30% at moderate pressures, stretching burn time without oversizing the throat. KNSB also burns about 110 K cooler, which reduces thermal wear on the liner and throat, and cures into a tougher grain that is less prone to cracking under pressure. Because KNSB has a flat burn-rate plateau (~7.7 mm/s) and a negative-exponent mesa region between 117 psi and 377 psi, we sized the 6.73 mm throat to hold chamber pressure at 513-552 psi, safely above the unstable zone.

We also looked at fuel-rich KNSB (60/40), burn-rate suppressants like oxamide or calcium carbonate, and epoxy-based RNX-57. Slowing the burn rate further drops specific impulse enough that total impulse falls below the 320.01 N·s Class I limit inside a 40 mm x 200 mm casing, and RNX-57 lacks a validated burn-rate curve without static testing.

**Kanpur Procurement Feasibility:** Both KNSB ingredients are easy to source locally in Kanpur. Dry crystalline D-sorbitol powder (98%+ purity, separate from liquid sorbitol) and lab- or agricultural-grade potassium nitrate (99%+) are available through local chemical wholesalers and scientific suppliers.

---

## 4. Design & Safety Notes

- **Neutral Burn Geometry:** Sizing each BATES segment to 54.0 mm length with an 11.4 mm radial web balances shrinking end-face area against expanding bore area. That keeps Kn tight between 291.67 and 320.71 and avoids both pressure spikes and tail-off losses.
- **Erosive Burning & Structural Margin:** A port-to-throat ratio of 3.33 keeps peak mass flux at 963.2 kg/(m²·s), well under the ~1,400 kg/(m²·s) (2.0 lb/(in²·s)) erosive-burning limit. Peak pressure (552.20 psi) stays safely inside standard 6061-T6 aluminum casing limits with a 1.2 mm wall.
- **Thermal Protection:** Unburned propellant shields the casing wall until final burnout, while a 0.8 mm phenolic liner and graphite throat insert prevent throat erosion over the 1.50 s burn.
- **Impulse vs. Burn-Time Trade-Off:** Inside a 40 mm x 200 mm casing, total propellant mass caps impulse near ~321 N·s, which mathematically limits burn time to ~1.5-2.1 s when holding at least 150 N of thrust. Extending burn time past 3.0 s at >=150 N requires stepping up to a Class J propellant load (~700+ N·s) in a wider, shorter casing (for example, 68 mm OD x 160 mm length).
