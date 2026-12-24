# Precautions — XTM-01(G) 200T General Purpose Servo Hydraulic Powder Forming Machine

* **Document ID:** `XTM-01G-MAN-02`
* **Revision:** `v1.0`
* **Applicable Equipment:** `XTM-01(G)` — 200T General Purpose Servo Hydraulic Powder Forming Machine
* **Section:** `02 / 11` — Precautions

---

## 1. Safety Classification & Hazard Signal Definitions

This document establishes mandatory safety barriers, operational restrictions, environmental health controls, and zero-energy Lockout/Tagout (`LOTO`) rules for the **XTM-01(G) 200T General Purpose Servo Hydraulic Powder Forming Machine**. All personnel working near the machine must strictly observe the four severity levels below (aligned with **ISO 3864-2** and **ANSI Z535**):

| Signal Level | Risk Severity | Consequence of Non-Compliance | Mandatory Operator Action |
| :--- | :--- | :--- | :--- |
| **DANGER** | Immediate lethal or permanent-injury hazard | Death, amputation, fatal electrocution, or high-pressure hydraulic fluid injection | Absolute prohibition; never enter zone without verified zero-energy `LOTO` and mechanical blocking |
| **WARNING** | Serious physical injury or occupational illness | Crush injury, brittle tooling shrapnel, toxic cobalt/ceramic dust exposure, or tip-over during rigging | Engage active guarding, local exhaust ventilation (`LEV`), and required PPE before proceeding |
| **CAUTION** | Moderate injury or major equipment damage | Column scoring, linear-encoder failure, die-set fracture, or `22 kW` servo-pump cavitation | Follow speed, temperature, alignment, and pressure ceilings strictly |
| **NOTICE** | Process quality or asset-longevity risk | Green-body lamination cracks, `±0.015 mm` accuracy drift, or hydraulic oil degradation | Maintain `30–45 °C` oil window, ISO 4406 fluid cleanliness, and calibrated recipes |

---

## 2. Personnel Qualification, Authorization & Mandatory PPE

### 2.1 Role-Based Access & Mode Authorization Matrix

No untrained person may operate, load tooling into, or service the XTM-01(G). Access is physically enforced via the removable **4-Position Mode Key Switch** and PIN-protected HMI screens:

| Personnel Role | Authorized Operating Modes | Permitted Tasks | Explicitly Prohibited Actions |
| :--- | :--- | :--- | :--- |
| **Certified Operator** | `SEMI-AUTO`, `FULL-AUTO` | Daily pre-checks, shift production runs, first-article inspection, normal shutdown, `E-STOP` activation | Modifying Engineer recipes, mounting/removing dies, opening rear power-pack or `IP54` electrical doors |
| **Die-Setter / Process Engineer** | `INCH / SETUP`, `MANUAL`, `SEMI-AUTO`, `FULL-AUTO` | Die-set alignment (`≤ 10 mm/s`, `≤ 3.0 MPa`), teaching stroke/fill limits, recipe creation, dry-run validation | Opening live `380V` electrical cabinet, adjusting `26 MPa` mechanical safety relief valve, defeating interlocks |
| **Licensed Maintenance Technician** | All modes + `LOTO` service | Electrical troubleshooting, hydraulic valve/seal servicing, `350 L` oil/filter replacement, sensor calibration | Bypassing dual-channel `E-STOP` or light curtains during production; working under unblocked upper ram |
| **Visitors & Observers** | None | Supervised viewing strictly outside the `1.5 m` yellow floor safety perimeter with safety glasses | Touching controls, crossing safety perimeter, or handling raw powder compacts |

### 2.2 Mandatory Personal Protective Equipment (PPE) Matrix

