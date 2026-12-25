# Specific Functions — XTM-01(G) 200T General Purpose Servo Hydraulic Powder Forming Machine

* **Document ID:** `XTM-01G-MAN-06`
* **Revision:** `v1.0`
* **Applicable Equipment:** `XTM-01(G)` — 200T General Purpose Servo Hydraulic Powder Forming Machine
* **Section:** `06 / 11` — Specific Functions

---

## 1. Functional Architecture Overview & General-Purpose `(G)` Design Mandate

### 1.1 Purpose of This Specification
This document defines the complete functional capabilities, electro-hydraulic control algorithms, powder-metallurgy forming routines, process-quality monitoring functions, deterministic safety protections, and external automation interfaces of the **XTM-01(G) 200T General Purpose Servo Hydraulic Powder Forming Machine**.

### 1.2 Six Integrated Functional Subsystems
Unlike single-purpose mechanical toggle presses (limited by fixed crank kinematics) or conventional throttling-valve hydraulic presses (limited by continuous overflow heat and poor repeatability), the `XTM-01(G)` integrates six software-coordinated subsystems so one floor-mounted `2,000 kN` chassis executes precision forming across **sintered metal PM**, **technical ceramics**, and **cemented tungsten carbide (`WC-Co`)** via recipe selection alone:

| Subsystem | Core Hardware Basis | Primary Functional Capability | Locked Performance Envelope |
| :--- | :--- | :--- | :--- |
| **1. Variable-Speed Servo-Hydraulic Power** | `22 kW` PMSM servo + `63 cc/rev` internal gear pump + `350 L` tank | Direct RPM-controlled flow (`Q`) & torque-controlled pressure (`P`); zero-RPM idle standby | `40–60%` energy savings; `≤ 72 dB(A)` at `1 m`; `30–45 °C` oil stability |
| **2. High-Speed Gravity Pre-Fill & Decompression** | `120 L` crown tank + `DN80` pre-fill valve + `2 × Ø100/Ø70 mm` side cylinders | Rapid non-pressing traverse (`724 L/min` gravity fill) + shock-free decompression | `120–150 mm/s` approach; `135–150 mm/s` return; `0.2–0.5 s` decompression |
| **3. Dual-Axis Closed-Loop Compaction** | `Ø320 mm` main cylinder (`2,000 kN`) + `Ø160 mm` lower cylinder (`500 kN`) + dual linear scales | Bidirectional floating-die density equalization, position-priority or pressure-priority termination | `±0.015 mm` position repeatability; `±0.5% FS` (`±10 kN`) force repeatability |
| **4. Programmable Powder-Process Routines** | `≤ 1 ms` PLC + `ISO 7368` proportional/logic manifold | Feeder shake-fill, multi-stage pre-pressing, `1–2` air-degassing pauses, `5–15%` hold-down demolding | `150 mm` max fill depth; `4–9 mm/s` pressing; `4–8 strokes/min` cadence |
| **5. Intelligent HMI, SPC & Traceability** | `10-inch` color HMI + `16-bit` analog acquisition + USB port | `100` stored recipes, live force-vs-position curve envelope check, batch alarm/maintenance logs | `0.005 mm` scale resolution; `500`-event alarm history; CSV export |
| **6. Deterministic Safety & Line Handshake** | `Type 4 / PL e` light curtain + `K1` safety relay + `Modbus-TCP / EtherCAT` | `≤ 15 ms` hazard arrest, capped setup mode, check-weigher feedback & robotic pick-and-place I/O | `≤ 10 mm/s` & `≤ 3.0 MPa` setup lock; `26.0 MPa` sealed mechanical relief |

---

## 2. Electro-Hydraulic Servo Drive & On-Demand Energy Management Functions

