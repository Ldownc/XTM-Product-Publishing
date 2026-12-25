# Assembly Design Schematics (Visual) — XTM-01(G) 200T General Purpose Servo Hydraulic Powder Forming Machine

* **Document ID:** `XTM-01G-MAN-07`
* **Revision:** `v1.0`
* **Applicable Equipment:** `XTM-01(G)` — 200T General Purpose Servo Hydraulic Powder Forming Machine
* **Section:** `07 / 11` — Assembly Design Schematics (Visual)

---

## 1. Visual Blueprint Package Index & Drafting Standards

### 1.1 Drawing Suite & Governing Engineering Standards
This document compiles the visual engineering blueprints, orthographic elevations, foundation and worktable layouts, mechanical load-path diagrams, servo-hydraulic schematics, and closed-loop safety architectures for the **XTM-01(G) 200T General Purpose Servo Hydraulic Powder Forming Machine**. All drawings adhere to:
* **ISO 128** — Technical product documentation: General principles of presentation (orthographic projection & line weights).
* **ISO 5457** — Technical product documentation: Sizes and layout of drawing sheets and title blocks.
* **ISO 2768-mK** — General geometrical and dimensional tolerances (`mm` base units unless specified).
* **ISO 1219-1** — Fluid power systems and components: Graphic symbols and circuit diagrams.
* **IEC 60617 / ISO 13849-1** — Graphical symbols for electrical schematics and `PL e / Cat. 4` safety architectures.

### 1.2 Master Visual Blueprint Register

| Drawing Number | Sheet Title | Drawing File Asset (`./assets/schematics/`) | Embedded Vector Schematic | Primary Engineering Use |
| :--- | :--- | :--- | :--- | :--- |
| **`XTM-01G-DWG-01`** | General Arrangement (GA) — Front Cutaway & Right-Side Elevations | `xtm-01g-dwg-01-ga-orthographic.png` | Mechanical Load-Path Diagram (`Sec. 2.2`) | Crane hook-height planning, internal column/cylinder inspection, operator ergonomics |
| **`XTM-01G-DWG-02`** | Foundation Footprint, `6 × M24` Anchor Pattern & Bolster Detail A | `xtm-01g-dwg-02-foundation-plan.png` | Structural Z-Stack & Anchor Datum Matrix (`Sec. 3.2`) | Civil slab layout, `C30` anchor drilling, die-set T-slot centering (`R ≤ 30 mm`) |
| **`XTM-01G-DWG-03`** | Servo-Hydraulic (`ISO 1219`) & Closed-Loop `PL e` Control Blueprint | `xtm-01g-dwg-03-hydraulic-control-schematic.png` | Interactive Hydraulic & Control Vectors (`Sec. 4 & 5`) | Manifold troubleshooting, piping velocity audit, `K1` safety loop commissioning |

---

## 2. Sheet 1 (`XTM-01G-DWG-01`): General Arrangement (GA) Orthographic Blueprint

### 2.1 High-Resolution CAD Engineering Drawing (Front Cutaway & Right-Side Elevation)

![XTM-01(G) General Arrangement Orthographic Blueprint — Front Cutaway and Right-Side Elevation](./assets/schematics/xtm-01g-dwg-01-ga-orthographic.png)

### 2.2 Verified Vertical (`Z-Axis`) Assembly Stack & Datum Elevations

Every vertical structural elevation in **`XTM-01G-DWG-01`** sums cleanly from the `C30` concrete floor datum (`Z = 0 mm`) to the top crown enclosure (`Z = 3,450 mm`):