| Task / Material Context | Eye / Face Protection | Respiratory Protection | Hand & Foot Protection | Hearing & Body Protection |
| :--- | :--- | :--- | :--- | :--- |
| **Standard Pressing (Metal PM)** | Impact safety glasses (`ANSI Z87.1` / `EN 166`) | `N95 / FFP2` dust respirator when loading powder or cleaning bolster | Cut-resistant nitrile-dipped gloves (tooling/parts); steel-toe safety shoes (`ISO 20345 S3`) | Fitted work clothes (no loose sleeves, rings, or lanyards); hearing protection optional at `≤ 72 dB(A)` |
| **Technical Ceramics (Al₂O₃ / ZrO₂)** | Side-shield safety glasses or polycarbonate face shield during die setup | **`P100 / FFP3`** particulate respirator + active `LEV` hood | Nitrile gloves (prevent abrasive micro-cuts and oil contact); steel-toe shoes | Dust-repellent antistatic apron; wash hands before eating |
| **Cemented Carbide (WC-Co)** | Sealed chemical/dust safety goggles (`EN 166 3/4`) | **Mandatory `P100 / FFP3`** (or PAPR) + **`HEPA H13/H14`** extraction (cobalt dust exposure control) | Disposable chemical-resistant nitrile gloves (never reuse dusty gloves); dedicated shop shoes | Dedicated work uniform kept on-site; zero eating, drinking, or smoking in compaction room |
| **Hydraulic / Electrical Maintenance** | Full polycarbonate face shield (hydraulic lines / live arc verification) | `N95` if cleaning cabinet fan filters | Oil-resistant nitrile gloves (hydraulics); Class 0 insulated gloves (`1,000 V`) for electrical zero-voltage testing | Flame-resistant (`FR`) shirt when verifying zero voltage inside `380V` panel |

---

## 3. Mechanical, Crushing & Tooling Shatter Precautions

### 3.1 Compaction Bay Crush & Gravity-Drop Hazards (**DANGER**)
* **Peak Compaction Zone (`2,000 kN` / `200T`):** Never place hands, fingers, head, or handheld inspection gauges inside the front compaction bay while the servo drive is enabled in `MANUAL`, `SEMI-AUTO`, or `FULL-AUTO` modes. Even at slow `4–9 mm/s` pressing speed, the `Ø320 mm` main cylinder exerts `2,000 kN`—capable of instantaneous fatal crushing.
* **Lower Ejection Pinch Zone (`500 kN` / `50T`):** During demolding and floating-die travel, the bottom `Ø160 mm` cylinder exerts up to `500 kN` upward force. Never reach under the floating die plate, bolster cutout, or ejection rod coupler while hydraulic pressure is available.
* **Suspended Mass & Mandatory Mechanical Safety Blocks:** The upper moving ram platen, upper bolster, and mounted punch assembly represent a suspended deadweight of approximately `900–1,200 kg`. Hydraulic check valves and seals **must never be relied upon alone** to support suspended loads during maintenance or die servicing:
  * Before inserting hands or tools between platens for cleaning, repair, or die exchange, turn the Mode Key to **`OFF`**, execute `LOTO`, and insert **two symmetrically placed, certified steel/hardwood safety blocks** (rated `≥ 30 kN` static load each) between the upper ram platen and lower bolster.
  * Never rely on single-point blocking, stacked loose shims, or unrated scrap steel.

### 3.2 Brittle Tooling Shatter & Projectile Hazard (**WARNING**)
* Dry-powder metallurgy dies routinely use ultra-hard **tungsten carbide (WC-Co)** or **HRC 60–64 tool-steel** punches and die rings. Under `2,000 kN` compaction load, a misaligned punch, foreign metallic debris in the powder cavity, or uneven bolster seating can cause violent brittle fracture—ejecting high-velocity steel or carbide fragments.
* **Mandatory Controls:**
  * Always align new die sets exclusively in **`INCH / SETUP`** mode (`≤ 10 mm/s`, `≤ 3.0 MPa`) and abort immediately if seating resistance exceeds `15 kN`.
  * Keep polycarbonate side splash/shatter shields closed and bolted whenever pressing above `300 kN`.
  * Screen all recycled or reclaimed powders through a magnetic separator and mesh sieve before loading the hopper so tramp bolts, nuts, or hardened fragments never enter the die cavity.

