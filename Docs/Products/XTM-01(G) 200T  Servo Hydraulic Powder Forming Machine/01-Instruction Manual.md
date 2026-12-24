# Instruction Manual — XTM-01(G) 200T General Purpose Servo Hydraulic Powder Forming Machine

* **Document ID:** `XTM-01G-MAN-01`
* **Revision:** `v1.0`
* **Applicable Equipment:** `XTM-01(G)` — 200T General Purpose Servo Hydraulic Powder Forming Machine
* **Section:** `01 / 11` — Instruction Manual

---

## 1. Document Scope, Equipment Identification & Intended Use

### 1.1 Purpose of This Manual
This Instruction Manual governs the safe power-up, tooling setup, HMI programming, daily production operation, controlled shutdown, preventive maintenance, and fault diagnostics of the **XTM-01(G) 200T General Purpose Servo Hydraulic Powder Forming Machine**. All machine operators, die-setters, process engineers, and maintenance technicians must read and verify comprehension of this manual before energizing the equipment.

### 1.2 Reference Engineering Standards
The XTM-01(G) control logic, hydraulic circuit design, and structural safety margins are engineered in alignment with:

* **ISO 12100** — Safety of machinery: General principles for design, risk assessment, and risk reduction.
* **ISO 16092-3** — Machine tools safety: Presses — Safety requirements for hydraulic presses.
* **ISO 4413** — Hydraulic fluid power: General rules and safety requirements for systems and their components.
* **IEC 60204-1** — Safety of machinery: Electrical equipment of machines.

### 1.3 Equipment Identification & Locked Technical Envelope

| Parameter Group | Specification | Locked Rating (`XTM-01(G)`) |
| :--- | :--- | :--- |
| **Classification** | Machine Series & Architecture | Floor-mounted enclosed 4-column servo-hydraulic dry-powder compaction press |
| **Force & Pressure** | Nominal Pressing Force | `2,000 kN (200T)`, programmable `200–2,000 kN` |
| **Force & Pressure** | Rated System Working Pressure | `25 MPa` (`24.87 MPa` at rated `2,000 kN` on `Ø320 mm` main bore) |
| **Force & Pressure** | Bottom Ejection / Floating-Die Force | `500 kN (50T)` (`Ø160 mm` bore, `160 mm` stroke) |
| **Force & Pressure** | Fast-Return / Stripping Force | `200 kN (20T)` max via twin `2 × Ø100 / Ø70 mm` side cylinders |
| **Work Envelope** | Main Ram Stroke / Max Fill Depth | `300 mm` ram stroke / `150 mm` maximum powder fill depth |
| **Work Envelope** | Maximum Daylight / Effective Worktable | `650 mm` opening height / `650 × 650 mm` precision-ground bolster |
| **Guidance & Frame** | Internal Column Architecture | `4 × Ø95 mm` hardened `45#` steel (hard-chrome, `HRC 55–58`) inside stress-relieved `Q345B` enclosure (`5.03×` static yield SF at full load) |
| **Control Accuracy** | Position & Pressure Repeatability | `±0.015 mm` (closed-loop linear scale) / `±0.5% FS` (`±10 kN`) |
| **Speed & Cadence** | Approach / Pressing / Return / Cycle Rate | `120–150 mm/s` approach / `4–9 mm/s` full-load pressing / `135–150 mm/s` return / `4–8 strokes/min` |
| **Drive & Utilities** | Servo Motor / Total Installed Load | `22 kW` PMSM servo motor (`~25 kW` total installed with auxiliaries); `380V / 3-Phase / 50Hz` (`220V/415V/440V/480V` optional) |
| **Hydraulics & Noise** | Oil Reservoir / Acoustic Level | `350 L` ISO VG 46 (`46#`) anti-wear hydraulic oil / `≤72 dB(A) at 1 m` |
| **Physical Envelope** | Dimensions (L × W × H) / Net Weight | Approx. `1,850 × 1,550 × 3,450 mm` / Approx. `7,800 kg` |

