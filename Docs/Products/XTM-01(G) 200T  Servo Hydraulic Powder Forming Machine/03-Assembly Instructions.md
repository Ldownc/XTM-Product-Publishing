# Assembly Instructions — XTM-01(G) 200T General Purpose Servo Hydraulic Powder Forming Machine

* **Document ID:** `XTM-01G-MAN-03`
* **Revision:** `v1.0`
* **Applicable Equipment:** `XTM-01(G)` — 200T General Purpose Servo Hydraulic Powder Forming Machine
* **Section:** `03 / 11` — Assembly Instructions

---

## 1. Document Scope, Delivery Configurations & Site Readiness

### 1.1 Purpose & Applicable Build Scenarios
This manual governs the complete mechanical erection, structural alignment, hydraulic integration, electrical hookup, and Site Acceptance Test (`SAT`) commissioning of the **XTM-01(G) 200T General Purpose Servo Hydraulic Powder Forming Machine**. It supports both:
* **On-Site Modular Installation:** Uncrating, uprighting, re-assembling modular export sub-assemblies (power pack, overhead pre-fill tank, `IP54` control cabinet, safety curtains), and commissioning at the end-user plant.
* **Full Core Build & Major Overhaul:** Complete mechanical assembly of the stress-relieved `Q345B` frame, `4 × Ø95 mm` guide columns, `Ø320 mm` main cylinder, `Ø160 mm` bottom ejection cylinder, and twin `Ø100 / Ø70 mm` fast-traverse cylinders.

### 1.2 Standard Export Crating & Modular Shipping Breakdown
Because the assembled machine stands `3,450 mm` tall (exceeding standard `40 ft High Cube` container internal door height of `2,585 mm`), international shipments are packed dry (hydraulic oil drained, internal cavities coated with vapor-phase corrosion inhibitor) in one of two configurations:
* **Configuration A (Horizontal Skid Shipment — `40 ft HC` / `20 ft GP`):** Main structural frame secured horizontally (`1,850 × 1,550 × 3,450 mm` envelope rotated `90°`) on an engineered steel-and-timber shipping cradle; overhead pre-fill oil tank, top status beacon, rear power pack, and right-hand `IP54` control cabinet packed in sealed accessory crates.
* **Configuration B (Upright Open-Top / Flat-Rack Shipment):** Main frame upright with top pre-fill tank and beacon detached to reduce shipping height below `2,850 mm`; rear servo-hydraulic power pack and electrical cabinet crated separately or pre-bolted depending on vessel slot clearance.

### 1.3 Pre-Assembly Site Civil & Utility Readiness Checklist

Complete and verify all site prerequisites before scheduling the rigging crew:

| Readiness Category | Mandatory Site Specification | Verification Standard |
| :--- | :--- | :--- |
| **Concrete Foundation** | Reinforced `C30` (`≥ 30 MPa`) industrial slab, minimum **`250 mm`** thick; rated for `~9,300 kg` gross operating load (`~3.24 t/m²` distributed) | Floor flatness `≤ 3 mm` over `2 m` span; zero structural cracks in anchor zone |
| **Overhead Lifting** | Overhead bridge crane or mobile crane rated **`≥ 12,000 kg` (`12T`)**, hook height **`≥ 5,000 mm`** above floor | Valid load-test certificate; clear rigging path from loading bay to pad |
| **Floor Clearances** | Machine footprint `1,850 × 1,550 mm`; maintain **`≥ 1,500 mm`** front operator zone and **`≥ 800 mm`** rear/side ventilation & service clearance | Chalk-line layout marked on floor prior to rigging |
| **Main Electrical Drop** | `380V / 3-Phase / 50Hz` (`±5%` voltage balance; or custom export voltage); dedicated `63 A` or `80 A` MCCB (Type D motor curve) | Supply cable `3 × 16 mm² + 1 × 10 mm² PE` copper; verified earth **`≤ 4 Ω`** |
| **Hydraulic Oil Stock** | Minimum **`400 L`** fresh **ISO VG 46 (`46#`) anti-wear mineral hydraulic oil** (`350 L` tank + `~30–40 L` cylinder/line fill reserve) | Certified clean oil pumped exclusively via `10 µm` transfer filter cart |
| **Cooling & Auxiliary Utilities** | *Water-Cooled:* `15–25 L/min` clean water (`≤ 30 °C`, `0.2–0.4 MPa`); *Air-Cooled:* unobstructed ambient `5–40 °C`; *Compressed Air (if equipped):* `0.5–0.7 MPa` dry air | Isolation shutoff valves and union couplings staged within `2 m` of rear port |
| **Dust Extraction (`LEV`)** | Local exhaust ducting staged above front compaction bay (`HEPA H13/H14` mandatory for `WC-Co` carbide) | Static capture velocity verified prior to dry-powder trials |

