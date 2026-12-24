# Materials Procurement Guide — XTM-01(G) 200T General Purpose Servo Hydraulic Powder Forming Machine

* **Document ID:** `XTM-01G-MAN-05`
* **Revision:** `v1.0`
* **Applicable Equipment:** `XTM-01(G)` — 200T General Purpose Servo Hydraulic Powder Forming Machine
* **Section:** `05 / 11` — Materials Procurement Guide

---

## 1. Document Scope, Sourcing Architecture & Criticality Classification

### 1.1 Dual Procurement Scope
This guide establishes the technical sourcing standards, global brand equivalency tables, critical-path ordering schedules, anti-substitution purchase clauses, vendor qualification rules, and MRO spare-parts kits for the **XTM-01(G) 200T General Purpose Servo Hydraulic Powder Forming Machine**. It serves two operational workflows:
* **Build & Integration Sourcing (OEM / Production Team):** Purchasing heavy structural steels (`Q345B`), forged cylinder barrels (`45#`), precision guide columns (`4 × Ø95 mm`), `22 kW` PMSM servo-hydraulic power units, `IP54` control hardware, and certified `PL e / SIL 3` safety components to manufacture or overhaul `XTM-01(G)` units.
* **Site Preparation & Lifecycle MRO Sourcing (End-User Plant):** Purchasing local civil anchoring materials, `400 L` ISO VG 46 hydraulic fluid, offline filtration carts, export-voltage electrical feeders, preventive filter/seal consumables, and powder-metallurgy die-set tooling prior to commissioning and across continuous `4–8 strokes/min` operation.

### 1.2 Four-Tier Criticality & Sourcing Control Matrix

| Sourcing Tier | Component Scope (`XTM-01(G)`) | Risk Impact of Downgrade | Mandatory Purchasing Control |
| :--- | :--- | :--- | :--- |
| **Tier A — Safety & Precision Critical** | Type 4 / SIL 3 light curtain, `K1` safety relay, `E-STOP` loops, `0.005 mm` linear scales, `0–40 MPa` pressure transmitter, `26.0 MPa` relief valve, `DN80` pre-fill valve | Lethal crush hazard, `±0.015 mm` accuracy collapse, or catastrophic decompression shock | **Zero unauthorized substitutions.** Approved Tier-1 brands only; mandatory `CE / TÜV` or serial calibration cert per unit |
| **Tier B — Heavy Structural & Long-Lead Forgings** | `Q345B` pedestal/crown plates, `650 × 650 × 110 mm` `45#` bolster, forged `Ø320/Ø440` & `Ø160/Ø210` barrels, `4 × Ø95 × 2,350 mm` chrome columns | Fatigue cracking at `2,000 kN`, crown deflection `> 0.04 mm`, or rapid column abrasion in ceramic/carbide dust | Issue POs on **Day 1**; enforce `EN 10204 3.1` Mill Test Certificates (`MTC`), `UT` Level II flaw reports, and thermal stress-relief charts |
| **Tier C — Servo-Hydraulic & Control Assemblies** | `22 kW` PMSM motor & drive, `63 cc/rev` internal gear pump, ISO 7368 manifold cartridges, PLC/`10-inch` HMI, `10 µm / 25 µm` filters, heat exchanger, cylinder seals | Noise `> 72 dB(A)`, oil overheating `> 55 °C`, proportional spool stiction, or extended spare-parts downtime | Dual-source on open ISO/DIN mechanical & electrical footprints (`SAE-C`, `ISO 7368`, `Modbus-TCP / EtherCAT`) |
| **Tier D — Commodity Hardware & Site Consumables** | `Grade 8.8 / 10.9` fasteners, `E355` steel tubing, `4SP/4SH` hoses, `M24` chemical anchors, non-shrink grout, `400 L` ISO VG 46 oil, `G4/M5` fan mats | Oil seepage, fastener loosening, or anchor creep if uncertified commodity stock is used | Local authorized industrial distributors; require batch `CoA / SDS` and ISO 898-1 head-stamp verification |