### 1.4 Intended Use & Prohibited Misuse
* **Intended Use:** Dry-powder uniaxial and bidirectional floating-die compaction of ferrous/non-ferrous sintered metal powders (PM), technical ceramic granules (alumina, zirconia, steatite), and cemented tungsten carbide (WC-Co) powders within rated force (`≤ 2,000 kN`), fill depth (`≤ 150 mm`), and eccentric-load limits.
* **Prohibited Misuse:** Do **not** use the XTM-01(G) for explosive/pyrotechnic powders, wet slurry extrusion without sealed wet-pressing conversion, hot forging exceeding `80 °C` bolster surface temperature, sheet-metal blanking/punching (high shock breakthrough loads damage the pre-fill valve and linear encoder), or off-center compaction exceeding `5%` of worktable width without balanced dummy tooling.

---

## 2. Machine Architecture & Operator Interface Overview

### 2.1 Five Functional Machine Zones
1. **Upper Hydraulic Crown & Pre-Fill Module (Enclosed Top):** Houses the `Ø320 mm` main compaction cylinder, twin flanking `Ø100 / Ø70 mm` fast-traverse/return cylinders, overhead pre-fill oil reservoir, and `DN80` cartridge pre-fill valve.
2. **Central Front Compaction Bay:** Illuminated, dust-shielded work zone containing the `650 × 650 mm` lower bolster, upper moving ram platen, `4 × Ø95 mm` hard-chrome internal guide columns, linear displacement transducer (magnetic/magnetostrictive scale), and mounting rails for multi-platen die adapters and optional powder feeder shoes.
3. **Lower Floating-Die & Ejection Base (Blue Structural Pedestal):** Floor-mounted heavy welded `Q345B` base housing the `Ø160 mm` (`500 kN`) bottom floating-die/ejection cylinder, mechanical stop collars, and anchor-bolt leveling pads.
4. **Rear Sealed Servo-Hydraulic Power Pack:** Dust-isolated rear enclosure housing the `22 kW` PMSM servo motor, `63 cc/rev` high-pressure internal gear pump, `350 L` baffled oil tank, proportional hydraulic valve manifold, `10 µm` high-pressure filter, `25 µm` return filter, and air/water oil cooler.
5. **Right-Hand PLC Control Cabinet & Top Status Beacon:** Dust-sealed `IP54` electrical enclosure mounting the PLC, servo drive inverter, `10-inch` color touchscreen HMI, physical pushbuttons, pressure gauge, and overhead 3-color signal tower. *(Standard finish is XTM cream-white/blue; optional OEM industrial charcoal-gray cabinetry shares identical internal layout and operating controls.)*

### 2.2 Right-Hand Control Panel Hardware Layout

| Control Element | Physical Location | Operating Function |
| :--- | :--- | :--- |
| **Main Power Disconnect Switch** | Side of right-hand electrical cabinet | Lockable rotary isolator (`LOTO`-ready); disconnects all 3-phase main power. |
| **10-Inch Touchscreen HMI** | Upper front face of right cabinet | Displays live force (`kN`), system pressure (`MPa`), ram/ejection position (`mm`), oil temperature (`°C`), recipe editor, and diagnostics. |
| **Emergency Stop (`E-STOP`)** | Red mushroom switch on lower console & front bay | Hardwired dual-channel Category-0/1 safety relay cut: immediately halts PMSM servo drive, closes main directional valves, and vents pilot pressure. Twist clockwise to release after fault clearance. |
| **4-Position Mode Key Switch** | Lower right control face | Selects **`INCH / SETUP`**, **`MANUAL`**, **`SEMI-AUTO`**, or **`FULL-AUTO`** (removable key prevents unauthorized mode changes). |
| **Servo Ready / Enable Button** | Illuminated green pushbutton | Energizes the `22 kW` PMSM servo drive and hydraulic pilot manifold after safety interlocks clear. |
| **Dual-Hand Start Pushbuttons** | Front operator apron (spaced `≥ 300 mm` apart, shrouded) | Anti-tie-down two-hand start (`≤ 0.5 s` synchronization window) for `SEMI-AUTO` cycle initiation when safety light curtains are active. |
| **Manual Jog Controls (`RAM UP/DN`, `EJ UP/DN`, `FEEDER`)** | Lower right control face | Low-speed momentary controls active exclusively in `INCH / SETUP` or `MANUAL` mode. |
| **Alarm Reset Button** | Illuminated blue pushbutton | Clears latched soft faults after root cause is resolved and resets the safety relay. |
| **Analog System Pressure Gauge** | Front cabinet panel (`0–40 MPa`, glycerin-filled) | Independent mechanical verification of main cylinder hydraulic pressure (`24.87 MPa` = `2,000 kN`). |

