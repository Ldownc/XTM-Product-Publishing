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
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 360
---
flowchart TB
    subgraph TOP["UPPER HYDRAULIC CROWN (Q345B)"]
        PF["120 L Pre-Fill<br/>DN80 Valve"]
        MC["Ø320 Main Cyl<br/>2,000 kN<br/>24.87 MPa"]
        FC["2x Ø100/Ø70<br/>Fast Cyls<br/>200 kN Return"]
        PF -->|"724 L/min"| MC
    end

    subgraph BAY["COMPACTION BAY & 4 COLUMNS"]
        RP["Upper Ram Platen<br/>Bronze Bushings"]
        C4["4x Ø95 Columns<br/>HRC 55-58<br/>SF 5.03x"]
        DIE["Die Set<br/>Fill ≤150 mm<br/>Ecc. R ≤30 mm"]
        MC -->|"2,000 kN"| RP
        FC <-->|"120-150 mm/s"| RP
        RP -->|"±0.015 mm"| DIE
    end

    subgraph BASE["LOWER PEDESTAL & EJECTION"]
        BL["650x650 Bolster<br/>45# Ground"]
        EJ["Ø160 Eject Cyl<br/>500 kN / 160 mm"]
        PD["Q345B Pedestal<br/>6x M24 Anchors<br/>C30 ≥250 mm"]
        DIE -->|"2,000 kN"| BL
        EJ -->|"500 kN"| DIE
        BL --> PD
    end

    PD ==>|"4x M85x3"| C4
    C4 ==>|"Closed Loop"| TOP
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
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 360
---
flowchart TB
    TANK["350 L Main Tank<br/>ISO VG 46<br/>30-45 °C"]
    STR["125 µm Strainer<br/>DN65 (0.67 m/s)"]
    PUMP["22 kW PMSM +<br/>63 cc Gear Pump<br/>≤72 dB(A)"]
    HPF["10 µm HP Filter<br/>31.5 MPa<br/>ALM-035 ΔP"]

    MAN["ISO 7368 Block<br/>26 MPa Relief<br/>Prop. Valves<br/>0.2-0.5 s Bleed"]

    PRE["120 L Crown Tank<br/>DN80 Pre-Fill<br/>724 L/min"]
    FAST["2x Ø100/Ø70<br/>Fast Cyls<br/>120-150 mm/s"]
    MAIN["Ø320 Main Cyl<br/>2,000 kN<br/>350 mm Scale"]
    EJECT["Ø160 Eject Cyl<br/>500 kN<br/>200 mm Scale"]

    COOL["Oil Cooler ≥10kW<br/>25 µm Return<br/>DN40 (1.85 m/s)"]

    TANK -->|"DN65"| STR
    STR --> PUMP
    PUMP -->|"DN25 HP"| HPF
    HPF --> MAN

    MAN -->|"Fast"| FAST
    MAN -->|"24.87 MPa"| MAIN
    MAN -->|"500 kN"| EJECT
    PRE -->|"DN80 Fill"| MAIN
    PRE -.->|"Overflow"| COOL

    MAN -->|"DN40 Ret."| COOL
    COOL -->|"Cooled Oil"| TANK
```

### 4.3 Interactive Vector Schematic — Closed-Loop Electro-Hydraulic Control & `PL e` Safety Loop

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 360
---
flowchart TB
    PWR["380V / 3P / 50Hz<br/>63-80A MCCB<br/>LOTO + ≤4 Ω PE"]

    subgraph SAFE["SAFETY LAYER (PL e / Cat. 4)"]
        SI["Type 4 Curtain<br/>2x E-STOP (NC)<br/>Dual-Hand ≤0.5s<br/>Rear Door Sw."]
        K1["Safety Relay K1<br/>Dual-Ch Cat. 4<br/>≤15 ms Stop"]
        SI --> K1
    end

    subgraph CTRL["IP54 CONTROL & SERVO CABINET"]
        DRV["22 kW Servo Drv<br/>P/Q PID Loop<br/>537-650 V DC<br/>3 kW Brake Res."]
        PLC["Industrial PLC<br/>≤1 ms Scan<br/>32 DI / 24 DO<br/>7-Phase + SPC"]
        HMI["10-Inch HMI<br/>100 Recipes<br/>F-P Curve + CSV<br/>3-Color Beacon"]
        PLC <-->|"P/Q Cmd"| DRV
        PLC <-->|"Telemetry"| HMI
    end

    subgraph FIELD["SENSORS & LINE EXPANSION BUS"]
        SENS["350/200 Scales<br/>0-40 MPa Sensor<br/>PT100 + ΔP Sw."]
        BUS["Modbus/EtherCAT<br/>Feeder + Weigh<br/>6-Axis Robot<br/>LEV/HEPA + MES"]
    end

    PWR -->|"3P Power"| DRV
    K1 ==>|"STO Cut"| DRV
    K1 -->|"ALM-001/002"| PLC
    SENS -->|"4-20 mA"| PLC
    PLC <-->|"8-Sig I/O"| BUS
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