---

## 2. Global Brand Equivalency & Qualified Drop-In Reference Matrix

To prevent single-vendor supply bottlenecks and simplify overseas MRO maintenance, all Tier A and Tier C assemblies are specified around **standardized industrial footprints** with vetted Tier-1 (global benchmark) and Tier-2 (industrial value-engineered) drop-in equivalents:

| BOM Ref | Subsystem / Component | Locked Engineering Envelope | Tier-1 Global Benchmark Brands | Qualified Tier-2 / Regional Equivalents | Mandatory Interface / Footprints |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`HYD-01` / `ELC-03`** | `22 kW` PMSM Servo Motor & Servo Drive Inverter | `22 kW` cont., `2,000 RPM`, `150%` peak (`60 s`), `IP54`, resolver feedback, `3 kW` braking resistor | `Siemens`, `Bosch Rexroth`, `Yaskawa`, `Phase Motion Control` | `Inovance (IS580 / MD810)`, `Delta (ASDA / VFD-VJ)`, `Veichi` | `SAE-C` bellhousing flange; `4–20 mA` / `0–10 V` / `CANopen / EtherCAT` PID pressure-flow bus |
| **`HYD-02`** | `63 cc/rev` High-Pressure Internal Gear Pump | `63 cc/rev`, `25 MPa` cont. / `31.5 MPa` peak, `≤ 72 dB(A)`, bi-rotational hold-capable | `Voith (IPV 5-64)`, `Bucher (QX63)`, `Eckerle (EIPS2-064)`, `Sumitomo (QT52-63)` | `Sunny (HG2-63)`, `Hengli` high-pressure internal gear series | `SAE-C` 2-bolt/4-bolt mount; `DN65` SAE Code 61 suction / `DN25` Code 62 delivery |
| **`HYD-06` / `HYD-07`** | `DN80` Pre-Fill Valve & Manifold Cartridge Valves | `31.5 MPa` rated, `NG16 / NG25` logic cartridges, `24V DC` proportional & directional valves, sealed `26.0 MPa` relief | `Bosch Rexroth`, `Parker Hannifin`, `Atos`, `Yuken` | `Huade`, `Taifeng`, `Northman` (`ISO 7368` / `DIN 24342` compliant) | **`ISO 7368` (`DIN 24342`)** cavity machining + `DIN 43650` `24V DC` coil plugs |
| **`HYD-08` / `HYD-09`** | `10 µm` Pressure & `25 µm` Return Filters | Fiberglass `β10 ≥ 200` (`31.5 MPa`), `β25 ≥ 200` (`200 L/min`), `0.35 MPa` `24V DC` ΔP switch | `Hydac`, `Parker`, `Donaldson`, `MP Filtri` | `Leemin (Liming)`, `Dawn`, `Wuxi` industrial filter housings | Standard spin-in cartridge dimensions; `24V DC` NC/NO electrical clogging contact |
| **`HYD-10`** | Hydraulic Oil Heat Exchanger (`≥ 10 kW`) | Water-cooled (`15–25 L/min`, `≤ 30 °C`) or Air-cooled (`ΔT = 15 °C`) | `Alfa Laval`, `SWEP`, `Bowman`, `Hydac (OK-EL)` | `Onda`, `Baode`, `Cooled-Tech` industrial exchangers | `DN40` BSPP/SAE return oil ports; `G1` water ports + `40-mesh` Y-strainer |
| **`SEL-01`** | Cylinder Seals & Abrasive-Dust Wipers | `AU/EU` polyurethane rod U-cups, bronze-PTFE piston glyd-rings, double-lip AU wipers, `90A FKM` O-rings | `Trelleborg`, `Hallite`, `NOK`, `Parker Prädifa`, `Freudenberg (Merkel)` | `SKF Economos`, `Kastas` (heavy-duty mineral-oil grade only) | Standard `ISO 5597` / `ISO 7425` gland grooves (`Ø320`, `Ø160`, `Ø100` bores) |
| **`ELC-04` / `ELC-05`** | Industrial PLC & `10-Inch` Color HMI | `≤ 1 ms` scan, `32 DI / 24 DO`, `16-bit` analog (`4 AI / 2 AO`), `IP65` front HMI (`≥ 100` recipes, USB CSV) | `Siemens (S7-1200/1500 + TP1000)`, `Mitsubishi (FX5U)`, `Omron (NX1P2)` | `Inovance (H5U / Easy521)`, `Delta (AS200)` + `Weintek (cMT)` / `Kinco` | `24V DC` I/O; `Modbus-TCP` & `RS485` open slave registers for line integration |
| **`ELC-06`** | Closed-Loop Linear Displacement Transducers | Non-contact magnetostrictive, `0.005 mm` res., `±0.01 mm` rep., `IP67`, `350 mm` + `200 mm` active strokes | `Balluff (BTL)`, `MTS Temposonics (R-Series)`, `Novotechnik`, `Gefran` | `Sowin`, `Miracle / Miran` industrial magnetostrictive (rod/profile style) | `4–20 mA` / `0–10 V` or `SSI` output; `M12` shielded connector |
| **`ELC-07`** | Hydraulic Pressure Transducer (`0–40 MPa`) | Flush-diaphragm stainless `316L`, `0–40 MPa`, `4–20 mA`, `≤ ±0.25% FS`, `IP65` | `WIKA`, `Danfoss (MBS 3000)`, `Trafag`, `IFM` | `Huba Control`, `Keller` industrial pressure series | `G1/4` DIN 3852-E with `FKM` seal; `DIN 43650` / `M12` plug |
| **`ELC-09` / `ELC-10`** | Safety Light Curtain & `K1` Safety Relay | `IEC 61496 Type 4`, `ISO 13849 PL e / SIL 3`, `30 mm` pitch, `≥ 700 mm` height, `≤ 15 ms` | `Sick (deTec4)`, `Keyence (GL-R)`, `Omron (F3SG)`, `Pilz (PNOZ)` | `Datalogic`, `Leuze`, `Reer` (`TÜV` `PL e` certified exclusively) | Dual `OSSD` safety outputs (`24V DC`); zero non-safety photo-eye substitution |
| **`CON-01`** | Anti-Wear Hydraulic Oil (`400 L`) | **ISO VG 46 (`46#`)** HM mineral anti-wear (`VI ≥ 98`, `≤ ISO 4406 17/15/12` post-transfer) | `Mobil DTE 25` (or `DTE 10 Excel 46`), `Shell Tellus S2 MX 46`, `Castrol Hyspin AWS 46` | `TotalEnergies Azolla ZS 46`, `Chevron Rando HD 46`, `Sinopec L-HM 46` | Sealed `200 L` steel drums with batch `CoA` & `SDS`; never mix viscosity/base stocks |