| Vertical Zone | Elevation Band (`Z`) | Zone Height | Structural / Hydraulic Elements Contained | Critical Datum Tolerance |
| :--- | :---: | :---: | :--- | :--- |
| **Zone 1 — Lower Pedestal** | `0 – 780 mm` | `780 mm` | Stress-relieved `Q345B` blue pedestal, base anchor flange (`6 × M24`), `Ø160 mm` (`500 kN`) bottom ejection cylinder | Base levelness `≤ 0.20 mm/m` (X & Y) |
| **Zone 2 — Lower Bolster** | `780 – 890 mm` | `110 mm` | Normalized `45#` precision-ground bolster (`650 × 650 × 110 mm`) with `M20` T-slots; ergonomic `890 mm` working height | Surface flatness `≤ 0.02 mm` over `650 mm` |
| **Zone 3 — Compaction Daylight** | `890 – 1,540 mm` | `650 mm` | Open forming bay (`300 mm` ram stroke / `350 mm` shut height), Type 4 light curtain (`30 mm` pitch), `8 mm` PC shatter windows | Ram parallelism `≤ 0.04 mm` across `650 mm` |
| **Zone 4 — Upper Moving Ram Platen** | `1,540 – 1,800 mm` | `260 mm` | Stress-relieved `Q345B / 45#` platen, `8 × ZCuSn10Pb1` bronze guide bushings, double-lip `AU` dust wipers, `350 mm` linear scale mount | Travel perpendicularity `≤ 0.03 mm / 300 mm` |
| **Zone 5 — Upper Hydraulic Crown** | `1,800 – 2,450 mm` | `650 mm` | Heavy `Q345B` box crown (`40–70 mm` plates), upper `4 × M85 × 3` column locknuts (`200–250 kN` preload), lower barrel seats | Zero lift-off at `2,000 kN` (`5.03×` col. SF) |
| **Zone 6 — Main & Fast Cylinder Crown** | `2,450 – 2,900 mm` | `450 mm` | Upper `Ø320 / Ø440 mm` forged main cylinder (`2,000 kN`), `2 × Ø100 / Ø70 mm` fast cylinders (`200 kN`), `DN80` pre-fill flange | Concentricity to `Ø160` bore `≤ Ø0.05 mm` |
| **Zone 7 — Overhead Pre-Fill & Rigging** | `2,900 – 3,450 mm` | `550 mm` | `120 L` overhead gravity pre-fill reservoir (`724 L/min`), `10 µm` breather, dual `12T`-rated top lifting lugs | Overall height **`3,450 mm`** exact |

### 2.3 Visual Structural Force-Loop & Mechanical Load-Path Diagram

```mermaid
flowchart TB
    subgraph TOP["UPPER HYDRAULIC CROWN (Q345B, Z = 1,800 to 3,450 mm)"]
        PF["120 L Overhead Pre-Fill Tank + DN80 Valve"]
        MC["Ø320 mm Main Cylinder (2,000 kN @ 24.87 MPa)"]
        FC["Twin Fast Cylinders: 2 x Ø100 / Ø70 mm (200 kN Return)"]
        PF -->|"724 L/min Gravity Fill"| MC
    end

    subgraph BAY["COMPACTION BAY & 4-COLUMN GUIDANCE (Z = 890 to 1,800 mm)"]
        RP["Upper Moving Ram Platen (ZCuSn10Pb1 Bushings)"]
        C4["4 x Ø95 mm Hard-Chrome 45# Columns (500 kN/col, SF 5.03x)"]
        DIE["Multi-Platen Die Set (Max Fill 150 mm, Eccentricity R ≤ 30 mm)"]
        MC -->|"2,000 kN Compaction Thrust"| RP
        FC <-->|"120-150 mm/s Traverse"| RP
        RP -->|"Closed-Loop ±0.015 mm"| DIE
    end

    subgraph BASE["LOWER PEDESTAL & EJECTION BASE (Q345B, Z = 0 to 890 mm)"]
        BL["650 x 650 x 110 mm Precision Ground 45# Bolster"]
        EJ["Ø160 mm Bottom Ejection Cylinder (500 kN, 160 mm Stroke)"]
        PD["Q345B Pedestal + 6 x M24 Anchors on ≥250 mm C30 Slab"]
        DIE -->|"2,000 kN Compression"| BL
        EJ -->|"500 kN Floating-Die / Demold"| DIE
        BL --> PD
    end

    PD ==>|"Closed Tension Reaction Loop (4 x M85x3 Locknuts)"| C4
    C4 ==>|"Zero External Frame Spread"| TOP
```

---

## 3. Sheet 2 (`XTM-01G-DWG-02`): Foundation Footprint, Anchor Pattern & Bolster Detail A

### 3.1 High-Resolution CAD Engineering Drawing (Top Plan & Enlarged Detail A)

![XTM-01(G) Top Plan View, 6xM24 Foundation Anchor Layout and Enlarged 650x650 Bolster Detail A](./assets/schematics/xtm-01g-dwg-02-foundation-plan.png)

### 3.2 Coordinate Reference Table (Origin `X = 0, Y = 0` at Front-Left Pedestal Corner)