### 3.3 Eccentric Load, Off-Center Tooling & Prohibited Shock Loads (**CAUTION**)
* **Maximum Allowable Eccentricity:** Mount all single-cavity and multi-cavity die sets centered on the `650 × 650 mm` bolster so the resultant pressing force center stays within **`≤ 30 mm`** (`< 5%` of bolster width) of the main `Ø320 mm` cylinder axis. Running high-tonnage eccentric loads induces bending stress on the `4 × Ø95 mm` guide columns, accelerates bronze guide-bushing wear, and destroys `±0.015 mm` ram parallelism.
* **Balanced Multi-Cavity Rule:** If operating a multi-cavity die set with one damaged punch removed, **do not run asymmetric cavities** at full tonnage; install balanced dummy geometry or reduce force proportionally below `40%` rated load only after engineering review.
* **Strict Prohibition of Blanking / Breakthrough Shock Loads:** The XTM-01(G) is engineered for progressive dry-powder compaction, **not** sheet-metal punching, shearing, or cold coining with sudden breakthrough energy release. Instantaneous load drop from `2,000 kN` to `0 kN` creates destructive hydraulic decompression shockwaves that damage the `DN80` pre-fill valve, pressure transducer, and linear displacement scale.
* **Thermal Ceiling on Worktable:** Never perform hot pressing or heated-die compaction that raises lower bolster or upper platen contact surfaces above **`80 °C`** without XTM-engineered thermal insulating plates and water-cooled bolster jackets; excess heat distorts frame alignment and degrades polyurethane/FKM rod seals.

---

## 4. High-Pressure Hydraulic & Thermal Fluid Precautions

### 4.1 High-Pressure Fluid Injection Hazard (**DANGER**)
* At rated `2,000 kN` load, the main circuit operates at **`24.87 MPa` (`250 bar` / `3,626 psi` system rating)**. A pinhole leak in a pressurized hydraulic hose, O-ring seal, or manifold fitting discharges an almost invisible high-velocity jet capable of penetrating leather gloves and human skin, causing severe deep-tissue necrosis or amputation.
* **Never inspect hydraulic lines, fittings, or valve blocks with bare or gloved hands while pressurized.** Always pass a piece of rigid cardboard or dry wood near suspected weep points while standing clear of the spray path.
* **Zero-Pressure Verification Rule:** Before loosening any hydraulic plug, filter bowl, gauge port, or manifold fitting:
  1. Lower the upper ram onto safety blocks (or retract to `TDC` with mechanical lock pin engaged) and relieve all pilot circuits.
  2. Shut down and lock out the `22 kW` PMSM servo drive.
  3. Visually confirm the front glycerin-filled **`0–40 MPa` analog pressure gauge reads `0 MPa`** and verify `0.0 MPa` on HMI Screen 1 before power-off.
  4. Crack the fitting `1/4 turn` while draped with an oil-absorbent cloth to bleed any trapped micro-pressure.

### 4.2 Fluid Compatibility, Thermal Boundaries & Cavitation Prevention (**CAUTION**)
* **Approved Fluid Only:** Fill the `350 L` baffled reservoir exclusively with fresh **ISO VG 46 (`46#`) anti-wear mineral hydraulic oil** filtered through a `10 µm` transfer cart (`≤ ISO 4406 17/15/12`). Never mix different viscosity grades, fire-resistant phosphate esters, or water-glycol fluids with mineral oil—seal swelling and proportional valve spool stiction will result.
* **Cold-Oil Lockout (`< 15 °C`):** Never execute high-pressure compaction when reservoir oil is below `15 °C`. High cold viscosity starves the `63 cc/rev` internal gear pump suction line, causing severe cavitation erosion and servo overcurrent (`ALM-010`). Always run the `10–15 minute` `LOW-PRESSURE CIRCULATION` warm-up cycle (`3 MPa` at `600 RPM`) until oil reaches `≥ 20 °C`.
* **Over-Temperature Ceiling (`> 55 °C`):** Continuous operation above `55 °C` accelerates seal hardening, drops viscosity below internal gear pump lubrication limits, and induces thermal expansion drift beyond `±0.015 mm`. Immediately investigate cooler airflow or `15–25 L/min` water flow if HMI oil temperature crosses the `52 °C` amber pre-warning.
* **Hot Surface Burn Risk:** The rear hydraulic manifold, `22 kW` servo motor housing, and return-line oil cooler can reach **`60–75 °C`** during multi-shift production. Keep rear cabinet guards closed during operation and wear heat/oil-resistant gloves during post-run service.
* **Spill Containment:** Maintain a `≥ 400 L` secondary spill-containment pallet or shop floor bunding capacity and oil-absorbent spill kits near the machine to contain a worst-case rupture of the `350 L` tank. Clean even small floor drips immediately to eliminate slip hazards.

---

## 5. Electrical, Servo DC-Bus & Lockout/Tagout (`LOTO`) Precautions