### 2.1 Closed-Loop P/Q (Pressure & Flow) Direct Servo Control
Instead of running an induction motor at constant `1,500 RPM` and dumping excess oil over a throttling relief valve, the `22 kW` PMSM servo drive inverter modulates pump shaft speed (`0–2,000 RPM`) and electromagnetic torque in real time (`≤ 1 ms` PLC-to-drive loop):
* **Flow-Control Mode (Speed Tracking):** During fast traverse, pre-pressing, and full-load compaction (`4–9 mm/s`), the servo drive sets exact pump RPM to match the recipe velocity setpoint (`~323 RPM` for `4.0 mm/s` / `19.3 L/min`; `~484 RPM` for `6.0 mm/s` / `29.0 L/min`; `~726 RPM` for `9.0 mm/s` / `43.4 L/min`, accounting for `~95%` internal gear pump volumetric efficiency).
* **Pressure-Control Mode (Torque Tracking):** As the upper punch reaches peak resistance (`200–2,000 kN`), the PID loop smoothly transfers authority to the `0–40 MPa` flush-diaphragm pressure transducer, modulating motor torque to hold `24.87 MPa` within `±0.5% FS` (`±10 kN`) without high-pressure relief-valve overflow.
* **Zero-RPM Idle & Low-Speed Dwell Compensation:** During powder loading, part transfer, or standby pauses, the PMSM motor drops to `0 RPM` (drawing `< 0.8 kW` auxiliary control/fan load). During `0.5–5.0 s` high-pressure dwell, the pump rotates at minimal creep speed (`~30–60 RPM`) solely to compensate internal valve/cylinder micro-leakage, eliminating `~90%` of conventional pressure-hold heat generation.

### 2.2 Quantified Energy-Saving Profile vs. Conventional Fixed-Pump Press (`10.0 s` / `6 SPM` Typical Cycle)

| Cycle Phase | Phase Duration | `XTM-01(G)` `22 kW` Servo Avg Power | Conventional `22 kW` Fixed-Pump Power | Functional Mechanism Driving Energy Savings |
| :--- | :---: | :---: | :---: | :--- |
| **1. Powder Fill & Part Transfer** | `2.0 s` | `0.8 kW` | `7.5 kW` | PMSM drops to `0 RPM` standby vs. continuous pump idling/unloading losses |
| **2. Fast Approach (`120–150 mm/s`)** | `1.2 s` | `11.8 kW` | `14.0 kW` | `DN80` gravity pre-fill floods `Ø320 mm` bore; pump feeds twin `Ø100 mm` cylinders at `~5 MPa` |
| **3. Pre-Press & Degassing Pause** | `0.8 s` | `4.5 kW` | `13.0 kW` | Zero overflow throttling during low-speed punch entry and `0.2–0.8 s` air escape pause |
| **4. Full-Load Pressing (`4–9 mm/s`)** | `2.5 s` | `14.5 kW` | `22.0 kW` | Pump delivers exact `19–45 L/min` required flow; zero excess oil dumped across relief valve |
| **5. Peak Pressure-Hold Dwell** | `1.5 s` | `2.2 kW` | `23.0 kW` | Micro-RPM leakage hold (`~40 RPM`) vs. full pump flow dumping at `25 MPa` over relief |
| **6. Decompression & `500 kN` Ejection** | `1.0 s` | `6.5 kW` | `16.0 kW` | Demand-matched flow to `Ø160 mm` bottom cylinder; controlled `0.2–0.5 s` energy bleed |
| **7. Fast Return (`135–150 mm/s`)** | `1.0 s` | `8.2 kW` | `15.0 kW` | Servo ramps cleanly to `~70 L/min` on twin side-cylinder annuli (`~6 MPa`) |
| **CYCLE WEIGHTED AVERAGE** | **`10.0 s` (`6 SPM`)** | **`7.36 kW`** | **`16.27 kW`** | **`54.8%` Verified Power Savings (`~17,800 kWh/yr` saved per `2,000-hr` shift)** |

### 2.3 Thermal Stability & Low-Noise Acoustic Functions
* **Automatic Oil-Temperature Regulation (`30–45 °C` Window):** Eliminating relief-valve heat slashing reduces cooling duty by `> 50%`. The `PT100` tank sensor automatically modulates the `24V DC` water-cooler solenoid (or air-cooler fan) **`ON` at `40 °C`** and **`OFF` at `35 °C`**, holding hydraulic viscosity constant so `±0.015 mm` positioning does not drift across an 8-hour shift.
* **Acoustic Suppression (`≤ 72 dB(A)` at `1 m`):** Pairing a low-pulsation `63 cc/rev` internal gear pump with zero-RPM idle standby and anti-vibration elastomer power-pack mounts keeps shop-floor sound pressure `8–12 dB(A)` quieter than external-gear or conventional piston-pump presses.