| Layout Feature | X-Coordinate (`Left → Right`) | Y-Coordinate (`Front → Rear`) | Envelope / Pitch Spec | Site Installation Requirement |
| :--- | :---: | :---: | :---: | :--- |
| **Overall Machine Footprint** | `0 – 1,550 mm` | `0 – 1,850 mm` | `1,550 × 1,850 mm` (`2.87 m²`) | `~9,305 kg` gross load (`~3.24 t/m²`) on `≥ 250 mm` `C30` slab |
| **Press Structural Pedestal Base** | `0 – 1,150 mm` | `0 – 1,100 mm` | `1,150 × 1,100 mm` | Continuous non-shrink grout perimeter (`≥ 60 MPa`) |
| **Press Centerline (`CL`)** | `575 mm` | `550 mm` | Concentric `Ø320` / `Ø160` axis | Die resultant force within **`R ≤ 30 mm`** (`< 5%` of bolster) |
| **6 × `M24 × 300 mm` Anchors** | `75 mm` & `1,075 mm` | `100`, `550`, `1,000 mm` | `1,000 × 900 mm` bolt rectangle | Drill `Ø28 × 200 mm`; `24 h` resin cure; torque `220–250 N·m` |
| **4 × `Ø95 mm` Guide Columns** | `157.5 mm` & `992.5 mm` | `160 mm` & `940 mm` | `835 × 780 mm` pitch (`740 × 685` clear) | Clears `650 × 650 mm` bolster + side shatter shields |
| **Rear Servo-Hydraulic Power Pack** | `50 – 1,100 mm` | `1,100 – 1,850 mm` | `1,050 × 750 mm` skid | Maintain **`≥ 800 mm`** rear cooler airflow & door clearance |
| **Right-Hand `IP54` Control Cabinet** | `1,150 – 1,550 mm` | `150 – 1,000 mm` | `400 × 850 mm` cabinet | Maintain **`≥ 800 mm`** right door swing & `LOTO` access |
| **Front Operator Safety Perimeter** | `-800 – 2,350 mm` | `-1,500 – 0 mm` | **`≥ 1,500 mm`** front clear zone | Mark floor in safety yellow; stage `LEV / HEPA` hood overhead |

---

## 4. Sheet 3 (`XTM-01G-DWG-03`): Servo-Hydraulic (`ISO 1219`) & Control Architecture Blueprint

### 4.1 High-Resolution CAD Engineering Schematic (Hydraulic Flow & `PL e` Control Loop)

![XTM-01(G) ISO 1219 Servo-Hydraulic Circuit and Closed-Loop PL e Safety Control Schematic](./assets/schematics/xtm-01g-dwg-03-hydraulic-control-schematic.png)

### 4.2 Interactive Vector Schematic — Servo-Hydraulic Circuit (`ISO 1219` Functional Flow)

```mermaid
flowchart LR
    TANK["350 L Main Tank<br/>ISO VG 46 (30-45 °C)<br/>PT100 + Low-Level Float"]
    STR["125 µm Suction Strainer<br/>DN65 (0.67 m/s)"]
    PUMP["22 kW PMSM Servo +<br/>63 cc/rev Internal Gear Pump<br/>0-2,000 RPM | ≤72 dB(A)"]
    HPF["10 µm HP Filter<br/>β10≥200, 31.5 MPa<br/>ΔP Switch (ALM-035)"]

    MAN["ISO 7368 Forged Manifold<br/>26.0 MPa Sealed Relief<br/>NG16/25 Logic + Prop. Valves<br/>0.2-0.5 s Decompression"]

    FAST["2 x Ø100/Ø70 Fast Cyls<br/>120-150 mm/s Approach<br/>200 kN Fast Return"]
    MAIN["Ø320/Ø220 Main Cylinder<br/>2,000 kN @ 24.87 MPa<br/>350 mm Linear Scale"]
    EJECT["Ø160/Ø110 Ejection Cyl<br/>500 kN Floating-Die<br/>200 mm Linear Scale"]
    PRE["120 L Overhead Tank +<br/>DN80 Pre-Fill Valve<br/>724 L/min (2.40 m/s)"]

    COOL["Oil Cooler (≥10 kW) +<br/>25 µm Return Filter<br/>DN40 (1.85 m/s)"]

    TANK -->|"DN65 Suction"| STR
    STR --> PUMP
    PUMP -->|"DN25 HP (4.28 m/s)"| HPF
    HPF --> MAN

    MAN -->|"Fast Traverse"| FAST
    MAN -->|"24.87 MPa Press"| MAIN
    MAN -->|"500 kN Counter/Eject"| EJECT
    PRE -->|"DN80 Gravity Fill"| MAIN
    PRE -.->|"Overflow Return"| COOL

    MAN -->|"DN40 Return"| COOL
    COOL -->|"Filtered Cooled Oil"| TANK
```

### 4.3 Interactive Vector Schematic — Closed-Loop Electro-Hydraulic Control & `PL e` Safety Loop