### 5.1 Lethal Voltage & Stored Servo DC-Bus Energy (**DANGER**)
* The right-hand `IP54` electrical cabinet carries **`380V / 3-Phase / 50Hz`** incoming power (or custom `220V–480V` export supply) at up to `63–80 A` breaker capacity.
* **Lethal Stored Capacitor Energy (`~537–650 V DC`):** Even after rotating the Main Power Disconnect Switch to **`OFF`**, the `22 kW` PMSM servo drive inverter retains lethal **`537 V DC` nominal (up to `650 V DC` peak)** charge across its internal DC-bus electrolytic capacitors.
* **Mandatory Discharge Rule:** After isolating main power, **wait a minimum of `10 minutes`** until the servo drive `CHARGE` LED extinguishes completely, then verify **`< 30 V DC`** across the DC-bus terminals (`P+ / N-`) and **`0 V AC`** phase-to-phase and phase-to-ground using a calibrated **CAT III `1,000 V` multimeter** (Test-Before-Touch method) before contacting any busbar, motor cable, or braking resistor.
* **Permanent Magnet Back-EMF Warning:** Because the `22 kW` drive uses a **Permanent Magnet Synchronous Motor (PMSM)**, manually rotating the motor/pump shaft generates live AC voltage at the motor terminals even with main power disconnected. Never disconnect or touch motor phase leads (`U, V, W`) while the pump shaft can rotate.

### 5.2 Grounding, Cabinet Integrity & Environmental Electrical Rules (**WARNING**)
* **Protective Earth (`PE`):** Connect the dedicated chassis PE busbar (`≥ 10 mm²` copper conductor) to verified plant earth with resistance **`≤ 4 Ω`**. Never run the press on an ungrounded floating supply or share the PE lead with high-current arc-welding return clamps.
* **Conductive Powder Exclusion:** Keep the right-hand `IP54` electrical cabinet doors tightly latched and gasket-sealed whenever dry metal (Fe, Cu, SS) or carbide powder is present in the shop. Never prop open the electrical cabinet door to improve cooling—conductive dust settling onto servo inverter PCBs causes catastrophic phase-to-phase arc flash.
* **Wet-Hand & Liquid Prohibition:** Never operate the `10-inch` touchscreen HMI, pushbuttons, or disconnect handle with wet hands or oil-soaked gloves, and never wash down the press with pressurized water hoses.

### 5.3 Mandatory 6-Step Zero-Energy `LOTO` Procedure

Execute all six steps in exact sequence before performing mechanical, hydraulic, or electrical maintenance inside guarded zones:

1. **Notify & Park:** Inform shift supervisors; complete active stroke, park main ram onto certified mechanical safety blocks (or lock at `TDC`), and confirm `0 MPa` on the analog pressure gauge.
2. **Normal Stop:** Press **`SERVO DISABLE`**, allow `5 seconds` for clean drive shutdown, and rotate the Main Power Disconnect Switch to **`OFF`**.
3. **Lock & Tag:** Attach a personal safety padlock and dated/named **`DANGER — DO NOT OPERATE`** tag to the rotary disconnect hasp, plus lock out upstream compressed-air and cooling-water isolation valves if servicing auxiliaries.
4. **Release Stored Energy:** Wait **`≥ 10 minutes`** for servo DC-bus discharge; vent pneumatic FRL supply to `0 MPa`; confirm hydraulic gauge remains at `0 MPa` with ram mechanically blocked.
5. **Verify Zero Energy:** Test-Before-Touch with a CAT III `1,000 V` meter (`0 V AC`, `< 30 V DC`); attempt a momentary **`START`** command to confirm complete electrical isolation.
6. **Controlled Re-Energization:** After service, verify all tools/rags are removed, safety blocks cleared, guards reinstalled, personnel clear of perimeter, and remove personal locks only by the technician who applied them.

---

## 6. Powder Material EHS, Dust Control & Contamination Precautions

As a general-purpose `(G)` dry-powder press, the XTM-01(G) processes three distinct material families, each requiring dedicated occupational health and machine-protection controls:

| Powder Family | Primary Occupational & Safety Hazards | Machine Degradation Risks | Mandatory EHS & Housekeeping Controls |
| :--- | :--- | :--- | :--- |
| **Sintered Metal Powders (Fe, Cu, Stainless Steel, Bronze)** | Irritant inhalable dust; skin/eye irritation; conductive dust arc-flash risk; **combustible dust hazard** if ultra-fine reactive metals are misused | Conductive dust shorts `IP54` PCBs; magnetic iron fines cling to linear displacement scale causing `ALM-021` position drift | Run `LEV` dust hood at die bay; vacuum with grounded industrial vacuum; keep `IP54` cabinet sealed; **never run explosive Al/Mg/Ti powders** |
| **Technical Ceramics (Al₂O₃, ZrO₂, Steatite)** | Respirable crystalline/mineral dust; severe mechanical eye/skin abrasion | Extreme hardness (`Mohs 8–9`) scores `4 × Ø95 mm` hard-chrome columns (`HRC 55–58`), destroys rod wipers, and abrades `Ø320 mm` seals | Mandatory `P100 / FFP3` respirator + `LEV`; wipe columns every shift with lint-free oiled cloth; verify column dust wipers daily |
| **Cemented Tungsten Carbide (WC-Co)** | **Toxic cobalt binder** — recognized respiratory sensitizer & occupational carcinogen (strict exposure limits `≤ 0.02 mg/m³` TWA); heavy-metal ingestion risk | High-density abrasive slurry if mixed with hydraulic oil mist; rapid wear on die-table guideways and feeder-shoe rails | **Mandatory `HEPA H13/H14` local extraction**, `P100 / FFP3` respirator, disposable nitrile gloves, wet-wipe or `HEPA` vacuum only; strict personal hygiene before breaks |

### Strict Powder Handling Prohibitions (**DANGER / WARNING**)
* **NOT ATEX / Explosion-Proof Rated:** The standard XTM-01(G) electrical cabinet, `22 kW` PMSM motor, and light curtains are **not** certified for `ATEX Zone 20/21/22` or `NFPA 652` explosive dust atmospheres. **Strictly prohibit** magnesium, aluminum, titanium, zirconium hydride, pyrotechnic, or volatile solvent-wetted explosive powders unless a custom certified explosion-proof machine build is engineered.
* **Absolute Ban on Compressed-Air Blow-Down & Dry Sweeping:** Never use compressed-air guns to blow metal, ceramic, or carbide dust off the `650 × 650 mm` worktable, die set, or clothing. Compressed air forces abrasive particles past column dust wipers into hydraulic seals, drives conductive fines into electrical vents, and launches hazardous respirable cobalt/ceramic clouds into the operator breathing zone. Use **grounded `HEPA`-filtered industrial vacuums** and damp lint-free wipes exclusively.

---

## 7. Rigging, Floor Loading & Environmental Site Precautions

### 7.1 Heavy Rigging & High Center-of-Gravity Tip-Over Prevention (**DANGER**)
* **Mass & Tall Geometry:** The XTM-01(G) weighs approximately **`7,800 kg` net** (`~9,300 kg` gross operating weight with `350 L` oil and heavy multi-platen tooling) with a tall vertical profile (`1,850 × 1,550 × 3,450 mm`) and an elevated center of gravity driven by the upper `Ø320 mm` hydraulic crown.
* **Lifting Rules:**
  * Use exclusively an overhead crane or mobile crane rated **`≥ 12,000 kg` (`12T` minimum)** with certified spreader bar and Grade 80/100 rigging slings (`≥ 10T` WLL) attached strictly to the designated top crown lifting lugs.
  * Never lift the machine by the `4 × Ø95 mm` guide columns, upper ram platen, right-hand electrical cabinet, or rear hydraulic manifold piping.
  * When transporting on heavy machinery skates across a shop floor, keep tilt angle strictly **`≤ 3°`**, move at walking creep speed on clean, level concrete, and clear all personnel from the potential fall radius (`≥ 4.5 m`).

### 7.2 Foundation, Floor Bearing & Environmental Boundaries (**CAUTION**)
* **Foundation Rating:** Install on a level, reinforced **`C30` (or `≥ 30 MPa`) industrial concrete floor slab at least `250 mm` thick**, capable of supporting `~3.24 t/m²` distributed load (`~9,300 kg` gross operating mass) and concentrated anchor-pad bearing stress without settling. Level the base frame within **`≤ 0.20 mm/m`** in both X and Y axes using precision machinist levels before grouting/torquing anchor bolts.
* **Ambient Operating Limits:**
  * Ambient air temperature: **`5–40 °C`** (avoid direct sunlight on the `10-inch` HMI or linear encoder and avoid freezing drafts that drop oil below `15 °C`).
  * Relative humidity: **`20–85% RH`**, strictly non-condensing.
  * Altitude: `≤ 1,000 m` above sea level without servo-drive derating (derate continuous motor current `1%` per `100 m` between `1,000 m` and `2,000 m`).
  * Clearances: Maintain **`≥ 800 mm`** rear/side ventilation and maintenance access clearance around the oil cooler and electrical cabinet, plus **`≥ 1,500 mm`** front operator clearance.

