# XTM Industrial Machinery — Product Publishing & Development Documentation

Central engineering, SEO, and CMS release repository for **XTM** (`xtmservopress.com`). Every published product SKU is tracked 1:1 in this repository to enforce physical manufacturability, lock a `≥ 96 / 100` CMS quality score, and prevent duplicate titles, overlapping keywords, redundant SKUs, or terminology drift across releases.

---

## Domain & SEO Baseline (Locked at Initialization)

| Metric | Baseline Value | Target / Governance Rule |
| :--- | :--- | :--- |
| **Target Domain** | `xtmservopress.com` | Zero external links; zero homepage links inside product copy |
| **First-Page Keywords** | `272` | Expand via unique, non-colliding 3-keyword sets per SKU |
| **Indexed Pages** | `3,230` | Populate empty secondary categories (`≥ 5` SKUs per L2 category) |
| **Monthly Organic Visitors** | `1,616` | Grow via high-intent industrial search queries |
| **Content Similarity Ceiling** | `< 60%` | Hard cross-page duplication ceiling across all product articles |
| **Cross-Asset Alignment** | `≥ 80%` | Title, keywords, images, video, and spec tables must match |
| **CMS Release Gate** | `≥ 96 / 100` | Mandatory pass threshold on the 100-point Dashboard Gauge |

---

## Canonical Taxonomy Snapshot (Active Branch)

The master site taxonomy contains **3 Primary Categories** and **14 Secondary Categories**. Current active rollout branch:

| Primary Category (L1) | Secondary Category (L2) | Initial Count | Logged SKUs | Target Min |
| :--- | :--- | :---: | :---: | :---: |
| `Powder Forming Machine` | `Servo Hydraulic Powder Forming Machine` | `0` | `1` (`XTM-01(G)`) | `≥ 5` |
| `Powder Forming Machine` | `Oil Electric Powder Forming Machine` | — | `0` | `≥ 5` |
| `Powder Forming Machine` | `Servo Electric Powder Forming Machine` | — | `0` | `≥ 5` |

---

## Master Product Registry (Anti-Duplication Index)

> **Mandatory Pre-Draft Check:** Before naming Product #N, verify that the proposed **Model ID**, **Product Name**, **3 Keywords**, and **Hero Image Asset** do not collide with any row below.

| # | Release Date | Model ID | Type | L2 Category | Product Name (Locked Title) | FOB (USD) | Gauge Score | Status | Spec Link |
| :-: | :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| `01` | `2026-12-23` | `XTM-01(G)` | General `(G)` | `Servo Hydraulic Powder Forming Machine` | `200T General Purpose Servo Hydraulic Powder Forming Machine` | `4000 – 5000` | `100 / 100`* | Ready for Dashboard Sign-Off | [View Spec](docs/products/xtm-01-g-200t-servo-hydraulic-powder-forming-machine/submission-spec.md) |

*\*Projected score pending final confirmation of 4–7 uploaded gallery photos and live CMS dashboard verification.*

---

## Reserved Keyword & Media Asset Ledger

No future product may reuse these exact strings or primary hero visuals:

| Model ID | Reserved Keywords (×3) | Reserved Hero / Media Assets |
| :--- | :--- | :--- |
| `XTM-01(G)` | 1. `200T Servo Powder Press for Metal Compaction`<br>2. `Four Column Hydraulic Powder Press for Ceramics`<br>3. `Servo Hydraulic Powder Press for Carbide Parts` | Hero Image: `34` (Page 4, R1C4)<br>Export Packing: `26` (Page 2, R1C4)<br>Video: `powder compc...` (Page 1, R2C7) |

---

## Repository Navigation

* **Technical Operating Manual (CMS SOP & Ironclad Rules):** [`docs/OPERATING_MANUAL.md`](docs/OPERATING_MANUAL.md)
* **Documentation Language, Tone & Style Standards:** [`docs/STYLE_GUIDE.md`](docs/STYLE_GUIDE.md)
* **Per-Product Release Records:** `docs/products/<sku-slug>/`
  * `submission-spec.md` — Locked CMS fields (Sections 1–5), physics calculations, 7-term link matrix, media manifest.
  * `quality-audit.md` — 100-point Dashboard Gauge breakdown, compliance verification, pre-publish checklist.
  * `dev-log.md` — Chronological build history, pivots, resolved blockers, and SOP updates.