---

## 3. Master Lead-Time Schedule & Critical-Path Order Sequencing

To complete an `XTM-01(G)` build or major rebuild inside a **`7–8 week`** procurement-to-assembly window without shop-floor idle time, purchasing must release orders in **four staggered waves** aligned to the fabrication critical path:

| Procurement Wave | Release Timing | Target Material Packages | Typical Lead Time | Critical-Path Dependency |
| :--- | :---: | :--- | :---: | :--- |
| **Wave 1 — Long-Lead Forgings & Heavy Steel** | **Week 0 (Day 1)** | `Q345B` heavy plates (`35–70 mm`), `45#` bolster block (`650 × 650 × 110 mm`), forged `Ø320/Ø440` & `Ø160/Ø210` cylinder barrels, `4 × Ø95 × 2,350 mm` chrome columns, `8 × M85 × 3` split locknuts | **`4–6 Weeks`** *(incl. welding, `580–620 °C` stress relief, CNC boring & chrome plating)* | Drives overall build completion; any forging UT rejection adds `2–3 weeks` |
| **Wave 2 — Precision Servo-Hydraulics & Safety** | **Week 0 (Day 3)** | `63 cc/rev` internal gear pump, `DN80` pre-fill valve, proportional/logic cartridges (`ISO 7368`), `22 kW` PMSM motor & drive, Type 4 light curtain, `K1` safety relay, magnetostrictive linear scales | **`2–5 Weeks`** *(tier-1 stock `2 wks`; custom export voltage `4–5 wks`)* | Needed before manifold gun-drilling sign-off and electrical panel wiring |
| **Wave 3 — Fabrication, Tanks & Piping** | **Week 2** | Gun-drilled `45#` manifold block, `350 L` main tank + `120 L` pre-fill tank, `IP54` steel cabinet shell, `Q235B` outer guards, `8 mm` polycarbonate shields, `E355` tubing, `EN 856 4SP` hoses, `10 µm / 25 µm` filters, heat exchanger, `ZCuSn10Pb1` bushings, `SEL-01` seals | **`2–3 Weeks`** | Arrives simultaneously with machined frame & finished cylinders in Week 5 |
| **Wave 4 — Fasteners, Wiring & Site Readiness** | **Week 4** *(or `3 Weeks` before plant delivery)* | `Grade 8.8 / 10.9` fastener kit, `3 × 16 mm² + 10 mm² PE` cables, `63/80 A` Type-D MCCB, `6 × M24 × 300 mm` anchors + resin, `6–8` bags non-shrink grout, `400 L` ISO VG 46 oil, `10 µm` transfer cart, safety blocks, `LEV / HEPA` hood | **`1–2 Weeks`** | Must be staged on customer shop floor prior to crane rigging day |

