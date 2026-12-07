# KD1 Rev 2.0 — High-Current Dual Brushed DC Motor Driver

![KD1 Rev 2.0 Cover Banner](assets/banner.png)

A compact **60 mm × 40 mm** dual-channel brushed DC motor driver designed in **EasyEDA Pro** for competition robotics and high-torque mobile platforms. Each channel parallels **two `RZ7886` motor driver ICs** over wide copper pours to double current capacity, backed by an **`AOD403` reverse-polarity P-MOSFET**, an **`SMBJ13A` TVS back-EMF clamp**, and a **`2200 µF` bulk electrolytic capacitor**.

---

## Hardware Specifications

| Parameter | Specification |
| --- | --- |
| **EDA Tool** | EasyEDA Pro |
| **Board Dimensions** | 60 mm × 40 mm with 4× corner M3 mounting holes |
| **Layer Stackup** | 2-Layer FR-4 (1.6 mm), 9 copper pour zones, 23 stitched vias, 248 mm tracks |
| **Routing & Parts** | 28 components (all Top-side placement), 19 nets, **0 unrouted** |
| **Driver Stage** | 4× RZ7886 DIP-8 ICs (`M1A/M1B` & `M2A/M2B`, 2 paralleled per channel) |
| **Protection & Filtering** | AOD403 TO-252 reverse-polarity P-MOSFET, SMBJ13A TVS diode, 2200 µF Rubycon bulk cap + 4× 100 nF local decoupling |
| **Interfaces** | 3× KF127-5.0-2P screw terminals (`PWR`, `M1`, `M2`), XH2.54-5P logic input (`CN1`: M1F/M1B/M2F/M2B/GND) |
| **Diagnostics** | 4× 0805 direction indicator LEDs (`M1F`, `M1B`, `M2F`, `M2B`) + 1× power LED (`LED1`) |
| **Validation Status** | **KD1 Rev 2 fabricated and bench-tested** |

---

## System Architecture

![KD1 Rev 2.0 Hardware Block Diagram](assets/block-diagram.png)

---

## Key Design Decisions & DFM Highlights

- **Paralleled Current Sharing:** Pairing two `RZ7886` devices per channel with symmetric output copper pours lowers effective `R_DS(on)` and spreads thermal dissipation across two packages during stall/acceleration surges.
- **Aggressive Inductive Transient Protection:** Motor back-EMF and regenerative voltage spikes are clamped by an `SMBJ13A` TVS diode and absorbed by a centrally placed `2200 µF` low-ESR electrolytic capacitor, complemented by four `100 nF` decoupling capacitors right at the driver pins.
- **Single-Side Assembly Friendly:** All 28 components sit on the Top layer for fast single-pass assembly, while heavy Top/Bottom copper zones stitched with 23 vias minimize parasitic resistance.
- **Instant Bench Diagnostics:** Dedicated forward/reverse LEDs on both channels let engineers verify PWM polarity and logic signals before connecting motors.

---

## PCB Layout, 3D View & Schematic

### 3D Assembly View
![Angled EasyEDA 3D Render of KD1 Rev 2.0](kd1-rev2-vialess.png)

### 2D Copper Layout (EasyEDA Pro)
![KD1 2D PCB Layout](assets/pcb-2d.png)

### Schematic (EasyEDA Pro)
![KD1 Schematic](assets/schematic.png)