---

## 3. Closed-Loop Dual-Axis Motion & Compaction Control Functions

### 3.1 Dual-Axis Synchronized Actuation
The `XTM-01(G)` coordinates two independent closed-loop hydraulic axes plus a twin fast-traverse circuit:
1. **Axis 1 — Upper Main Compaction Ram (`300 mm` stroke, `2,000 kN` down / `200 kN` return):** Monitored continuously by a `350 mm` non-contact magnetostrictive linear scale (`0.005 mm` resolution) and `0–40 MPa` flush-diaphragm pressure transducer.
2. **Axis 2 — Lower Floating-Die & Ejection Cylinder (`160 mm` stroke, `500 kN` upward / programmable counter-pressure downward):** Monitored independently by a `200 mm` magnetostrictive linear scale, enabling active bidirectional compaction, precision cavity fill height setting (`0–150 mm`), and controlled part stripping.

### 3.2 Three Selectable Compaction Termination Modes
Process engineers configure termination logic per recipe on HMI Screen 2 to match part tolerances and powder compressibility:

| Control Mode | Primary Termination Trigger | Secondary Safety / Quality Guard | Best-Fit Industrial Applications |
| :--- | :--- | :--- | :--- |
| **1. Position-Priority Mode (Hard Dimensional Control)** | Main ram stops cleanly at programmed Bottom Dead Center (`BDC`, **`±0.015 mm`**) via linear scale feedback | Pressure Window Guard (`P min` to `P max`): flags part `REJECT` if cavity under-filled (`P < P min`) or over-filled (`P > P max`) | Sintered metal PM gears, bushings, structural rotors requiring tight height tolerance (`±0.03 mm`) |
| **2. Pressure-Priority Mode (Uniform Density Control)** | Main ram ramps to programmed compaction force (`200–2,000 kN`, **`±0.5% FS` / `±10 kN`**) and executes dwell | Position Window Guard (`H min` to `H max`): flags part `REJECT` if compacted green height drifts outside density tolerance | Technical ceramics (`Al₂O₃`, `ZrO₂`), electrical insulators, and fine granules sensitive to bulk-density shift |
| **3. Dual-Band Compound Mode (Position + Pressure Interlock)** | Ram reaches target `BDC` position **and** confirms peak force lies inside an engineered narrow acceptance band before triggering dwell | Automatic soft-halt (`CYCLE PAUSE`) after `3` consecutive out-of-band parts to prevent batch scrap | High-value cemented tungsten carbide (`WC-Co`) mining inserts, seal rings, and wear sleeves |

### 3.3 High-Speed Traverse, Soft Landing & Shock-Free Decompression Functions
* **Programmable Approach Slowdown Point:** During `120–150 mm/s` rapid descent, the PLC monitors live linear-scale position and triggers an S-curve deceleration ramp `10–15 mm` above the die mouth, transitioning smoothly to `4–9 mm/s` punch entry with zero mechanical slam against precision `WC-Co` die chamfers.
* **Controlled Hydraulic Decompression (`0.2–0.5 s`):** At peak `2,000 kN` (`24.87 MPa`), compressed hydraulic oil inside the `Ø320 mm` bore and elastic frame strain store substantial energy. Before opening the `DN80` pre-fill valve for return, the PLC actuates the integrated decompression spool to bleed pressure along a controlled ramp over `0.2–0.5 s`—eliminating hydraulic hammer, piping vibration, and elastic shock cracking of fragile green compacts.

---

## 4. Seven-Phase General-Purpose `(G)` Powder Compaction & Demolding Functions

Every automated cycle on the `XTM-01(G)` is assembled from seven modular, independently programmable process phases on HMI Screen 2:

1. **Programmable Fill Depth & Multi-Stroke Feeder Leveling (`Phase 1`):**
   * Axis 2 positions the lower punch / floating die to exact recipe fill height (`0–150 mm`, repeatable to `±0.015 mm`).
   * **Feeder Shake-Dwell Function:** Optional `1–5` programmable micro-oscillation strokes (`10–40 mm` travel) of the powder feeder shoe over the open die mouth settle bridged or low-flowability ceramic/carbide granules uniformly before flush scrape-off.
   * **Suction-Fill (Underfill) Function:** Optionally lowers the bottom punch `2–10 mm` *while* the filled powder shoe sits over the cavity, drawing powder downward by vacuum/gravity without entrapping air pockets—critical for thin-walled bushings and deep `100–150 mm` fills.
2. **S-Curve Fast Approach (`Phase 2`):** `120–150 mm/s` gravity-assisted approach via twin `Ø100 / Ø70 mm` cylinders and `DN80` pre-fill valve, braking smoothly at the programmable `SLOWDOWN POINT`.
3. **Pre-Pressing & Programmable Multi-Stage Air-Degassing (`Phase 3`):**
   * Upper punch seals the die mouth and compacts loose powder to `15–30%` of target tonnage at `4–8 mm/s`.
   * **Single or Dual Degassing Pause (`0–2` pauses, `0.2–0.8 s` each):** Stops or retracts the upper punch `0.5–2.0 mm` to vent pressurized inter-particle air through punch-to-die clearance (`0.01–0.02 mm`), preventing top-cap delamination in high-aspect-ratio compacts.
4. **Full-Load Bidirectional Floating-Die Compaction (`Phase 4`):**
   * `DN80` valve locks; `22 kW` servo ramps to `200–2,000 kN` at `4–9 mm/s`.
   * **Bidirectional Density Equalization:** As the upper punch presses downward, die-wall friction drags the floating die table downward against controlled proportional counter-pressure from the `500 kN` bottom cylinder. This simulates simultaneous top-and-bottom pressing, shifting the neutral density zone cleanly to the part mid-plane so tall parts (`≥ 50 mm` height) achieve uniform green density top-to-bottom (`≤ 1.5%` density gradient).
5. **Zero-Overflow Pressure-Hold Dwell (`Phase 5`):** Programmable `0.5–5.0 s` dwell allows viscoelastic binder flow (wax / `PEG / PVA`) and minimizes radial elastic spring-back before demolding.
6. **Controlled Decompression & Top-Punch Hold-Down Demolding (`Phase 6`):**
   * **Withdrawal (Die-Stripping) vs. Upward Ejection:** Supports both floating-die withdrawal (stripping the die ring downward around a stationary lower punch) and direct `500 kN` upward bottom-punch ejection.
   * **Active Top-Punch Hold-Down (`5–15%` Peak Force):** Maintains gentle downward compressive bias on the top face of the green compact *while* the `500 kN` bottom cylinder pushes/strips the part out of the die ring. Counteracting radial spring-back tension prevents horizontal shear cracks and edge chipping on brittle `Al₂O₃`, `ZrO₂`, and `WC-Co` parts.
7. **Fast Return & Synchronized Part Transfer (`Phase 7`):** `135–150 mm/s` rapid retraction to programmable working `TDC` (`≤ 300 mm` stroke, minimized per part height to maximize `4–8 strokes/min` throughput), triggering feeder push-off or robotic vacuum/gripper pick.

---

## 5. Material-Specific Functional Profiles (Single-Platform Multi-Material Switching)

The `(G)` designation confirms that the `XTM-01(G)` switches between three distinct industrial compaction regimes in `< 30 seconds` via HMI recipe recall (assuming compatible die set is mounted):

