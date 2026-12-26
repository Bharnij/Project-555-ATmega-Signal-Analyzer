# Mixed-Signal Data Acquisition & Signal Analyzer PCB

A 2-layer mixed-signal KiCad PCB pairing an **NE555P** timer (`U1`) with an **ATmega328P-P** microcontroller (`U2`) for waveform generation, signal conditioning, ADC sampling, and real-time visualization over an I²C OLED header.

## Board Overview

| Specification | Value |
| :--- | :--- |
| **Dimensions** | 76.35 mm × 58.55 mm |
| **Layers** | 2 layers (`F.Cu`, `B.Cu`), 1.6 mm FR-4 |
| **Core ICs** | `ATmega328P-P` DIP-28 (`U2`), `NE555P` DIP-8 (`U1`) |
| **Conditioning & Tuning** | Dual Bourns 3296W multi-turn trimmers (`RV1`, `RV2`), axial resistors (`R1`–`R5`), disc capacitors (`C1`–`C3`, including `100 nF` decoupling) |
| **Protection & I/O** | Series Schottky diode (`D2`) for reverse-polarity protection, barrel jack input, 4-pin I²C OLED socket, status LED (`D1`), plated test points (`TP1`, `TP2`) |
| **Routing / Vias** | 0.2 mm traces; 0.6 mm / 0.3 mm vias |

## Design Highlights

- **Mixed-Signal Partitioning:** Separates the analog timer/conditioning stage (`NE555P`, trimmers, and RC network) from the digital `ATmega328P-P` sampling and display interface to preserve ADC signal integrity.
- **Reverse-Polarity Protection:** Incorporates an inline Schottky diode (`D2`) on the DC input path to protect the microcontroller and timer against accidental supply reversal.
- **Bench Debugging:** Dedicated `TP1` and `TP2` test points allow direct oscilloscope probing of conditioned/timer signals alongside visual adjustment via `RV1` and `RV2`.

## Design Trade-offs

- **Through-Hole DIP Packages vs. SMD:** Chose socketable DIP-28 (`ATmega328P-P`), DIP-8 (`NE555P`), and through-hole passives/trimmers instead of SMD equivalents. This increases board footprint (`76.35 × 58.55 mm`) and parasitic lead inductance, in exchange for effortless IC swapping, hand soldering, and lab rework.
- **2-Layer Partitioning vs. 4-Layer Split Planes:** Used careful component placement and copper pour zones on 2 layers rather than a 4-layer board with dedicated analog/digital internal planes, balancing ADC noise isolation against low-cost prototyping.
- **Series Schottky Diode (`D2`) vs. MOSFET Ideal Diode:** Implemented reverse-polarity protection with a single Schottky diode instead of a P-MOSFET circuit, accepting a small forward voltage drop (`~0.3–0.4 V`) in favor of minimal part count and fail-safe simplicity.
- **Multi-Turn Trimmers (`RV1`, `RV2`) vs. Fixed Resistors:** Used Bourns 3296W potentiometers for on-board frequency/duty-cycle and conditioning calibration rather than fixed precision resistors, trading minor long-term mechanical drift for flexible bench tuning.

## Gallery

### 3D Render
![Mixed-Signal Analyzer 3D Render](images/signal-analyzer-3d-render.png)

### 2D PCB Layout
![Mixed-Signal Analyzer 2D PCB Layout](images/signal-analyzer-pcb-layout.png)

## Repository Contents

- `Project.kicad_sch` / `.kicad_pcb` / `.kicad_pro` — KiCad schematic, layout, and project files
- `images/` — 3D render and 2D PCB layout screenshots