---

## 8. Safety Interlock Integrity & Prohibited Modifications

The XTM-01(G) incorporates redundant safety hardware required under **ISO 16092-3**. Tampering with or bypassing any safety device immediately voids safe operating status and exposes personnel to lethal hazard:

* **Zero-Tolerance Bypass Ban:** Never tape down, jumper, mute, or disable:
  1. The front compaction-bay **Safety Light Curtain** (`ALM-002`).
  2. The **Dual-Hand Anti-Tie-Down Start Pushbuttons** (`≤ 0.5 s` synchronization check).
  3. The dual-channel **Emergency Stop (`E-STOP`)** mushroom switches (`ALM-001`).
  4. The rear power-pack **Guard Door Interlock Switches**.
  5. The mechanical **Main Hydraulic Safety Relief Valve** (sealed at **`26.0 MPa`** max—never crank upward to force `> 2,000 kN` output).
  6. Software over-stroke (`BDC + 1.0 mm`) and setup speed/pressure caps (`≤ 10 mm/s`, `≤ 3.0 MPa` in `INCH / SETUP`).
* **No Unauthorized Structural or Control Modifications:** Never weld brackets onto the stress-relieved `Q345B` main frame, drill mounting holes into the `650 × 650 mm` bolster outside engineered T-slot zones, or alter PLC safety-relay ladder logic without written engineering authorization from XTM.
* **Daily Verification Mandate:** If any safety test fails during the shift-start checklist (e.g., light curtain does not trip `ALM-002` with a `Ø30 mm` test rod, or `E-STOP` fails to drop servo enable), **tag the machine OUT OF SERVICE immediately** until repaired and verified by Maintenance.

---

## 9. Emergency Response Quick-Reference Matrix

| Emergency Event | Immediate First Action (`0–15 Seconds`) | Follow-Up Stabilization & Medical / Safety Action |
| :--- | :--- | :--- |
| **Personnel Crushed / Trapped in Bay** | Hit nearest red **`E-STOP`** immediately; call site emergency medical response (`EMS`). | **Do not randomly jog valves.** Switch to `INCH / SETUP` only under qualified supervisor control to slowly lift **`RAM UP`** (or manually open emergency ram-lift circuit if power lost) while stabilizing victim. |
| **High-Pressure Hydraulic Fluid Injection Injury** | Hit **`E-STOP`**, isolate machine power, and treat as a **critical surgical emergency** even if the puncture looks tiny or painless. | Transport immediately to an emergency trauma hospital; inform physicians the fluid is **ISO VG 46 mineral hydraulic oil injected at up to `25 MPa` (`3,626 psi`)** (bring oil SDS). |
| **Electrical Arc / Oil Fire** | Hit **`E-STOP`** and trip upstream `63–80 A` MCCB main breaker **only if safe to reach**. Sound facility fire alarm. | Use **`CO₂` or Class BC/ABC Dry Chemical extinguisher** exclusively. **NEVER use water** on energized `380V` cabinets or burning ISO VG 46 hydraulic oil. |
| **Die Punch Jammed Under Trapped Residual Force** | Hit **`E-STOP`**; keep all personnel outside shatter line of sight (`≥ 3 m`). | Never hammer or pry a carbide punch under trapped pressure. Maintenance executes controlled manual hydraulic bleed to `0 MPa` on the analog gauge before cautious `INCH` retraction. |
| **Major Hydraulic Oil (`350 L`) or Toxic Carbide Dust Spill** | Hit **`E-STOP`**; barricade area; isolate floor drains immediately. | For oil: deploy absorbent booms/pads and dispose as regulated industrial waste. For `WC-Co` dust: don `P100 / FFP3` respirator + nitrile gloves and collect strictly via **`HEPA H13/H14` vacuum** (zero sweeping or air-blowing). |
