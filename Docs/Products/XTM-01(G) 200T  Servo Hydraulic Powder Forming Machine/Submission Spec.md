# Submission Specification — Product #1 (`XTM-01(G)`)

* **SKU Sequence:** Product #1
* **Model ID:** `XTM-01(G)` *(General-Purpose `(G)` platform)*
* **Draft & Lock Date:** `2026-12-23`
* **Target Domain:** `xtmservopress.com`
* **Article Freeze Status:** **FROZEN AS-IS** *(do not re-edit; future char/word caps apply starting Product #2)*

---

## Section 1 — Basic Information (Locked)

| CMS Field | Locked Value | Validation Metrics |
| :--- | :--- | :--- |
| **Primary Category (L1)** | `Powder Forming Machine` | Canonical taxonomy match |
| **Secondary Category (L2)** | `Servo Hydraulic Powder Forming Machine` | Resolves `0`-SKU empty category |
| **Product Name (Title)** | `200T General Purpose Servo Hydraulic Powder Forming Machine` | `8` words (`4–8`) \| `59` chars (`23–59`) |
| **Keyword 1** | `200T Servo Powder Press for Metal Compaction` | `7` words (`3–7`) \| `44` chars (`20–50`) |
| **Keyword 2** | `Four Column Hydraulic Powder Press for Ceramics` | `7` words (`3–7`) \| `47` chars (`20–50`) |
| **Keyword 3** | `Servo Hydraulic Powder Press for Carbide Parts` | `7` words (`3–7`) \| `46` chars (`20–50`) |
| **Product Model** | `XTM-01(G)` | `XTM-XX` + `(G)` general-purpose suffix |
| **Industry Category** | Auto-matched *(fallback: Industrial Hydraulic / Powder Compaction Machinery)* | Aligned with L1/L2 |

---

## Section 2 — Media Manifest & 7-Term Internal Link Matrix

### 2.1 Media Asset Binding

| Asset Role | Source Library Reference | SEO Upload Filename | Alt Text / Metadata |
| :--- | :--- | :--- | :--- |
| **Hero / Figure 1** | Image Library Page 4, Row 1, Col 4 — Asset **`34`** | `200t-general-purpose-servo-hydraulic-powder-forming-machine-xtm-01g-01.jpg` | `200T General Purpose Servo Hydraulic Powder Forming Machine XTM-01(G) Front 3/4 View` |
| **Figure 2 (Packing)** | Image Library Page 2, Row 1, Col 4 — Asset **`26`** | `200t-general-purpose-servo-hydraulic-powder-forming-machine-xtm-01g-export-packing.jpg` | `200T General Purpose Servo Hydraulic Powder Forming Machine XTM-01(G) Export Crating` |
| **Gallery Slots 3–7** | Upload `2–5` additional real detail photos of the same press model (die bay, HMI panel, rear servo/hydraulic unit) | `200t-general-purpose-servo-hydraulic-powder-forming-machine-xtm-01g-02.jpg` … `-05.jpg` | Descriptive feature `alt` aligned with `XTM-01(G)` |
| **Product Video** | Video Library Page 1, Row 2, Col 7 — Asset **`powder compc...`** (H.264) | CMS video upload | **Title (`58` chars):** `200T Servo Hydraulic Powder Forming Machine XTM-01(G) Demo`<br>**Tags (×3):** Exact 3 Section 1 Keywords |

*Visual Reconciliation Note:* Hero image `34` shows the standard XTM cream-white/blue finish; video `powder compc...` shows an industrial charcoal-gray enclosure. Section 2 explicitly documents both finishes as standard vs. optional OEM paint so visual alignment remains seamless.

### 2.2 Locked 7-Term Internal Linking Matrix

| # | Term Role | Exact Verbatim Anchor Text | Internal Target Path | Body Count |
| :-: | :--- | :--- | :--- | :-: |
| 1 | Keyword 1 | `200T Servo Powder Press for Metal Compaction` | `/products/200t-general-purpose-servo-hydraulic-powder-forming-machine` | `×2` |
| 2 | Keyword 2 | `Four Column Hydraulic Powder Press for Ceramics` | `/products/200t-general-purpose-servo-hydraulic-powder-forming-machine` | `×1` |
| 3 | Keyword 3 | `Servo Hydraulic Powder Press for Carbide Parts` | `/products/200t-general-purpose-servo-hydraulic-powder-forming-machine` | `×1` |
| 4 | Product Title | `200T General Purpose Servo Hydraulic Powder Forming Machine` | `/products/200t-general-purpose-servo-hydraulic-powder-forming-machine` | `×2` (+ H1) |
| 5 | L2 Category 1 | `Servo Hydraulic Powder Forming Machine` | `/category/servo-hydraulic-powder-forming-machine` | `×2` |
| 6 | L2 Category 2 | `Oil Electric Powder Forming Machine` | `/category/oil-electric-powder-forming-machine` | `×1` |
| 7 | L2 Category 3 | `Servo Electric Powder Forming Machine` | `/category/servo-electric-powder-forming-machine` | `×1` |

### 2.3 Article Metrics (Frozen Draft)
* **Markdown Length:** `12,576` characters
* **Plain Visible Text Length:** `11,113` characters (`1,546` words)
* **Embedded In-Body Images:** `2`
* **External / Homepage Links:** `0` / `0`
* **Prohibited Terms Count:** `0`

---

## Verified Engineering Baseline (Rule #0 Compliance)

| Parameter | Locked Value | Engineering Verification |
| :--- | :--- | :--- |
| **Nominal Pressing Force** | `2,000 kN` (`200T`), adjustable `200–2,000 kN` | Standard mid-to-heavy dry-powder compaction class |
| **Main Cylinder & Pressure** | `Ø320 mm` bore @ `24.87 MPa` (`25 MPa` rated) | $F = 24.87\text{ MPa} \times \pi(160\text{ mm})^2 = 2,000\text{ kN}$ |
| **Bottom Ejection / Floating Die** | `500 kN` (`50T`), `Ø160 mm` bore, `160 mm` stroke | $F = 24.87\text{ MPa} \times \pi(80\text{ mm})^2 = 500\text{ kN}$ |
| **Four-Column Structure** | `4 × Ø95 mm` hardened 45# steel (HRC 55–58) in Q345B frame | Tensile stress `70.54 MPa` (`5.03×` static SF vs `355 MPa` yield) |
| **Work Envelope** | `300 mm` ram stroke \| `150 mm` max fill \| `650 mm` daylight \| `650 × 650 mm` table | Standard multi-platen PM die-adapter clearance |
| **Servo Drive & Speed** | `22 kW` PMSM servo \| `120–150 mm/s` approach \| `4–9 mm/s` pressing \| `4–8 strokes/min` | At 85% eff (`18.7 kW` hyd), max full-load speed = `9.35 mm/s` |
| **Closed-Loop Accuracy** | `±0.015 mm` position \| `±0.5% FS` (`±10 kN`) pressure | Linear encoder + hydraulic transducer feedback |
| **Utilities & Dimensions** | `380V / 3P / 50Hz` (export custom) \| `350 L` 46# oil \| `≤72 dB(A)` \| `1,850 × 1,550 × 3,450 mm` \| `~7,800 kg` | Standard floor-mounted heavy industrial footprint |

---

## Sections 3–5 — Commercial, Logistics & Additional Info (Locked)

| CMS Section | Field | Locked Value | Notes |
| :--- | :--- | :--- | :--- |
| **Section 3: Transaction** | Pricing Mode | Single FOB Price Range | Left-hand input box only |
| **Section 3: Transaction** | FOB Price (USD) | **`4000 – 5000`** | Locked per Rule #2 (`3,000–5,000` portal band) |
| **Section 4: Logistics** | All fields | *(Skipped — blank)* | Bypassed per SOP |
| **Section 5: Additional** | `Country of Origin` | **`China`** | Required field |
| **Section 5: Additional** | `Brand` | **`XTM`** | Locks `+5 / 5` scorecard gate |
| **Section 5: Additional** | Remaining 4 fields | *(Skipped — blank)* | 3D link, capacity, certifications, HS code omitted |