---

## 2. Required Assembly Tools, Rigging Hardware & Metrology Instruments

Stage all calibrated tools before uncrating to avoid mid-assembly delays or improvised torque work:

| Tool Category | Required Equipment & Capacity | Primary Assembly Application |
| :--- | :--- | :--- |
| **Heavy Rigging** | `12T` crane, certified spreader bar, `4 × 10T` Grade 80/100 slings/shackles, `15T` heavy machinery skates, `5T` chain hoist (for uprighting tailing) | Uncrating, `90°` uprighting from horizontal cradle, positioning onto anchor pad |
| **Fastening & Torque** | Calibrated torque wrenches (`30–200 N·m`, `150–800 N·m`, `500–1,600 N·m`), `M85×3` hydraulic bolt tensioner (or heavy slogging wrench), metric hex/socket sets (`M6–M30`) | Anchor bolts, frame joints, cylinder flanges, `4 × Ø95 mm` column locknuts |
| **Precision Metrology** | Precision machinist frame level (`0.02 mm/m` sensitivity), `0.01 mm` dial test indicator with magnetic base, `600 mm` Grade 0 granite/steel square, feeler gauge set (`0.02–1.00 mm`), calibrated `2,500 kN` reference load cell (or master pressure gauge `0.25%` class) | Foundation leveling (`≤ 0.20 mm/m`), bolster flatness, ram parallelism, stroke perpendicularity, `SAT` tonnage calibration |
| **Civil & Grouting** | Rotary hammer drill with `Ø28 mm` masonry bit, compressed-air hole blower & nylon brush, chemical anchor resin dispenser, non-shrink precision grout, slotted steel leveling shims (`0.5–10 mm`) | Drilling and setting `6 × M24×300 mm` Grade 8.8 foundation anchors and leveling base |
| **Hydraulic Commissioning** | Portable `10 µm` offline oil filtration transfer cart, clean lint-free wipes, mineral spirits/kerosene wash tray, oil-resistant thread sealant / Viton O-ring grease, hydraulic bleed hose kit | Clean-filling `350 L` ISO VG 46 reservoir, flushing unions, bleeding cylinder air |
| **Electrical & Diagnostics** | Calibrated CAT III `1,000 V` multimeter, `500 V DC` insulation resistance tester (megohmmeter), 3-phase sequence rotation meter, insulated torque screwdrivers, `Ø30 mm` opaque safety light-curtain test rod | Main power verification, PE continuity, insulation check (`≥ 5 MΩ`), safety circuit validation |

---

## 3. Receiving, Uncrating, Rigging & Foundation Anchoring

### 3.1 Receiving & Uncrating Inspection
1. Inspect all shipping crates upon arrival for external impact damage, moisture ingress, or broken shock-watch indicators before signing the carrier receipt.
2. Remove crate top panels and side walls sequentially; cross-check all packed sub-assemblies against the packing manifest (Main Frame, Rear Servo-Hydraulic Power Pack, Right-Hand `IP54` Electrical Cabinet, Overhead Pre-Fill Tank, Top Status Beacon, Dual-Hand Console, `4 × Ø95 mm` Column Protection Sleeves, Spare Seal Kit, and Anchor Kit).
3. Remove anti-corrosion shipping wax from the `650 × 650 mm` lower bolster, upper moving ram platen, and `4 × Ø95 mm` hard-chrome guide columns using **clean mineral spirits and lint-free cotton cloths exclusively**. Never use metal scrapers, wire brushes, or abrasive pads on precision-ground platens or chrome rods.
4. Immediately apply a light coat of clean ISO VG 46 hydraulic oil onto all exposed machined surfaces to prevent flash rust during erection.

### 3.2 Uprighting & Positioning on Foundation Pad
1. **Horizontal-to-Vertical Uprighting (Configuration A Only):**
   * Attach primary `12T` crane hook via spreader bar and `10T` shackles strictly to the **two engineered lifting lugs on the upper hydraulic crown**.
   * Attach a secondary `5T` tailing hoist (or certified forklift counterweight bridle) to the lower base lifting eyes to control base pivot smoothly.
   * Raise the crown smoothly while walking the tailing hoist inward until the press stands vertical on timber cribbing, ensuring zero shock drop on the blue pedestal base. Keep all personnel outside a **`4.5 m`** exclusion radius.