```mermaid
flowchart TB
    PWR["Main Supply: 380V / 3P / 50Hz (220-480V Opt.)<br/>63-80A Type-D MCCB + LOTO Isolator + ≤4 Ω PE"]

    subgraph SAFE["HARDWIRED SAFETY LAYER (ISO 13849 PL e / Cat. 4)"]
        SI["Safety Inputs:<br/>Type 4 Light Curtain (30 mm)<br/>2x Dual-Ch E-STOP (NC)<br/>Dual-Hand Start (≤0.5 s)<br/>Rear Guard Door Interlocks"]
        K1["Safety Relay K1<br/>Dual-Channel Cat. 4<br/>≤15 ms Hazard Arrest"]
        SI --> K1
    end

    subgraph CTRL["CLOSED-LOOP AUTOMATION & DRIVE LAYER (IP54 CABINET)"]
        DRV["22 kW PMSM Servo Drive<br/>P/Q PID | 537-650 V DC Bus<br/>3 kW Braking Resistor"]
        PLC["Industrial PLC (≤1 ms Scan)<br/>32 DI / 24 DO | 16-bit AI/AO<br/>7-Phase Compaction & SPC Logic"]
        HMI["10-Inch Color Touchscreen HMI<br/>100 Recipes | Live F-P Curve<br/>USB CSV Export | 3-Color Beacon"]
        PLC <-->|"Speed / Torque Ref"| DRV
        PLC <-->|"Recipe & Telemetry"| HMI
    end

    subgraph FIELD["FIELD SENSORS & LINE EXPANSION BUS"]
        SENS["Field Feedback:<br/>350 mm & 200 mm Linear Scales (±0.015 mm)<br/>0-40 MPa Pressure Transmitter (±0.25% FS)<br/>PT100 Oil Temp + Filter ΔP Switches"]
        BUS["Automation I/O Bus (Modbus-TCP / EtherCAT):<br/>Powder Feeder Shoe | Check-Weigher Auto-Fill<br/>6-Axis Robot Pick-Place | LEV/HEPA | MES"]
    end

    PWR -->|"3-Phase Power"| DRV
    K1 ==>|"Hardwired STO Cut"| DRV
    K1 -->|"ALM-001 / ALM-002 Status"| PLC
    SENS -->|"4-20 mA / SSI Feedback"| PLC
    PLC <-->|"8-Signal Handshake"| BUS
```

---

## 5. Blueprint Symbol Legend, Color Coding & Revision Control

### 5.1 Standardized Visual Color & Line Legend Across `DWG-01` to `DWG-03`

| Visual Line / Fill Style | Meaning in `XTM-01(G)` Drawings | Engineering Context |
| :--- | :--- | :--- |
| **Solid Red Line (`#DC2626`)** | High-pressure hydraulic delivery (`DN25`, up to `25 MPa`), hardwired `PL e` safety `STO` cut, or CAD dimension callout | Rated `35 MPa` working piping; `26.0 MPa` relief ceiling; `≤ 15 ms` stop |
| **Solid Blue Line (`#0284C7`)** | Low-pressure return (`DN40`), pump suction (`DN65`), or hydraulic reservoir fluid zone | `350 L` main ISO VG 46 tank; `30–45 °C` cooling circuit |
| **Solid Green Line (`#059669`)** | Gravity overhead pre-fill circuit (`DN80`, `724 L/min`) or floor safety/service clearance envelope | `≥ 1,500 mm` front operator bay; `≥ 800 mm` rear/side access |
| **Blue Dash-Dot Line (`-.`)** | Symmetrical machine centerline (`CL`) and concentric axis datum | `X = 575 mm, Y = 550 mm` (`Ø320` to `Ø160` concentricity `≤ Ø0.05 mm`) |
| **Yellow Highlight (`#FEF08A`)** | Active safety-guarding hardware or bearing wear surfaces | Type 4 light curtain pillars; `ZCuSn10Pb1` tin-bronze guide bushings |

### 5.2 Blueprint Revision & Companion Cross-Reference
* **Companion Specification:** Every physical joint, weld, piping union, terminal strip, and assembly tolerance depicted visually here is itemized line-by-line in **Section 8: Assembly Design Schematics (Text-based) (`08-assembly-design-schematics-text.md`)**.
* **Drawing Revision Control:** All three sheets (`XTM-01G-DWG-01`, `DWG-02`, `DWG-03`) are locked at **`Revision v1.0`** corresponding to the baseline `XTM-01(G)` `200T` (`22 kW` PMSM / `Ø320` main / `Ø160` ejection / `4 × Ø95` column) platform.