| Functional Feature Enabled | Sintered Metal PM Mode (`Fe / Cu / SS / Bronze`) | Technical Ceramics Mode (`Al₂O₃ / ZrO₂ / Steatite`) | Cemented Carbide Mode (`WC-Co`) |
| :--- | :--- | :--- | :--- |
| **Active Control Law** | Position-Priority (`±0.015 mm`) + Force Guard | Pressure-Priority (`±0.5% FS`) + Height Guard | Dual-Band Interlock (Position + Force Window) |
| **Operating Tonnage Window** | `600–2,000 kN` (`400–700 MPa` cavity pressure) | `300–1,400 kN` (`80–200 MPa` cavity pressure) | `400–1,800 kN` (`120–250 MPa` cavity pressure) |
| **Suction-Fill & Feeder Shake** | Optional (`1` level sweep for flowable iron) | **Enabled (`2–3` micro-shakes for spray-dried granules)** | **Enabled (suction-fill + gentle sweep for heavy `WC` powder)** |
| **Air-Degassing Routine** | Optional (`0–1` pause, `0.3 s`) | **Active (`1–2` pauses, `0.5–0.8 s`, `1 mm` micro-backoff)** | **Active (`1` pause, `0.4–0.6 s`, slow `4–6 mm/s` entry)** |
| **Floating-Die Counter-Pressure** | Medium (`20–40%` proportional resistance) | Low-Medium (`15–30%` smooth proportional ramp) | Tuned to part aspect ratio (`20–35%`) |
| **Top-Punch Demold Hold-Down** | Optional (`0–5%`) | **Mandatory (`8–12%` active top bias during strip)** | **Mandatory (`10–15%` active top bias + slow `15 mm/s` exit)** |
| **Target Steady Cadence** | `5–8 strokes/min` | `4–6 strokes/min` | `4–7 strokes/min` |

---

## 6. HMI Intelligence, Recipe Management, SPC Monitoring & Diagnostics Functions

### 6.1 Recipe Storage & Three-Tier PIN Governance
* **100-Recipe Non-Volatile Library:** Stores complete multi-axis profiles (fill depth, slowdown point, pre-press force, degassing count/duration, peak tonnage/BDC, pressing speed, dwell time, hold-down percentage, ejection height, and working TDC) by part SKU code.
* **Three-Tier Role Security:** `Operator` (run/reset/counter view only), `Engineer` (recipe edit, calibration, SPC envelope limits), and `Admin` (user PIN management, automation bus mapping, baseline calibration backup via USB).

### 6.2 Real-Time Force-vs.-Position Curve & Statistical Process Control (`SPC`)
* **Live Compaction Signature Plotting:** HMI Screen 1 plots live **Force (`kN`) vs. Ram Position (`mm`)** and **Pressure (`MPa`) vs. Time (`s`)** curves on every stroke, overlaid against a saved `Golden Master` reference trace.
* **Envelope Window Pass/Fail Sorting:** Engineers define upper/lower tolerance windows around peak force (`±10–50 kN`) and final compact height (`±0.02–0.05 mm`). Any stroke breaching the envelope automatically triggers a **`24V DC` `PART REJECT` output signal** so a downstream diverter chute or pick-and-place robot segregates the suspect green compact before sintering.
* **USB Batch Traceability Export:** Logs cycle count, timestamp, peak force, final `BDC` position, dwell time, oil temperature, and `OK / NG` status directly to CSV files for `ISO 9001` / `IATF 16949` customer quality audits.

### 6.3 Predictive Maintenance & Self-Diagnostics Functions
* **500-Event Timestamped Fault Log:** Captures exact alarm code (`ALM-001` through `ALM-042`), servo drive sub-fault, active I/O state, and live pressure/position snapshot at millisecond of trip.
* **Automated Service-Hour Countdowns:** Tracks cumulative servo run hours and displays proactive amber HMI reminders at `40 hrs` (filter/cooler check), `200 hrs` (fastener/sensor check), `500 hrs` (initial oil break-in), `1,000 hrs` (filter replacement/oil sample), and `2,000 hrs` (annual full overhaul).
* **Live I/O & Sensor Health Monitor (Screen 4):** Displays real-time valve solenoid activation, light-curtain dual-channel status, servo motor RPM/torque %, DC-bus voltage (`~537 V DC`), and `4–20 mA` open-wire / broken-sensor detection (`< 3.6 mA` triggers immediate transducer fault halt).

---

## 7. Deterministic Safety, Interlock & Tooling-Protection Functions

All personnel-protection functions execute via hardwired dual-channel safety circuitry independent of PLC software scan faults:

| Protection Function | Trigger Condition | Deterministic Machine Response | Compliance Standard |
| :--- | :--- | :--- | :--- |
| **Dual-Channel `E-STOP` Arrest (`ALM-001`)** | Either front bay or right-panel red mushroom switch pressed | `K1` `Cat. 4` safety relay drops servo STO (Safe Torque Off), de-energizes main valve coils, vents pilot pressure | `ISO 13850` / `ISO 16092-3` |
| **Light Curtain Intrusion Arrest (`ALM-002`)** | Any `≥ Ø30 mm` object breaks front `700 mm` optical plane during closing stroke | Immediate `≤ 15 ms` downstroke arrest (`Category 0/1` stop); ram locked safely via pilot-operated check valves | `IEC 61496 Type 4` / `PL e` |
| **Anti-Tie-Down Dual-Hand Start** | Operator presses `SEMI-AUTO` start buttons `> 0.5 s` apart or holds one tied down | Cycle start strictly inhibited until both buttons are released and actuated synchronously within `≤ 0.5 s` | `ISO 13851 Type IIIC` |
| **Rear Maintenance Door Interlock** | Rear power-pack guard door opened while energized | Drops `K1` safety enable (`ALM-002`) preventing unguarded contact with `22 kW` coupling or `25 MPa` manifold | `ISO 14119` |
| **Hardware-Capped `INCH / SETUP` Mode** | 4-Position Mode Key turned to `INCH / SETUP` | Speed strictly locked **`≤ 10 mm/s`** and system pressure capped **`≤ 3.0 MPa` (`~240 kN`)**; protects `WC-Co` punches during die seating | Tooling & Die-Setter Protection |
| **Over-Stroke & Mechanical Relief Guard** | Ram crosses `BDC + 1.0 mm` soft limit OR pressure hits `26.0 MPa` | Software immediately reverses/halts servo; sealed **`26.0 MPa`** mechanical relief valve vents directly to tank as final fail-safe | Structural & Tooling Protection |
| **Thermal & Contamination Interlocks** | Oil `< 15 °C`, `> 52 °C` warn / `> 55 °C` trip (`ALM-030`), low level, or filter `ΔP ≥ 0.35 MPa` (`ALM-035`) | `< 15 °C` forces `LOW-PRESSURE CIRCULATION` warm-up; `> 55 °C` or low oil halts `FULL-AUTO` cleanly at `TDC` | Pump Cavitation & Seal Protection |

---

## 8. Auxiliary Integration & Automation-Ready I/O Functions

Built-in hardware interfaces allow the standalone `XTM-01(G)` to upgrade cleanly into semi-automated cells or fully unmanned production lines (expanded in detail in Sections 9 and 10):

* **Open Industrial Communication Bus:** Native **`Modbus-TCP`** (Ethernet) and **`RS485 / Modbus-RTU`** (with optional `EtherCAT / PROFINET` gateway) expose live process registers (cycle count, peak force, `BDC` position, oil temp, active recipe ID, alarm word, `OK/NG` status) directly to plant **MES / SCADA** servers.
* **Powder Feeder Shoe Interface (`24V DC` + Servo/Pneumatic Handshake):** Dedicated PLC outputs and reed/encoder inputs control hydraulic, pneumatic, or electric-servo powder feeder shoes, including hopper low-level warning (`CYCLE PAUSE AT TDC` when powder runs low) and programmable shake-fill profiles.
* **Robotic Part-Transfer Handshake (`6-Axis` or Linear Gantry Robot):** Standardized `8-signal` dry-contact / `24V DC` interlock bus (`PRESS AT TDC`, `PART EJECTED READY`, `PART OK / REJECT`, `ROBOT CLEAR OF BAY`, `START NEXT CYCLE`, `COMMON E-STOP LOOP`) coordinates unmanned pick-and-place into sintering setter trays.
* **Closed-Loop Check-Weigher Auto-Correction Interface:** Accepts serial `RS232 / Modbus-TCP` green-weight deviation feedback from an inline precision balance (`±0.01 g`), automatically micro-adjusting Axis 2 powder fill depth (`±0.02–0.10 mm` bounded per stroke) to hold part green weight constant across shifting powder-lot apparent density.
* **Dust Extraction (`LEV / HEPA`) & Auxiliary Cooling Interlock:** Provides a dry-contact auxiliary start/status loop (`24V DC`) that starts the plant `LEV / HEPA` dust collector `5 seconds` before `FULL-AUTO` pressing begins and triggers an amber warning if extraction airflow drops.