2. **Skating & Final Placement:**
   * Move the upright frame (`~6,400 kg` stripped frame / `~7,800 kg` complete net mass) over the marked foundation footprint using crane hoist or `15T` skates (floor tilt strictly **`≤ 3°`**).
   * Lower gently onto `6` pairs of machined steel leveling wedges/shims positioned directly adjacent to the `6` base anchor-bolt pads.

### 3.3 Foundation Anchoring, Precision Leveling & Grouting
1. Using the base flange anchor holes as a template, mark and drill **`6 × Ø28 mm` holes to `200 mm` depth** into the `≥ 250 mm` `C30` concrete slab (preserving `≥ 50 mm` concrete bottom cover).
2. Clean every drilled hole thoroughly using the blow-brush-blow sequence (compressed air + nylon bottle brush + compressed air) until zero concrete dust remains.
3. Inject certified industrial epoxy/vinylester chemical anchor resin from bottom-up and insert **`6 × M24 × 300 mm` Grade 8.8** threaded anchor studs cleanly with a slow twisting motion. Allow full chemical cure per resin specification (**minimum `24 hours`** at `20 °C`) before applying tension.
4. **Precision Two-Axis Leveling (`≤ 0.20 mm/m`):**
   * Place the `0.02 mm/m` master machinist level directly on the cleaned `650 × 650 mm` lower bolster along the X-axis (left-to-right) and Y-axis (front-to-back).
   * Adjust the `6` paired steel leveling shims under the base flange until both X and Y readings sit within **`≤ 0.20 mm/m`** (`≤ 0.13 mm` across the `650 mm` bolster) with uniform load contact on all `6` pads (verify with a `0.05 mm` feeler gauge—must not slip under any load pad).
5. Torque the `6 × M24` anchor nuts evenly in a cross-star sequence to **`220–250 N·m`** (anchor-to-concrete torque ceiling—do not apply full steel-on-steel `569 N·m` torque to concrete anchors), then re-verify bolster levelness (`≤ 0.20 mm/m`).
6. Pack non-shrink, high-strength precision cementitious grout continuously beneath the base flange perimeter to eliminate voids and dampen structural vibration during `2,000 kN` decompression. Allow `48 hours` grout cure before full-tonnage `SAT` pressing.

---

## 4. Core Structural Mechanical Assembly & Precision Alignment

*(For pre-assembled modular deliveries, verify Stages 4.1–4.3 fasteners and perform Stage 4.4 geometric inspection directly. For full OEM build or complete structural overhaul, execute Stages 4.1–4.5 in sequence.)*

### 4.1 Lower Pedestal & Bottom `500 kN` Ejection / Floating-Die Cylinder
1. Confirm the welded, thermally stress-relieved **`Q345B` Lower Pedestal** is level (`≤ 0.20 mm/m`) and bolted flush to the `650 × 650 mm` precision-ground lower bolster plate.
2. Inspect the **`Ø160 mm` bore (`500 kN`, `160 mm` stroke) Bottom Ejection Cylinder** rod seal, piston seals, and mounting flange O-ring.
3. Hoist and seat the ejection cylinder concentrically into the lower bolster center bore; torque all `M16 Grade 10.9` flange bolts in cross-star increments (`30%` → `70%` → `100%` = **`230 N·m`**).
4. Mount the lower mechanical stop collar and verify the ejection rod vertical travel is smooth and centered to the bolster bore within **`≤ Ø0.05 mm`**.

### 4.2 Four-Column Guidance (`4 × Ø95 mm`) & Upper Moving Ram Platen
1. Clean the four column seating bores in the lower `Q345B` pedestal and the `M85 × 3` lower threads of all **`4 × Ø95 mm` hardened `45#` steel columns** (`HRC 55–58` hard-chrome plated, `Ra ≤ 0.2 µm`).
2. Thread lower split locknuts onto the column bottoms, insert all four columns vertically into the lower pedestal bores, and snug lower retaining nuts evenly so column shoulders seat squarely on the pedestal datum plane.
3. Lubricate the bronze/composite guide bushings and polyurethane dust wipers inside the **Upper Moving Ram Platen** with clean ISO VG 46 oil. Check bushing-to-column diametral running clearance (`0.04–0.06 mm` target).
4. Using the `12T` crane with a 4-point leveling sling, lower the Upper Moving Ram Platen smoothly over all four `Ø95 mm` columns simultaneously until it rests squarely on two matched `300 mm` steel assembly support blocks placed on the lower bolster. Verify zero binding across the full travel range.

