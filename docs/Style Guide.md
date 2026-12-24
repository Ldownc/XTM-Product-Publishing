# XTM Documentation Language, Tone & Terminology Style Guide

Consistent engineering language protects brand credibility with overseas B2B procurement engineers, simplifies multi-language CMS translation, and eliminates repetitive phrasing across consecutive product launches.

---

## 1. Documentation Language & Voice
* **Primary Language:** Technical B2B American English (`standardize`, `modeling`, `color`, `aluminum`).
* **Tone:** Authoritative, concrete, and engineering-led. Write like an application engineer addressing a plant manager or tooling buyer—never like generic promotional copy.
* **Concrete Over Adjectival:** Replace vague superlatives (`world-class`, `revolutionary`, `unmatched quality`, `cutting-edge`) with measurable engineering data (`±0.015 mm linear encoder repeatability`, `5.03× static column safety factor`, `≤72 dB(A) at 1 m`).
* **Translation-Safe Syntax (Critical for Product #2+):** Use clean declarative sentences, short bullet items, and standard ASCII punctuation where possible. Avoid dense nested HTML styling, inline CSS bloat, or redundant wrapper tags that inflate CMS source character counts toward the `15,000`-character translation cap.

---

## 2. Engineering Units & Notation Standards

| Quantity | Canonical Format | Avoid |
| :--- | :--- | :--- |
| **Force / Tonnage** | `2,000 kN (200T)` | `200 Tonnes / 2000KN` |
| **Pressure** | `25 MPa` (`24.87 MPa`) | `250 bar` (unless parenthetical) or `25mpa` |
| **Diameter** | `Ø320 mm` | `D320mm` or `320mm dia` |
| **Dimensions** | `650 × 650 mm` | `650*650mm` |
| **Tolerance** | `±0.015 mm`, `±0.5% FS` | `+/- 0.015mm` |
| **Speed / Cadence** | `4–9 mm/s`, `4–8 strokes/min` | `4-9mm/sec`, `SPM` without definition |
| **Power & Electrical** | `22 kW`, `380V / 3-Phase / 50Hz` | `22KW`, `380v 3p` |
| **Noise** | `≤72 dB(A) at 1 m` | `<72db` |
| **Hardness & Steel** | `45# steel (HRC 55–58)`, `Q345B` | Unspecified "high-grade steel" |

---

## 3. Terminology Governance & Anti-Repetition Rules

### Strictly Prohibited Terms (Title, Keywords & Body Copy)
Never use: `China`, `Chinese`, `Manufacturer`, `Manufacturers`, `Supplier`, `Suppliers`, `Factory`.  
*(Sole exception: Section 5 CMS field `Country of Origin = China`.)*

### Preferred Canonical Terms vs. Varied Phrasing Across SKUs
* **Keep Exact (Taxonomy & Brand):** `XTM`, `Powder Forming Machine`, `Servo Hydraulic Powder Forming Machine`, `Oil Electric Powder Forming Machine`, `Servo Electric Powder Forming Machine`.
* **Rotate Across Future SKUs (Anti-Duplication `< 60%` Similarity):**
  * Do not recycle identical opening sentences, FAQ wording, or case-study geometries across products.
  * Differentiate every new SKU by at least **two structural/application axes**: tonnage class (`50T`, `100T`, `200T`, `400T`), frame architecture (`Four Column`, `C-Frame`, `H-Frame`), drive type (`Servo Hydraulic`, `Oil Electric`, `Servo Electric`), or dedicated material scope (`NdFeB Magnets`, `Ferrite Cores`, `Alumina Ceramics`, `WC-Co Carbide`, `Sintered Metal PM`).

---

## 4. File Naming & Git Commit Conventions

* **Product Folder Slug:** `docs/products/<model-slug>-<tonnage>-<core-slug>/`  
  *Example:* `docs/products/xtm-01-g-200t-servo-hydraulic-powder-forming-machine/`
* **Image Filenames:** Lowercase kebab-case matching the product slug + sequential index:  
  `200t-general-purpose-servo-hydraulic-powder-forming-machine-xtm-01g-01.jpg`
* **Commit Message Format (Conventional Commits):**
  * `docs(init): initialize XTM publishing SOP, style guide, and master registry`
  * `docs(xtm-01-g): add submission spec, quality audit, and dev log for Product #1`
  * `docs(sop): lock 3000-5000 FOB band and 15000-char ceiling for Product #2+`