### 2.3 Top Status Beacon Signal Code

| Beacon Light State | Audible Buzzer | Machine Operating Condition |
| :--- | :--- | :--- |
| **Solid Green** | Off | Normal `SEMI-AUTO` or `FULL-AUTO` production cycle active. |
| **Flashing Green** | Off | Servo enabled, machine homed at Top Dead Center (`TDC`), ready for start command. |
| **Solid Amber / Yellow** | Off | `INCH / SETUP` or `MANUAL` mode active, or machine paused awaiting powder fill / part removal. |
| **Flashing Amber / Yellow** | Intermittent beep | Pre-warning condition: oil temperature approaching `52 °C`, filter clogging switch triggered, or low oil level warning. |
| **Flashing Red** | Continuous alarm | Active critical fault: `E-STOP` engaged, safety light curtain breached during downstroke, servo overload, or pressure/position overshoot. |

### 2.4 HMI Screen Navigation Map

| Screen Tab | Primary Operator / Engineer Functions | Access Level |
| :--- | :--- | :--- |
| **1. Production Monitor** | Live force (`kN`), pressure (`MPa`), ram & ejection position (`mm`), oil temp (`°C`), cycle counter, batch target, and real-time force-vs-position curve. | Operator |
| **2. Recipe & Compaction Profile** | Store/recall up to `100` part recipes; set fill depth, pre-press force, degassing pause, main pressing force/speed, dwell time, and demolding hold-down. | Engineer (PIN) |
| **3. Tooling & Calibration** | Die-height zeroing, soft upper/lower stroke limits, linear scale tare, ejection transfer height, and pressure transducer zero check. | Engineer (PIN) |
| **4. Manual / I/O Monitor** | Individual valve coil status, limit switch states, light-curtain channels, servo RPM, DC-bus voltage, and PMSM torque percentage. | Maintenance |
| **5. Alarm & Maintenance Log** | Timestamped fault history (last `500` events), active interlock checklist, and cumulative operating-hour service countdowns. | Operator / Maint. |
| **6. System Settings** | Language toggle (English / dual-language), date/time, user PIN administration, and external automation handshake toggles (feeder / robot). | Admin (PIN) |

---

## 3. Pre-Startup Inspection & Utility Readiness Checklist

Complete all six checks before closing the main electrical disconnect at the start of every shift or after maintenance:

1. **Electrical Utility Verification:**
   * Confirm incoming supply is `380V / 3-Phase / 50Hz` within `±5%` voltage balance (`361–399 V`) and `±1%` frequency stability (or match the machine's custom export voltage nameplate).
   * Verify upstream distribution breaker (`63 A` or `80 A` MCCB, Type D/motor curve) and protective earth (`PE`) ground resistance `≤ 4 Ω`.
   * On initial commissioning or after electrical relocation, verify phase-sequence relay indicator is green (no reverse-phase fault) before enabling the servo drive.
2. **Hydraulic Fluid Level & Cleanliness:**
   * Inspect the rear `350 L` tank sight glass: oil level must sit between **75% and 85%** of the gauge with the main ram retracted at `TDC` and the ejection cylinder at bottom home.
   * Confirm hydraulic fluid is **ISO VG 46 (`46#`) anti-wear hydraulic oil** (cleanliness target ISO 4406 `17/15/12` or cleaner). Never mix synthetic esters with mineral hydraulic oil.
   * Check oil temperature on the tank thermometer/HMI: allowable operating band is **`15–55 °C`** (optimal precision window **`30–45 °C`**).
3. **Cooling System Readiness:**
   * *Air-Cooled Configuration:* Confirm rear and side cooler louvers have `≥ 800 mm` unobstructed airflow clearance and fins are free of powder buildup.
   * *Water-Cooled Configuration:* Open cooling-water supply valve; confirm `15–25 L/min` clean industrial water at `≤ 30 °C` and `0.2–0.4 MPa` inlet pressure with zero pipe-union leaks.
4. **Mechanical & Compaction-Bay Inspection:**
   * Wipe the `650 × 650 mm` worktable and upper ram T-slots clean of residual metal, ceramic, or carbide dust.
   * Visually inspect all `4 × Ø95 mm` hard-chrome guide columns for a clean, unbroken lubricating oil film and verify column dust wipers show no scoring or embedded grit.
   * Verify the linear displacement scale rod/readhead is completely clean and free of magnetic metal fines.
5. **Pneumatic & Dust-Extraction Interlocks (If Equipped):**
   * Confirm compressed air pressure to the FRL unit is `0.5–0.7 MPa`, moisture bowl is drained, and lubricator drip rate is verified.
   * Start external powder dust-extraction hood and confirm airflow before loading dry powder into the hopper.
6. **Safety Circuit Verification (Mandatory Daily Test):**
   * Confirm front compaction-bay safety light curtain beams are aligned (green receiver LEDs) and rear maintenance doors are closed and latched.
   * Break the light curtain beam with a `Ø30 mm` test rod while in `SEMI-AUTO` standby—verify immediate `SAFETY CURTAIN TRIP` indication on the HMI before resetting.

---

## 4. Operating Modes & Step-by-Step Standard Operating Procedures (SOP)

### 4.1 Cold Power-Up, Oil Warm-Up & Axis Homing
1. Verify all `E-STOP` switches are released and the Mode Key Switch is set to **`MANUAL`**.
2. Rotate the main cabinet disconnect switch to **`ON`**. Wait `15–20 seconds` for the PLC and `10-inch` HMI to complete boot diagnostics.
3. Check the HMI **Alarm Banner**: if no active faults remain, press the illuminated blue **`ALARM RESET`** button.
4. Press **`SERVO ENABLE`**. The `22 kW` PMSM servo motor will initialize at zero-RPM standby (silent operation; pump only turns on flow demand).
5. **Cold-Oil Warm-Up (Required whenever oil temperature `< 15 °C`):**
   * On HMI Screen 4, select **`LOW-PRESSURE CIRCULATION`** (`3 MPa` bypass circulation at `600 RPM`) for `10–15 minutes` until oil reaches `≥ 20 °C`. Never apply full `2,000 kN` compaction load with cold, high-viscosity oil.
6. **Axis Reference Homing:**
   * Confirm the compaction bay is clear of tools and mechanical safety blocks.
   * Press and hold **`HOME ALL AXES`** on the HMI (or momentary jog `RAM UP` / `EJ DOWN` to reference sensors). The main ram retracts smoothly to `TDC` (`0.00 mm` reference) and the bottom ejection cylinder homes to its lower mechanical zero.
   * Confirm green **`HOMED`** indicators illuminate for both Main Ram and Bottom Ejection axes.

### 4.2 Die-Set Mounting, Alignment & Calibration (`INCH / SETUP` Mode)
1. Turn the Mode Key Switch to **`INCH / SETUP`**. In this mode, ram velocity is hardware-capped at **`≤ 10 mm/s`** and system pressure is capped at **`3.0 MPa`** (`~240 kN` max) to protect tungsten-carbide and hardened tool-steel punches.
2. Clean both the `650 × 650 mm` lower bolster face and upper ram platen face with a lint-free cloth and check with a precision stone for burrs.
3. Position the multi-platen powder metallurgy die-set adapter centrally on the lower bolster (centered within `±0.5 mm` of the main cylinder centerline to avoid eccentric column bending).
4. Loosely install forged T-bolts and heavy step clamps (`Grade 10.9`) into the lower bolster T-slots—do not fully torque yet.
5. Using **`RAM DOWN (INCH)`**, slowly lower the upper ram platen until the upper punch holder contacts the die-set guide pins cleanly with zero binding. Monitor live HMI force—if contact resistance spikes above `15 kN` before seating, immediately stop, retract, and realign the die set.
6. Seat the upper platen onto the upper punch adapter at `1.5–2.0 MPa`, install and torque all upper and lower die-set clamp bolts evenly in a cross-star pattern, and connect the bottom ejection rod coupler to the lower punch / floating die plate.
7. **Teach Stroke Setpoints on HMI Screen 3 (`Tooling & Calibration`):**
   * **Powder Fill Position (`0–150 mm`):** Jog the lower floating-die/ejection axis to the calculated fill cavity height and press **`TEACH FILL POS`**.
   * **Pressing Bottom Dead Center (`BDC`):** With an approved setup spacer or dry test charge in the cavity, establish final compact height and press **`TEACH PRESS POS`**, then set a hard **`OVER-STROKE SAFETY LIMIT`** `1.0 mm` past `BDC`.
   * **Ejection / Demold Height:** Jog the bottom cylinder upward until the pressed green compact clears the die table flush (`+0.2 mm`) and press **`TEACH EJECT POS`**.
   * **Upper Return Height (`TDC` Working Stroke):** Set the minimum clearance height needed for the powder feeder shoe or operator hands (`≤ 300 mm` max stroke) to optimize cycle time without wasting idle traverse.
8. Save all calibrated limits into a numbered Recipe ID (`01–100`) and perform **3 dry/low-force cycles** at `20%` of target force before running production powder.

### 4.3 Multi-Stage Compaction Cycle & General-Purpose `(G)` Parameter Matrix

Because the XTM-01(G) is a programmable general-purpose `(G)` servo-hydraulic press, each production stroke executes up to **seven closed-loop phases** configured on HMI Screen 2:

1. **Phase 1 — Powder Fill & Leveling:** Lower cylinder holds programmed fill depth (`≤ 150 mm`); feeder shoe advances across the die cavity (with optional programmable shake/dwell strokes for fine ceramic or carbide flowability) and retracts cleanly to scrape flush.
2. **Phase 2 — Fast Approach (`120–150 mm/s`):** Twin `Ø100 / Ø70 mm` fast cylinders drive the upper ram downward while the `DN80` pre-fill valve freely floods the `Ø320 mm` main bore. At `10–15 mm` above the die mouth (programmable `SLOWDOWN POINT`), the PLC ramps speed down cleanly.
3. **Phase 3 — Pre-Pressing & Timed Air-Degassing Pause:** Upper punch enters the die at `4–8 mm/s` to `15–30%` of target compaction force, pauses `0.2–0.8 s` (and optionally backs off `0.5–2.0 mm` for ceramic/carbide micro-degassing) so entrapped inter-particle air escapes without cracking the green compact.
4. **Phase 4 — Full-Load Bidirectional Pressing (`4–9 mm/s`):** `DN80` pre-fill valve locks shut; the `22 kW` PMSM servo adjusts pump RPM (`310–690 RPM`) to apply closed-loop force up to `2,000 kN` (`24.87 MPa`) while the `500 kN` lower floating-die cylinder provides controlled counter-pressure so upper and lower compact zones reach uniform density. Compaction terminates on either **Position Control (`±0.015 mm`)** or **Pressure Control (`±0.5% FS`)** per recipe selection.
5. **Phase 5 — Pressure-Hold Dwell (`0.5–5.0 s`):** Servo motor drops to minimal holding RPM (near-zero heat generation) to hold peak compaction pressure, allowing elastic spring-back relaxation and uniform particle interlocking.
6. **Phase 6 — Decompression & Hold-Down Demolding:** Main cylinder decompresses smoothly over `0.2–0.5 s` to prevent hydraulic shock. For brittle ceramic or carbide compacts, enable **`TOP-PUNCH HOLD-DOWN`** (`5–15%` of peak force) while the `500 kN` lower cylinder strips the die downward / ejects the compact upward cleanly without tensile lamination cracks.
7. **Phase 7 — Fast Return (`135–150 mm/s`) & Part Transfer:** `DN80` pre-fill valve opens; twin side cylinders return the upper ram to working `TDC`, and the green compact is swept or robotically picked from the die table.

#### Baseline Starting Parameters by Material Family (Process Engineer Reference)

| Process Parameter | Sintered Metal PM (Fe / Cu / SS) | Technical Ceramics (Al₂O₃ / ZrO₂) | Cemented Carbide (WC-Co) |
| :--- | :--- | :--- | :--- |
| **Control Mode** | Position-priority (with pressure guard) | Pressure-priority (with position window) | Position or Dual-band (pressure + position) |
| **Typical Specific Compaction Pressure** | `400–700 MPa` on part cross-section | `80–200 MPa` on part cross-section | `120–250 MPa` on part cross-section |
| **Recommended Machine Force Band** | `600–2,000 kN` | `300–1,400 kN` | `400–1,800 kN` |
| **Full-Load Pressing Speed** | `6–9 mm/s` | `4–6 mm/s` | `4–7 mm/s` |
| **Air-Degassing Micro-Pause** | Optional (`0–1` pause, `0.3 s`) | **Recommended (`1–2` pauses, `0.5–0.8 s`)** | **Recommended (`1` pause, `0.4–0.6 s`)** |
| **Pressure-Hold Dwell Time** | `1.0–2.0 s` | `1.5–3.5 s` | `1.0–2.5 s` |
| **Top-Punch Demold Hold-Down** | Optional (`0–5%` force) | **Mandatory (`8–12%` force)** | **Mandatory (`10–15%` force)** |
| **Expected Steady Cycle Rate** | `5–8 strokes/min` | `4–6 strokes/min` | `4–7 strokes/min` |

> **Engineering Sizing Check (Rule #0):** Always verify required compaction force before loading a die: $F_{\text{req}} = P_{\text{specific}} \times A_{\text{projected}}$. For example, a sintered steel gear with `25 cm²` (`2,500 mm²`) projected area pressed at `600 MPa` requires $1,500\text{ kN}$ (`150T`)—safely within the `2,000 kN` envelope of the XTM-01(G). Never exceed `2,000 kN` total machine tonnage regardless of die cavity size.

### 4.4 Production Execution (`SEMI-AUTO` & `FULL-AUTO` Modes)
1. **First-Article Verification (Mandatory Before Batch Release):**
   * Switch Mode Key to **`SEMI-AUTO`**.
   * Fill the die cavity, keep hands clear of the light curtain, and press both **Dual-Hand Start Pushbuttons** simultaneously (within `0.5 s`).
   * Press `3–5` sample green compacts. Measure **compact height (`±0.03 mm` typical target)**, **green weight**, **green density (`g/cm³`)**, and inspect edges under magnification for micro-cracks or capping.
   * Fine-tune fill depth (`±0.05 mm` increments), degassing pause, or hold-down percentage on HMI Screen 2 until green-body specs lock inside tolerance.
2. **Continuous Production (`FULL-AUTO` Mode — Requires Active Feeder Shoe / Part-Transfer Interlock):**
   * Set Batch Target Count on HMI Screen 1, confirm powder hopper level sensor and part-presence/ejection sensor are active, turn Mode Key to **`FULL-AUTO`**, and press **`AUTO CYCLE START`**.
   * During steady-state runs (`4–8 strokes/min`), monitor HMI oil temperature (`30–45 °C` nominal), peak force stability (`±10 kN`), and acoustic level (`≤72 dB(A)`). Any sudden metallic knock or pressure oscillation indicates die-wall galling or insufficient powder lubricant—halt immediately and inspect tooling.

### 4.5 Controlled Shutdown & Emergency Stop Recovery

#### Normal End-of-Shift Shutdown
1. Complete the active stroke or press **`CYCLE STOP AT TDC`** (never interrupt a press under peak `2,000 kN` load unless an emergency exists).
2. Remove all loose powder from the die table and feeder shoe; brush clean the `650 × 650 mm` bolster and wipe down guide columns.
3. Lower the upper ram slowly onto **certified wooden or aluminum die-protection blocks** (or park at `TDC` with mechanical safety lock pin engaged if die remains mounted) so hydraulic seals are unloaded overnight.
4. Confirm analog pressure gauge reads **`0 MPa`**.
5. Press **`SERVO DISABLE`**, wait `5 seconds` for servo DC-bus discharge, then turn the Main Power Disconnect Switch to **`OFF`** and shut off cooling water / compressed air supply.

#### Emergency Stop (`E-STOP`) Recovery Procedure
1. **Do not immediately reset the `E-STOP`.** Inspect the compaction bay, tooling alignment, and HMI Screen 5 (`Alarm Log`) to identify what triggered the stop.
2. Confirm the `0–40 MPa` analog gauge has vented safely to `0 MPa` (if a die punch is jammed under trapped residual force, use the manual bleed/inching decompression procedure under Maintenance supervision only).
3. Twist the engaged `E-STOP` mushroom switch clockwise to release, turn Mode Key to **`INCH / SETUP`**, press **`ALARM RESET`**, and press **`SERVO ENABLE`**.
4. Carefully jog **`RAM UP (INCH)`** first to clear the upper punch from the die cavity, inspect punches for chipping, and re-home all axes before resuming production.

---

## 5. Preventive Maintenance Schedule & Service Intervals

Adhering to this schedule preserves `±0.015 mm` positioning repeatability, protects the `22 kW` PMSM servo pump, and prevents abrasive powder contamination of hydraulic seals.

| Interval | Subsystem | Mandatory Maintenance Task | Acceptance Criterion / Consumable |
| :--- | :--- | :--- | :--- |
| **Daily (Per Shift)** | Compaction Bay & Columns | Vacuum/wipe abrasive powder from worktable, die adapter, linear encoder rod, and `4 × Ø95 mm` columns. Inspect column wipers. | Zero dry scratches, zero grit buildup, uniform thin oil film on columns. |
| **Daily (Per Shift)** | Hydraulics & Safety | Check `350 L` oil sight glass (`75–85%`), oil temp (`15–55 °C`), analog gauge zero, and perform light-curtain / `E-STOP` functional test. | Immediate safety trip verified; zero visible oil weeping at manifold fittings. |
| **Weekly (40 hrs)** | Filtration & Cooling | Check visual/electrical clogging indicators on `10 µm` pressure filter and `25 µm` return filter; blow dust from air-cooler fins (or verify water strainer). | Filter ΔP indicators in green zone; cooler louvers unobstructed. |
| **Weekly (40 hrs)** | Electrical Cabinet | Inspect `IP54` cabinet cooling fan filter mats and clean/replace if powder-loaded. Check top beacon and HMI touchscreen responsiveness. | Cabinet internal temp `≤ 40 °C`; zero dust ingress inside PLC bay. |
| **Monthly (200 hrs)** | Mechanical Fasteners | Check torque on die bolster hold-down bolts, four-column locknuts, ejection coupler, and servo-pump bellhousing bolts. | Zero bolt loosening; re-torque per assembly chart if needed. |
| **Monthly (200 hrs)** | Hydraulics & Sensors | Inspect hydraulic hoses for abrasion/bulging; verify linear transducer mounting brackets and pressure transducer zero drift at `0 MPa`. | Zero-pressure readout within `±0.05 MPa`; zero hose chafing. |
| **Semi-Annual (1,000 hrs)** | Oil & Filters | Draw oil sample from `350 L` tank for viscosity/moisture/particle count; replace `10 µm` pressure and `25 µm` return filter cartridges. *(First oil change at `500 hrs` initial break-in.)* | Cleanliness `≤ ISO 4406 17/15/12`; water content `< 0.05%`. |
| **Annual (2,000 hrs)** | Full System Overhaul | Drain, flush `350 L` reservoir, clean suction strainer, refill fresh **ISO VG 46 (`46#`)** oil; inspect `DN80` pre-fill valve seals; check servo drive insulation resistance (`≥ 5 MΩ` @ `500 V DC`) and re-torque all power terminals; recalibrate load/position against master gauge. | Position repeatability `≤ ±0.015 mm`; pressure accuracy `≤ ±0.5% FS`; noise `≤ 72 dB(A)`. |

---

## 6. Fault Diagnostics, Alarm Codes & Troubleshooting Matrix

| HMI Alarm Code | Fault Description | Probable Root Causes | Corrective Action |
| :--- | :--- | :--- | :--- |
| **`ALM-001`** | Emergency Stop Circuit Open | Front or panel `E-STOP` depressed; safety relay K1 fault; loose NC contact wiring. | Clear hazard, twist-release all `E-STOP` buttons, press **`ALARM RESET`**. If latched, check 24V DC dual-channel safety relay inputs on Screen 4. |
| **`ALM-002`** | Safety Light Curtain / Guard Door Trip | Operator hand/object entered compaction bay during downstroke; optical receiver misaligned; rear access door ajar. | Clear work zone, inspect emitter/receiver alignment LEDs, verify rear door interlock switches, press **`ALARM RESET`**. |
| **`ALM-010`** | PMSM Servo Drive Overcurrent / Overload | Pump seizure; hydraulic relief valve stuck closed; mechanical die jam; phase loss on `380V` input. | Disconnect power, verify 3-phase line balance, inspect die cavity for jammed tooling, check main relief valve setting (`26 MPa` safety limit), inspect servo drive fault sub-code. |
| **`ALM-014`** | Main System Pressure Fails to Reach Target (`24.87 MPa`) | `DN80` pre-fill valve leaking/failing to seat; internal gear pump wear; oil level low in `350 L` tank; main proportional relief valve spool contaminated. | Verify tank oil level (`75–85%`); monitor pump RPM at pressure hold; inspect and flush proportional relief cartridge; test `DN80` pre-fill pilot check seal. |
| **`ALM-021`** | Ram Position Repeatability Drift (`> ±0.015 mm`) | Ferrous/ceramic dust on linear scale; loose transducer coupling bracket; entrapped air in main cylinder; hydraulic oil temperature swinging `> 10 °C`. | Clean linear scale and tighten mounting bracket; run low-pressure air-bleed strokes at `TDC`; stabilize cooling system to hold oil at `30–45 °C`. |
| **`ALM-030`** | Hydraulic Oil Over-Temperature (`> 55 °C`) | Cooling water valve closed or air-cooler fins clogged with powder; continuous high-pressure relief bypassing; excessive dwell with leaking valve. | Clean cooler fins or restore `15–25 L/min` water flow; inspect proportional valves for internal bypass heat; allow oil to cool below `45 °C` before resuming `FULL-AUTO`. |
| **`ALM-035`** | Hydraulic Filter Clogging Warning | `10 µm` pressure filter or `25 µm` return filter differential switch tripped (`ΔP ≥ 0.35 MPa`); cold oil viscosity spike (`< 15 °C`). | Complete oil warm-up if cold; if alarm persists above `30 °C`, shut down at `TDC` and replace contaminated filter elements immediately. |
| **`ALM-042`** | Slow Approach / Return Speed (`< 100 mm/s`) | `DN80` pre-fill valve sticking partially closed; servo RPM cap misconfigured in recipe; air ingestion at pump suction line. | Verify Screen 2 approach/return speed percentages; check suction flange O-ring for air leaks (foaming oil in sight glass); service `DN80` pre-fill pilot line. |
| **Process Defect (No Alarm)** | Green-Body Lamination / Horizontal Edge Cracking | Entrapped air during rapid compaction; excessive ejection speed; missing top-punch hold-down on ceramics/carbide; worn die-wall taper. | Reduce pressing speed to `4–6 mm/s`; add `0.5 s` air-degassing pause; enable `8–15%` top-punch hold-down during `500 kN` demolding; verify die-wall polish and powder lubricant blend. |