### 4.3 Upper Hydraulic Crown, `Ø320 mm` Main Cylinder & Twin Fast Cylinders
1. Pre-mount the **`Ø320 mm` bore (`2,000 kN`) Main Compaction Cylinder** and the **twin flanking `2 × Ø100 / Ø70 mm` (`200 kN` return) Fast-Traverse Cylinders** into the Upper Hydraulic Crown beam; torque main cylinder flange bolts (`M24 Grade 10.9` to **`780 N·m`**) and fast-cylinder flange bolts (`M16 Grade 10.9` to **`230 N·m`**) in cross-star pattern.
2. Hoist the Upper Hydraulic Crown assembly vertically over the four `Ø95 mm` columns and lower smoothly onto the upper column shoulder collars.
3. Couple the `Ø320 mm` main ram piston rod flange (`M20 Grade 10.9` bolts to **`450 N·m`**) and twin `Ø70 mm` fast-cylinder rod ends (`M16 Grade 10.9` to **`230 N·m`**) squarely onto the Upper Moving Ram Platen.
4. **Four-Column Pre-Tensioning (`M85 × 3` Split Locknuts):**
   * Lubricate `M85 × 3` threads lightly with anti-seize molybdenum disulfide paste.
   * Pre-load all four upper and lower column locknuts in **diagonal cross-star stages** (`25%` → `60%` → `100%`) using a hydraulic bolt tensioner to **`200–250 kN` per column** (or calibrated heavy torque/slogging equivalent **`~2,040 N·m`**), then lock the split-nut clamping cap screws (`M12 Grade 10.9` to **`90 N·m`**).
   * *Structural Verification (Rule #0):* Under peak `2,000 kN` (`500 kN`/column) compaction load, column shank stress is `70.54 MPa` (`5.03×` SF vs `355 MPa` yield) and `M85 × 3` thread root stress is `94.3 MPa` (`3.77×` SF), guaranteeing zero crown lift-off or frame breathing.

### 4.4 Mandatory Geometric Precision Alignment & Sign-Off Table

Measure and record all five geometric accuracy parameters before installing outer enclosure panels:

| Geometric Verification Item | Measuring Method | Locked Acceptance Tolerance | Adjustment Procedure If Out of Spec |
| :--- | :--- | :--- | :--- |
| **1. Base Levelness (X & Y)** | `0.02 mm/m` machinist level on `650 × 650 mm` lower bolster | **`≤ 0.20 mm/m`** | Re-shim under base anchor pads prior to grouting |
| **2. Lower Bolster & Ram Flatness** | Precision straightedge + feeler gauges across both diagonals | **`≤ 0.02 mm`** over `650 mm` | Inspect for burrs/nicks; stone lightly or re-grind platen |
| **3. Ram-to-Bolster Parallelism** | `0.01 mm` dial indicator mounted on upper platen swept at 4 corners of `650 × 650 mm` bolster (at mid-stroke and `BDC`) | **`≤ 0.04 mm`** across `650 mm` | Fine-adjust diagonal `M85 × 3` upper column locknuts in `0.02 mm` increments, then re-torque split clamps |
| **4. Ram Travel Perpendicularity** | `600 mm` Grade 0 square on lower bolster + dial indicator on ram swept across `300 mm` stroke (X-Z and Y-Z planes) | **`≤ 0.03 mm / 300 mm`** | Verify column straightness, bushing clearance, and even upper/lower locknut seating |
| **5. Main-to-Ejection Concentricity** | Dial test indicator sweep between `Ø320 mm` main ram center bore and `Ø160 mm` bottom ejection rod bore | **`≤ Ø0.05 mm`** | Loosen ejection flange bolts, center with feeler/dial indicator, re-torque to `230 N·m` |

### 4.5 Protective Enclosure Panels, Shatter Shields & Compaction-Bay Lighting
1. Bolt the front, side, and upper powder-coated steel sheet-metal guards (standard XTM cream-white/blue or optional OEM charcoal-gray) to the `Q345B` frame rails using `M10 Grade 8.8` bolts (`38 N·m`) with vibration-damping neoprene edge strips.
2. Install the side polycarbonate impact/shatter inspection windows over the front compaction bay and verify rear maintenance doors swing freely and seat cleanly against interlock switches.
3. Mount and wire the `24V DC` sealed `IP65` LED compaction-bay worklight strip inside the upper bay recess.

---

## 5. Hydraulic Power Pack, Pre-Fill Tank & High-Pressure Piping Assembly

### 5.1 Rear Servo-Hydraulic Power Pack & Overhead Pre-Fill Tank Mounting
1. Position the **Rear Sealed Servo-Hydraulic Power Pack** (`22 kW` PMSM servo motor, `63 cc/rev` high-pressure internal gear pump, `350 L` baffled oil tank, proportional valve manifold, `10 µm` pressure filter, `25 µm` return filter) squarely behind the press frame on its anti-vibration elastomer mounting pads. Secure tie-down bolts (`M16 Grade 8.8` to **`165 N·m`**).
2. Verify concentric coupling alignment between the `22 kW` PMSM servo motor shaft and `63 cc/rev` internal gear pump bellhousing (`≤ 0.05 mm` radial runout; flexible spider insert undamaged).
3. Hoist and bolt the **Overhead Pre-Fill Oil Reservoir** (`~120 L` upper gravity buffer tank) and **`DN80` Cartridge Pre-Fill Valve** directly onto the top port of the `Ø320 mm` main cylinder crown (`M16 Grade 10.9` flange bolts to **`230 N·m`** with lightly oiled FKM O-ring seated cleanly in its groove).

### 5.2 Hydraulic Piping Architecture & Verified Flow-Velocity Sizing

Inspect every seamless cold-drawn hydraulic steel pipe (`E235/E355` pickled and phosphated) and 4-wire braided high-pressure hose (`EN 856 4SP / 4SH` rated `≥ 35 MPa` working / `≥ 140 MPa` burst) for internal cleanliness before tightening SAE/DIN O-ring unions:

| Circuit Line | Nominal Size (ID) | Peak Operating Flow | Fluid Velocity (Rule #0 Check) | Fitting / Sealing Standard |
| :--- | :---: | :---: | :---: | :--- |
| **Pump Suction Line** (Tank → `63 cc/rev` Pump) | `DN65` (`~63 mm`) | `126 L/min` | **`0.67 m/s`** *(target `0.6–1.2 m/s`, zero cavitation)* | SAE 4-bolt Code 61 flange + Viton O-ring; strictly vacuum-tight |
| **High-Pressure Main Delivery** (Pump → Manifold → Cylinders) | `DN25` (`~25 mm`) | `126 L/min` (`45 L/min` @ `25 MPa`) | **`4.28 m/s`** peak *(target `3.0–5.0 m/s`)* | SAE Code 62 (`42 MPa` rated) flange / DIN 2353 heavy (`S`-series) |
| **Main Return & Cooler Line** (Manifold → `25 µm` Filter → Tank) | `DN40` (`~38 mm`) | `126 L/min` | **`1.85 m/s`** *(target `1.5–2.5 m/s`)* | SAE Code 61 flange / BSPP bonded-seal union |
| **Overhead Pre-Fill Gravity Feed** (Top Tank → `DN80` → `Ø320` Bore) | `DN80` (`~80 mm`) | `724 L/min` (at `150 mm/s` approach) | **`2.40 m/s`** *(target `≤ 3.0 m/s` gravity fill)* | `DN80` bolted crown flange + FKM O-ring |
| **Pilot Control, Drain & Gauge Lines** | `DN10` (`~10 mm`) | `< 10 L/min` | `< 2.0 m/s` | DIN 2353 `S`-series; route case-drain independently to tank below oil level |

* **Anti-Vibration Clamping Rule:** Clamp all rigid steel pressure pipes with polypropylene hydraulic pipe clamps spaced every **`≤ 800 mm`** and adjacent to every `90°` bend to prevent pressure-pulse fatigue cracking. Never bend high-pressure hoses tighter than their minimum bend radius (`≥ 10 × OD`).

### 5.3 Cooling Circuit Integration
* **Water-Cooled Shell-and-Tube / Brazed-Plate Heat Exchanger:** Connect plant cold-water supply (`15–25 L/min`, `≤ 30 °C`, `0.2–0.4 MPa`) to the lower inlet port and return drain to the upper outlet port (**counter-flow orientation** relative to hot return oil). Install a `40-mesh` inline Y-strainer and solenoid water-saving valve controlled by the HMI oil-temperature sensor (`ON` at `40 °C`, `OFF` at `35 °C`).
* **Air-Cooled Fin-Fan Cooler (Alternative):** Confirm cooler discharge exhaust faces open aisle space (`≥ 800 mm` clearance) and wire the cooler fan motor via dedicated overload relay in the `IP54` cabinet.

### 5.4 Clean-Fill Reservoir Charging Protocol (`350 L` ISO VG 46)
1. Confirm the `350 L` tank drain plug is closed and torqued, and inspect the interior through the cleanout hatch using a flashlight to verify zero shipping desiccant packs, lint, or debris remain inside.
2. **Never pour hydraulic oil straight from new sealed drums into the tank** (unfiltered drum oil typically measures `ISO 4406 20/18/15`, which contaminates proportional valves). Pump **ISO VG 46 (`46#`) anti-wear mineral oil** strictly through a **`10 µm` absolute offline filtration transfer cart** into the fill port until the sight glass reads **85% full** (`~350 L`, leaving headroom for cylinder return volume) and pre-charge the overhead pre-fill tank to its mid-sight-glass mark.

---

## 6. Electrical Cabinet, Sensors, Safety Interlocks & Grounding Integration

### 6.1 Right-Hand `IP54` Cabinet, Status Beacon & Operator Console Mounting
1. Bolt the **Right-Hand `IP54` PLC Control Cabinet** to the right structural side-frame mounts (`M12 Grade 8.8` bolts to **`65 N·m`**), verifying rubber door compression gaskets seal `360°` against conductive metal/carbide dust.
2. Mount the **3-Color Top Status Beacon** (Green/Amber/Red + audible buzzer) onto the upper crown mast and route its armored conduit cleanly into the cabinet top gland plate (using `IP65` cable glands).
3. Bolt the **Dual-Hand Start Pushbutton Console** (`≥ 300 mm` shrouded spacing) and front **`E-STOP`** station onto the operator apron at ergonomic waist height (`~1,050 mm` from floor).

### 6.2 Main Power Feed, Grounding & Insulation Verification
1. Confirm the upstream plant **`63 A` or `80 A` MCCB** is locked `OFF` (`LOTO`).
2. Route copper power cable (**`3 × 16 mm²` phases `L1, L2, L3` + `1 × 10 mm²` green/yellow `PE`** for `380V / 3P / 50Hz`, `~25 kW` total installed / `~47 A` FLA) through the bottom/side `IP65` cable gland into the main rotary disconnect switch terminals (`L1, L2, L3`) and dedicated copper `PE` busbar.
3. Bond the press main `Q345B` frame, rear servo power-pack skid, and `22 kW` PMSM motor frame together to the `PE` busbar using braided `10 mm²` equipotential bonding straps. Verify earth resistance **`≤ 4 Ω`**.
4. **Pre-Energization Megohmmeter Check:** With electronic PLC/HMI and servo inverter inputs isolated per IEC 60204-1, verify motor phase-to-ground and main busbar-to-ground insulation resistance is **`≥ 5 MΩ` at `500 V DC`**.

### 6.3 Closed-Loop Sensor, Valve & Safety Interlock Wiring

| Subsystem | Cable & Routing Standard | Calibration / Alignment Verification |
| :--- | :--- | :--- |
| **Linear Displacement Transducer** (Main Ram & Bottom Ejection) | Shielded twisted-pair (`4 × 0.5 mm²`), grounded at cabinet end only; routed in separate conduit **`≥ 200 mm`** away from `22 kW` PMSM power cables (`U, V, W`) | Mount transducer body vibration-free parallel to column travel (`≤ 0.2 mm` runout over `300 mm` stroke); verify clean linear readout on HMI Screen 4 |
| **Hydraulic Pressure Transducer** (`0–40 MPa`, `4–20 mA` / `0–10 V`) | Shielded instrumentation cable routed in low-voltage signal tray; connected to main cylinder manifold test block | Verify `4.00 mA` (`0.0 MPa`) zero reading at atmospheric pressure and match within `±0.5% FS` against analog `0–40 MPa` gauge |
| **Proportional & Directional Valve Solenoids** (`24V DC`) | Color-coded numbered multi-core harness (`DIN 43650` illuminated Hirschmann connectors with IP65 gaskets) | Verify individual coil continuity and LED illumination on HMI Screen 4 manual output test |
| **Front Safety Light Curtain** (`Type 4 / SIL 3`) | Dedicated shielded safety cable to dual-channel Safety Relay `K1` | Mount emitter/receiver brackets flush on front bay pillars; align optical beams until solid green receiver LEDs lock across full `650 mm` daylight |
| **Dual-Channel `E-STOP` & Rear Door Interlocks** | Hardwired dual normally-closed (`2 × NC`) redundant loops to Safety Relay `K1` | Confirm opening any single channel drops `K1` contactor immediately and latches `ALM-001` / `ALM-002` |

---

## 7. Master Fastener Torque Specification Table

Apply lightly oiled standard industrial friction factor (`K ≈ 0.16`) unless explicitly designated as dry concrete anchor or anti-seize locknut. Always tighten multi-bolt flanges in **three progressive cross-star passes (`30%` → `70%` → `100%`)**:

| Fastener Size | Strength Grade | Assembly Application (`XTM-01(G)`) | Target Torque (`N·m`) | Notes / Verification |
| :--- | :---: | :--- | :---: | :--- |
| **`M10`** | `8.8` / `10.9` | Enclosure guards, sensor brackets, pipe clamps | `38` / `52` | Use threadlocker (`Loctite 243`) on transducer brackets |
| **`M12`** | `8.8` / `10.9` | `IP54` cabinet mounts, `M85×3` split-nut clamps | `65` / `90` | Grade `10.9` mandatory on column split-nut clamps |
| **`M16`** | `8.8` / `10.9` | Power-pack skid (`8.8`); ejection, fast-cylinder & `DN80` flanges (`10.9`) | `165` / `230` | Cross-star tightening; witness-mark paint stripe after final pass |
| **`M20`** | `8.8` / `10.9` | Main ram piston rod coupler, heavy die-bolster T-clamps (`10.9`) | `325` / `450` | Clean mating faces stone-flat before seating |
| **`M24`** | `8.8` (Anchor) | `6 × M24 × 300 mm` chemical foundation anchors (`C30` slab) | **`220–250`** | Torque only after `≥ 24 h` resin cure; re-check levelness |
| **`M24`** | `10.9` (Steel) | `Ø320 mm` main compaction cylinder flange to upper crown | **`780`** | Cross-star 3-stage torque; witness-mark every bolt head |
| **`M30`** | `10.9` | Heavy structural tie-frame joints (if modular split-frame) | **`1,550`** | Calibrated torque multiplier required |
| **`M85 × 3`** | `45#` Locknut | `4 × Ø95 mm` guide column upper & lower pre-load nuts | **`200–250 kN`** *(or `~2,040 N·m`)* | Hydraulic tensioner preferred; verify `≤ 0.04 mm` parallelism after lock |

---

## 8. Phased Commissioning & Site Acceptance Test (`SAT`) Protocol

Execute Phases A through D strictly in order. **Do not skip directly to full-tonnage pressing.**

### Phase A — Unpowered & Control-Voltage (`24V DC`) Loop Verification
1. Keep main `22 kW` servo motor circuit breaker `OFF`; energize `24V DC` control circuit only.
2. Confirm 3-phase incoming line voltage (`380V ±5%`) and verify correct phase sequence (`L1-L2-L3` green phase-relay indicator).
3. Boot the PLC and `10-inch` HMI; verify zero communication errors between PLC, HMI, and servo drive bus.
4. **Safety Interlock Functional Audit:**
   * Depress front `E-STOP` and panel `E-STOP` individually → verify immediate `ALM-001` latch and safety relay drop-out.
   * Pass the `Ø30 mm` test rod through top, middle, and bottom zones of the front safety light curtain → verify immediate `ALM-002` latch.
   * Open rear power-pack maintenance door → verify immediate `ALM-002` door interlock latch.
   * Test Dual-Hand buttons with `> 0.5 s` stagger → verify start command is rejected.

### Phase B — Pump Priming, Air Bleeding & Cold-Oil Circulation
1. Fill the `63 cc/rev` internal gear pump case directly with clean ISO VG 46 oil through its top case-drain port before first rotation (**prevents dry-start scoring**).
2. Switch Mode Key to **`MANUAL`**, close the servo drive breaker, and momentarily bump **`SERVO ENABLE`** (`100 RPM` jog check) to confirm pump shaft rotation direction matches the arrow cast on the pump housing.
3. Run **`LOW-PRESSURE CIRCULATION`** (`3.0 MPa` at `600 RPM`) for **`15 minutes`** while monitoring the sight glass for foaming (foaming indicates suction air leak at `DN65` flange—re-torque immediately).
4. **Cylinder Air-Bleed Procedure:**
   * In **`INCH / SETUP`** mode (`≤ 10 mm/s`, `≤ 3.0 MPa`), cycle the main ram down `250 mm` and back to `TDC` **5 times**, then cycle the bottom `Ø160 mm` ejection cylinder across its full `160 mm` stroke **5 times**.
   * Crack the high-point air-bleed plugs on the `Ø320 mm` main cylinder and twin `Ø100 mm` fast cylinders cautiously (draped with cloth) until clear, bubble-free oil emerges, then re-tighten cleanly.
   * Top up the `350 L` reservoir to **80% sight-glass level** once cylinders are fully primed and homed at `TDC`.

### Phase C — Stepped Pressure Load Test & `2,000 kN` Calibration
1. Center a **certified `2,500 kN`-rated machined steel test compression block** (with calibrated reference load cell or verified steel spacer block covering `≥ 300 × 300 mm` area to keep bolster bearing stress safe) precisely on the `650 × 650 mm` lower bolster centerline.
2. Execute stepped static load-and-hold checks while inspecting every `DN25` flange, cylinder gland seal, and `DN80` pre-fill union with rigid cardboard (never hands):
   * **Step 1 (`25%` — `500 kN` / `6.22 MPa`):** Hold `3 minutes` → verify zero leaks, compare HMI force vs. analog gauge.
   * **Step 2 (`50%` — `1,000 kN` / `12.43 MPa`):** Hold `5 minutes` → verify smooth `DN80` pre-fill valve lock-up and zero cylinder creep.
   * **Step 3 (`75%` — `1,500 kN` / `18.65 MPa`):** Hold `5 minutes` → verify smooth decompression (`0.2–0.5 s`, zero hydraulic hammer).
   * **Step 4 (`100%` — `2,000 kN` / `24.87 MPa`):** Hold **`15 minutes`** → verify pressure drop `≤ 0.3 MPa` during static lock, HMI readout matches reference gauge within **`±0.5% FS` (`±10 kN`)**, and motor current stays within rated `22 kW` PMSM envelope.
   * **Step 5 (Safety Relief & Ejection Test):** Verify mechanical main safety relief valve cracks cleanly at **`26.0 MPa`** and tamper-seal the adjustment screw; verify bottom ejection cylinder reaches **`500 kN` (`24.87 MPa` on `Ø160 mm` bore)** smoothly.

### Phase D — Final Dynamic `SAT` Acceptance Sign-Off Matrix

Run `20` consecutive automated dry/test compaction strokes and record final acceptance values before handing the machine over to Production:

| SAT Acceptance Criterion | Locked Target (`XTM-01(G)`) | Measured Site Value | Pass / Fail |
| :--- | :--- | :---: | :---: |
| **Fast Approach Speed** | `120–150 mm/s` | `[     ] mm/s` | `[ ] PASS` |
| **Full-Load Pressing Speed (at `2,000 kN`)** | `4–9 mm/s` | `[     ] mm/s` | `[ ] PASS` |
| **Fast Return Speed** | `135–150 mm/s` | `[     ] mm/s` | `[ ] PASS` |
| **Position Repeatability (`20` consecutive strokes)** | **`≤ ±0.015 mm`** | `±[     ] mm` | `[ ] PASS` |
| **Pressure Repeatability (`20` consecutive strokes)** | **`≤ ±0.5% FS` (`±10 kN`)** | `±[     ] kN` | `[ ] PASS` |
| **Steady Operating Cycle Rate** | `4–8 strokes/min` | `[     ] SPM` | `[ ] PASS` |
| **Acoustic Noise Level (at `1 m` operator position)** | **`≤ 72 dB(A)`** | `[     ] dB(A)` | `[ ] PASS` |
| **Steady Hydraulic Oil Temp (`2-hour` endurance run)** | **`30–45 °C`** (hard max `55 °C`) | `[     ] °C` | `[ ] PASS` |
| **Zero-Leakage & Safety Interlock Sign-Off** | Zero weeping at `24.87 MPa`; all `E-STOP` & light curtain tests verified | Verified | `[ ] PASS` |

* **Commissioning Engineer Signature:** `[                         ]` | **Date:** `YYYY-MM-DD`
* **Plant Maintenance / EHS Sign-Off:** `[                         ]` | **Date:** `YYYY-MM-DD`