---

## 4. Technical RFQ Specification Clauses & Anti-Substitution Guardrails

Attach the following **binding technical clauses** directly to Request for Quotation (`RFQ`) and Purchase Order (`PO`) documents. Any vendor proposal that violates an **Anti-Substitution Guardrail** must be disqualified automatically:

| Procurement Package | Mandatory Technical PO Clause (Copy into RFQ) | Common Cost-Cutting Substitution to REJECT | Engineering Failure Prevented (Rule #0) |
| :--- | :--- | :--- | :--- |
| **1. Main Frame & Bolster Steel (`STR-01` to `STR-04`)** | Structural weldments strictly `Q345B` (`≥ 345 MPa` yield) with full-penetration UT-tested primary load welds and documented furnace thermal stress relief (`580–620 °C`, chart required). Lower bolster strictly normalized `45#` steel (`650 × 650 × 110 mm`), ground flatness `≤ 0.02 mm`. | Substituting `Q235B` (`235 MPa` yield) plates or skipping furnace stress relief (using vibration-only relief). | Permanent frame warping, weld-toe fatigue cracking under `2,000 kN` cycling, and bolster indentation. |
| **2. Forged Cylinder Barrels & Columns (`CYL-01`, `CYL-03`, `STR-05`)** | `Ø320/Ø440 mm` and `Ø160/Ø210 mm` barrels strictly forged `45#` steel with `EN 10204 3.1 MTC` and `UT Level II` flaw report; honed `H8` (`Ra ≤ 0.4 µm`). `4 × Ø95 mm` columns strictly `45#` induction hardened (`HRC 55–58`, `2.5–3.5 mm` case) + `0.04–0.05 mm` hard chrome (`Ra ≤ 0.2 µm`). | Substituting thin-wall rolled seamless pipe (`wall < 50 mm`), un-hardened mild chrome rods (`HRC < 40`), or flash chrome (`< 0.02 mm`). | Barrel hoop fatigue rupture at `25 MPa`; immediate chrome scoring from `Mohs 8–9` ceramic/carbide dust. |
| **3. High-Pressure Servo Pump (`HYD-02`)** | `63 cc/rev` high-pressure **internal gear pump**, continuous `25 MPa` / peak `31.5 MPa`, rated for bi-rotational zero-RPM servo pressure hold, acoustic emission `≤ 72 dB(A)` at `1 m`. | Substituting noisy external gear pumps (`> 80 dB(A)`) or low-pressure vane pumps (`≤ 17.5 MPa` cont.). | Acoustic failure (`> 72 dB(A)`), rapid volumetric wear during slow `4–9 mm/s` full-load pressing, and pressure bleed-off during dwell. |
| **4. Cylinder Seals & Dust Wipers (`SEL-01`)** | Polyurethane (`AU/EU`) U-cup rod seals, bronze-filled `PTFE` stepped piston glyd-rings, double-lip `AU` heavy dust scrapers, and `90 Shore A FKM` static O-rings with `PTFE` backup rings. | Substituting generic `70 Shore A NBR` (`Buna-N`) O-rings and single-lip wiper rings. | O-ring extrusion blow-out at `24.87 MPa` (`3,626 psi`), thermal hardening above `50 °C`, and abrasive powder ingress into rod glands. |
| **5. Safety Light Curtain & Interlocks (`ELC-09`, `ELC-10`)** | `IEC 61496 Type 4`, `ISO 13849 PL e / SIL 3` safety light curtain (`30 mm` pitch, `≥ 700 mm` height, dual `OSSD`) paired with `Cat. 4` safety relay `K1` and dual `NC` `E-STOP` loops. `CE / TÜV` certificate required. | Substituting Type 2 curtains or industrial non-safety area/through-beam photoelectric sensors. | Failure to halt `2,000 kN` downstroke on single-channel fault; legal non-compliance under `ISO 16092-3`. |
| **6. Structural Fasteners & Hoses (`PIP-02`, Sec. 5.1)** | Cylinder and piston-rod flanges strictly ISO 898-1 **Grade `10.9`** with head markings & batch cert. High-pressure hoses strictly `EN 856 4SP / 4SH` (`≥ 35 MPa` working / `≥ 140 MPa` burst). | Substituting unmarked `Grade 4.8 / 8.8` bolts on `Ø320 mm` crown flange or `2SN` 2-wire braided hoses (`~21 MPa` limit). | Flange stud yield/shearing at `2,000 kN` or catastrophic hose burst fluid-injection injury. |

---

## 5. Export-Voltage Electrical Procurement Sizing Matrix

Because `XTM-01(G)` supports international deployment (`220V / 380V / 415V / 440V / 480V`, `50/60 Hz`), purchasing teams must match the `22 kW` servo drive, upstream MCCB, and copper feeder cable strictly to the destination plant voltage (calculated for `25 kW` total installed load at `pf = 0.88`, `η = 0.92`):

| Destination Grid Voltage | Full-Load Current (`FLA`) | Recommended Upstream MCCB (Type D) | Minimum Copper Supply Cable (`3P + PE`) | Servo Drive & Control Transformer Procurement Note |
| :--- | :---: | :---: | :---: | :--- |
| **`220V / 3-Phase / 60Hz`** | **`81.0 A`** | **`125 A` MCCB** | `3 × 35 mm² + 1 × 16 mm² PE` | Order native `220V`-class `22 kW` servo drive **or** add a `35 kVA` dry-type step-up transformer (`220V → 380V`) outside cabinet |
| **`380V / 3-Phase / 50Hz`** *(Standard)* | **`46.9 A`** | **`63 A` or `80 A` MCCB** | `3 × 16 mm² + 1 × 10 mm² PE` | Standard `380–440V` servo inverter; `24V DC` switch-mode control PSU (`100–240V AC` wide input) |
| **`415V / 3-Phase / 50Hz`** | **`43.0 A`** | **`63 A` MCCB** | `3 × 16 mm² + 1 × 10 mm² PE` | Compatible with standard `380–440V` servo drive; verify braking-resistor trigger voltage threshold |
| **`440V / 3-Phase / 60Hz`** | **`40.5 A`** | **`63 A` MCCB** | `3 × 16 mm² + 1 × 10 mm² PE` | Verify cooler fan motor (if air-cooled) is `60 Hz`-rated (`1.2×` speed / higher fan load at `60 Hz`) |
| **`480V / 3-Phase / 60Hz`** | **`37.1 A`** | **`63 A` MCCB** | `3 × 10 mm²` (or `6 AWG`) + `10 mm² PE` | **Order native `480V`-class servo inverter (`380–480V` rated)** + `480V/230V` control transformer; never connect a `380V`-max inverter directly to `480V` |

---

## 6. Vendor Qualification Scorecard & Mandatory Documentation Deliverables

### 6.1 100-Point Technical Vendor Evaluation Rubric (`PASS ≥ 80 / 100`)

Before adding any new mill, foundry, machining shop, or automation distributor to the Approved Vendor List (`AVL`), Procurement and Quality Engineering must score the candidate across five weighted dimensions:

| Evaluation Pillar | Weight | Verification Criteria | Disqualification Floor |
| :--- | :---: | :--- | :---: |
| **1. Certifications & Compliance** | `25 pts` | Valid `ISO 9001:2015`; `CE / TÜV` (safety/electrical); `PED` / pressure-vessel or `UT Level II` qualification (cylinders/forgings) | `< 18 pts` or expired safety certs |
| **2. Metallurgy & Traceability Systems** | `25 pts` | Heat-number stamping on steel/forgings; `EN 10204 3.1 MTC` issuance; calibrated CMM / hardness / profilometer / bench-test rigs | `< 20 pts` (zero traceability = instant reject) |
| **3. Technical & Process Capability** | `20 pts` | In-house furnace stress relief, deep-hole honing (`H8` at `Ø320 mm`), hard-chrome plating control, or authorized Tier-1 distribution letter | `< 15 pts` |
| **4. Lead-Time & Stock Reliability** | `15 pts` | Proven on-time delivery (`OTD ≥ 95%`), buffer stock for wear items (`10 µm / 25 µm` filters, seals, coils), transparent backlog reporting | `< 10 pts` |
| **5. Warranty, Packaging & Commercial Terms** | `15 pts` | Minimum `12–24 month` defect replacement warranty, export-grade VCI / capped-port packaging, competitive TCO pricing | `< 10 pts` |

### 6.2 Mandatory Purchase Order (`PO`) Document Packet (No Docs = Hold Payment)
Require every Tier A and Tier B shipment to include a bound digital + paper QA dossier matching the PO serial numbers:
1. **`EN 10204 3.1` Material Test Certificates (`MTC`):** Chemical + tensile yield proof for `Q345B` plates, `45#` bolster, `4 × Ø95 mm` columns, and forged cylinder barrels.
2. **NDT, Heat-Treatment & Plating Reports:** `UT Level II` ultrasonic scan sheets (`Ø320` & `Ø160` barrels), furnace stress-relief time-temperature recorder charts (`580–620 °C`), Rockwell hardness reports (`HRC 55–58`), and eddy-current chrome thickness logs (`≥ 0.04 mm`).
3. **Hydraulic & Electrical Bench Certificates:** Pressure-test (`31.5 MPa` hydrostatic proof) and volumetric-efficiency logs for cylinders, `63 cc/rev` pump, and `DN80` pre-fill valve; `CE / TÜV` `PL e / SIL 3` certificates for light curtain and `K1` safety relay.
4. **Fluid & Chemical Compliance:** Batch Certificate of Analysis (`CoA`) and `GHS`-compliant Safety Data Sheet (`SDS`) for `400 L` ISO VG 46 hydraulic oil and chemical anchor resin.

---

## 7. End-User Site Installation & Recommended 2-Year Spare-Parts Procurement Kits

### 7.1 Pre-Delivery Site Preparation Kit (Order `3 Weeks` Before Machine Arrival)
End-user plant purchasing should confirm all nine items are on-site prior to crane arrival so installation and `SAT` complete without delay:
1. **`400 L` ISO VG 46 (`46#`) Anti-Wear Hydraulic Oil** (`2 × 200 L` sealed steel drums — `Mobil DTE 25`, `Shell Tellus S2 MX 46`, or approved equivalent) + **`10 µm` Portable Offline Transfer Filter Cart**.
2. **`6 sets` `M24 × 300 mm` Grade `8.8` Anchor Studs** + **`3–4` Cartridges (`400 mL`) ETA Option-1 Epoxy/Vinylester Anchor Resin** + `Ø28 mm` drill bit/brush kit.
3. **`6–8` Bags (`25 kg`) Non-Shrink Industrial Machinery Grout** (`≥ 60 MPa`) + **`6` Pairs Steel Leveling Wedges & Peel Shims**.
4. **Upstream Electrical Drop Materials:** Export-matched Type-D `MCCB` (`63–125 A` per Section 5) + copper supply cable + `≤ 4 Ω` dedicated earth bonding terminal.
5. **Cooling Utility Hookup:** `DN25` supply/return water isolation valves + `40-mesh` inline Y-strainer (for water-cooled builds).
6. **Certified Mechanical Safety Blocks:** `2 ×` matched safety-yellow steel/laminated blocks rated `≥ 30 kN` static load each.
7. **Dust Extraction & EHS Station:** Local exhaust ventilation (`LEV`) hood (`HEPA H13/H14` vacuum + `P100/FFP3` respirators mandatory for `WC-Co` carbide or technical ceramics) + `≥ 400 L` oil spill containment kit.
8. **Cleaning & Assembly Consumables:** Low-odor mineral spirits, lint-free cotton wipers, `MoS₂` anti-seize paste, `FKM` O-ring grease.
9. **SAT Test Block:** Certified machined steel compression spacer block (`≥ 300 × 300 mm` face, `≥ 2,500 kN` rated) if commissioning without production die sets.

### 7.2 Tiered MRO Spare-Parts Procurement Packages (Post-Commissioning Uptime)

| Package Level | Target Operating Profile | Included Spare Items & Quantities | Recommended Stocking Window |
| :--- | :--- | :--- | :--- |
| **Kit A — Essential First-Year Maintenance Kit** | `1-shift` (`2,000 hrs/yr`), standard metal PM | `3 ×` `10 µm` pressure filter elements (`CON-02`), `3 ×` `25 µm` return filter elements (`CON-03`), `12 ×` `IP54` cabinet fan filter mats (`CON-05`), `8 ×` `Ø95 mm` polyurethane column dust wipers (`CON-04`), `2 ×` `24V DC` solenoid valve coils, `1` fuse/relay assortment | Order together with press PO (ships inside accessory crate) |
| **Kit B — Standard 2-Year High-Uptime Kit** | `2-shift` (`4,000 hrs/yr`), abrasive ceramics or `WC-Co` carbide | Everything in **Kit A** **+** `1` complete cylinder seal overhaul kit (`SEL-01` for `Ø320`, `Ø160`, `2 × Ø100`), `1 ×` `0–40 MPa` pressure transducer (`ELC-07`), `1 ×` `PT100` oil temp probe, `1 ×` elastomer pump-coupling spider (`98A`), `1 ×` `E-STOP` contact block & Mode Key spare | Maintain as rolling min/max crib stock (`reorder at 50%`) |
| **Kit C — Zero-Downtime Strategic Spares Kit** | `3-shift` (`6,000+ hrs/yr`), automated production line or remote overseas plant | Everything in **Kit B** **+** `1 ×` `63 cc/rev` spare internal gear pump (`HYD-02`), `1 ×` spare `350 mm` magnetostrictive linear scale (`ELC-06`), `1 ×` spare `K1` safety relay (`ELC-10`), `1 ×` spare proportional relief cartridge, `1 ×` `3 kW` servo braking resistor | Dedicated climate-controlled plant spares locker (`< 25 °C`, `< 60% RH`) |

---

## 8. Logistics Packaging, Receiving Storage & Shelf-Life Controls

High-precision hydraulic and electro-mechanical components fail prematurely when mishandled in transit or improperly stored before assembly. Enforce these receiving and warehousing rules on every inbound purchase order:

| Material Group | Mandatory Vendor Packaging Standard | Receiving Inspection & Warehouse Storage Rule | Shelf-Life / Preservation Limit |
| :--- | :--- | :--- | :--- |
| **`4 × Ø95 mm` Hard-Chrome Columns & Machined Bolster** | Coated in anti-rust oil, wrapped in **VCI (Vapor Corrosion Inhibitor) paper + spiral PVC sleeve**, isolated individually in notched timber cradles | **Zero metal-on-metal contact**; reject any unit with dented chrome or surface rust pits; store flat on timber dunnage indoors (`< 70% RH`) | Re-inspect & re-oil every `6 months` if stored long-term |
| **Hydraulic Pump (`63 cc`), Valves & `DN80` Pre-Fill** | Flushed with preservative oil; **all ports sealed with threaded steel/heavy plastic dust plugs** (`ISO 4406` protection); sealed VCI polybag | Never remove port plugs until final manifold assembly; reject units with unsealed open ports or cardboard plugs | `24 months` sealed; rotate pump shaft `90°` every `6 months` |
| **`22 kW` Servo Drive, PLC, HMI & Linear Scales** | Anti-static (`ESD`) foil barrier bags with desiccant packs and humidity indicator cards inside double-walled foam cartons | Store in climate-controlled room (`10–35 °C`, `< 60% RH`); **reform servo DC-bus electrolytic capacitors** via variac/staged voltage if stored unpowered `> 12 months` | Capacitor reforming mandatory after `12–24 months` shelf storage |
| **Elastomer Seal Kits (`AU` Polyurethane, `PTFE`, `FKM`)** | Opaque UV-blocking vacuum-sealed pouches labeled with **cure date & compound code (`ISO 2230`)** | Store flat (never hung on hooks or folded) in cool, dark cabinet (`15–25 °C`), away from electric motors/ozone sources and direct sunlight | `AU` Polyurethane: `5 years` max; `FKM` / `PTFE`: `10 years` max (`ISO 2230`) |
| **`400 L` ISO VG 46 Hydraulic Oil Drums** | Refinery-sealed tamper-evident `200 L` steel drums | Store indoors horizontally (bungs at `3` and `9 o-clock` to prevent water breathing) or under weatherproof drum covers; filter via `10 µm` cart before tank transfer | `36 months` unopened; verify moisture `< 0.05%` if stored `> 12 months` |

---

## 9. Procurement Risk Mitigation & Total Cost of Ownership (`TCO`) Strategy

1. **Eliminate Single-Source Lock-In via Standard Footprints:** Never allow a hydraulic vendor to cut proprietary manifold cavities. Enforcing **`ISO 7368` (`DIN 24342`)** cartridge ports, **`SAE-C`** pump bellhousings, and **`4–20 mA / Modbus-TCP`** sensor signals ensures that if any Tier-1 brand faces an `8-week` global allocation delay, an approved equivalent from Section 2 drops in with zero machining rework.
2. **Audit `TCO` Against False Unit-Price Savings:**
   * A cheap external gear pump saves `~25%` upfront but raises shop noise above `78 dB(A)` and wears out under `4–9 mm/s` continuous `25 MPa` pressing within `1,500 hours`—costing `3×` more in unplanned downtime than a genuine `Voith / Bucher / Eckerle` internal gear pump.
   * Skipping the **`10 µm` offline transfer filter cart** during commissioning introduces `ISO 4406 20/18/15` drum particulate straight into proportional valves, causing sticky spools and `±0.015 mm` accuracy failures in the first `30 days`.
3. **Buffer Critical Forgings Against Mill Bottlenecks:** For multi-unit orders (`≥ 3` presses per quarter), pre-book blank `45#` forged cylinder shells (`Ø320 / Ø440` and `Ø160 / Ø210`) and `Ø95 mm` raw chrome bar stock under blanket agreements to cut Wave 1 lead time from `6 weeks` down to `2.5 weeks`.
4. **Lock Export Voltage Early:** Confirm the exact buyer plant grid voltage (`220V`, `380V`, `415V`, `440V`, or `480V` and `50/60 Hz`) **before** releasing Wave 2 electrical POs—last-minute voltage changes force a `4-week` inverter/transformer replacement delay.
