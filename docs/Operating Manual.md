# XTM CMS Product Publishing — Technical Operating Manual                    
(SOP v1.1)

This manual defines the end-to-end engineering, content, and CMS publishing workflow for `xtmservopress.com`. Every product submission must pass all **Ironclad Rules** and score **`≥ 96 / 100`** on the CMS Dashboard Gauge prior to publication.

---

## 1. Ironclad Rules (Non-Negotiable Across All Releases)

| Rule ID | Rule Name | Mandatory Requirement | Scope |
| :---: | :--- | :--- | :--- |
| **Rule #0** | **Manufacturability & Physical Feasibility** | Zero fictional or impossible specifications. Every tonnage, bore/pressure ($F = P \times A$), column safety factor, servo motor power ($P_{\text{elec}} = F \cdot v / \eta$), stroke, tolerance, and hydraulic cycle rate must be physically verifiable and buildable with real industrial hardware. | All SKUs |
| **Rule #1** | **Prohibited Spam Terms** | Zero use of `China`, `Manufacturer`, `Manufacturers`, `Supplier`, `Suppliers`, or `Factory` in Product Name, Keywords, or Article Body. *(Exception: `China` is strictly required in Section 5 `Country of Origin`.)* | All SKUs |
| **Rule #2** | **FOB Price Band Ceiling** | Section 3 FOB price must fall strictly within **`3,000 – 5,000` USD** (entered in the left-hand input box only). Never enter `30,000 – 50,000` USD in the CMS field. | All SKUs |
| **Rule #3** | **Source-Code Character & Word Ceilings** | Maximum **`15,000` characters including HTML/CMS source code and font symbols** to protect multi-language translation, plus a strict maximum word-count ceiling per article. Safe authoring target: **`≤ 1,100–1,200` words** (`~7,500–10,000` raw Markdown characters so compiled CMS HTML remains `< 14,000` chars). | **Product #2 Onward** *(Product #1 frozen as-is)* |
| **Rule #4** | **General-Purpose `(G)` Sync Rule** | Model prefix follows sequential `XTM-XX` format. Append `(G)` if general-purpose (`XTM-01(G)`) **and** reflect general-purpose scope in the Product Name/Title. Omit `(G)` for single-application dedicated machines. | All SKUs |
| **Rule #5** | **Zero-Duplication & 1:1 GitHub Record** | Check `README.md` before drafting. Every uploaded SKU must have a matching `docs/products/<sku-slug>/` record set (`submission-spec.md`, `quality-audit.md`, `dev-log.md`) and update the master registry. | All SKUs |

---

## 2. Five-Module CMS Submission Procedure

### Section 1 — Basic Information
1. **Product Category:** Select 1 canonical Primary (L1) + Secondary (L2) category verbatim from the master taxonomy. Prioritize L2 categories with `< 5` products.
2. **Product Name (Article Title & Internal Link #4):**
   * Format: `Attribute Term + Core Term` (reflecting general-purpose status if `(G)` is used).
   * Length: `4–8` words; **`23–59` characters** (spaces included) to earn full `+10 / 10` score.
   * Single-spaced clean ASCII; zero prohibited terms; 100% unique against the Master Registry.
3. **Keywords (×3):**
   * Format: `Modifier + Core Product Term + Application Scenario`.
   * Length: `3–7` words; `20–50` characters each.
   * Must be mutually distinct and free of substring collisions with each other or with L2 category anchors.
4. **Product Model:** Sequential `XTM-XX` (or `XTM-XX(G)` for general-purpose platforms).
5. **Industry Category:** Use auto-matched CMS industrial press category (or manually select Industrial Hydraulic / Powder Compaction Machinery if auto-match is blank).

### Section 2 — Product Description ("Deep-Water Zone")
1. **Product Images (`4–7` photos for `+10 / 10`):**
   * Select clean, single-machine white-background cutout for Hero Image (no neon/cyberpunk backgrounds, no multi-machine collages).
   * Pair with `3–6` real detail/packing photos of the same machine class.
   * Rename every image to descriptive SEO kebab-case (e.g., `<slug>-xtm-01g-01.jpg`) with matching `alt` text before upload.
2. **Product Video (`1` H.264 file for `+30 / 30`):**
   * Must match the exact machine category and operating principle.
   * **Video Title:** `50–60` characters.
   * **Tags:** Populate with the 3 locked Section 1 keywords.
   * Reconcile any cosmetic variance (e.g., OEM paint finish) transparently in the product description.
3. **Product Details Article (`+30 / 30` text + `+6 / 6` in-body image):**
   * Minimum length: `≥ 1,000` visible characters.
   * Maximum length (Product #2+): `≤ 15,000` total CMS/HTML source characters (including font symbols) and within the active word-count cap.
   * Embed **`≥ 1` in-body image** with SEO filename and `alt` attribute.
   * **7-Term Internal Linking Matrix (Mandatory):** Link all 7 exact strings inside the article body:
     * `3` Locked Section 1 Keywords → product page / relevant section
     * `1` Locked Product Name (Title) → current product page
     * `3` Canonical Secondary Categories → corresponding L2 category URLs
   * **Link Hygiene:** Zero external links; zero homepage links.
   * **Required Technical Sections:** Overview, Engineering Advantages, Structural Architecture & Drive Comparison, Verified Technical Spec Table, Application Case Studies, Bespoke Buyer FAQs (5+ questions), Inquiry CTA.
   * **Similarity & Alignment:** `< 60%` textual overlap with any existing site page; `≥ 80%` semantic/visual alignment across text, images, and video.

### Section 3 — Transaction Information
* Select **Single FOB Price Range** *(tiered FOB optional)*.
* Enter a numerical USD range strictly within **`3000 – 5000`** in the **left-hand input box only**.

### Section 4 — General Logistics Information
* **Skip entirely.** Leave all fields blank.

### Section 5 — Additional Information
* **Country of Origin:** `China`
* **Brand:** `XTM` *(mandatory `+5 / 5` scorecard lock)*
* **Leave Blank (4 fields):** 3D display link, production capacity, quality/safety certifications, HS code.

---

## 3. 100-Point Dashboard Gauge Rubric (`PASS ≥ 96`)

| Scoring Segment | Weight | Full-Score Condition | Failure Impact |
| :--- | :---: | :--- | :--- |
| **Product Video** | `30 pts` | Valid H.264 category-matched video attached | Hard fail (`max 70/100`) |
| **Details Text** | `30 pts` | `≥ 1,000` characters, structured, compliant | Hard fail (`max 70/100`) |
| **Product Name** | `10 pts` | `23–59` characters, clean format | Hard fail (`max 90/100`) |
| **Product Images** | `10 pts` | `4–7` compliant product images uploaded | Hard fail (`max 90/100`) |
| **Keywords** | `9 pts` | All `3` compliant keyword slots filled | Hard fail (`max 91/100`) |
| **Details In-Body Image** | `6 pts` | `≥ 1` image embedded inside article HTML | Hard fail (`max 94/100`) |
| **Brand Field** | `5 pts` | `Brand = XTM` entered in Section 5 | Hard fail (`max 95/100`) |
| **TOTAL** | **`100 pts`** | **Release Gate: `≥ 96 / 100`** | **No zero-tolerance segment may be skipped** |

---

## 4. Standard Release Execution Checklist

1. [ ] Audit `README.md` Master Registry & Reserved Ledger to confirm zero duplication.
2. [ ] Run physics & manufacturability checks (Rule #0) on all specs.
3. [ ] Validate Title (`23–59` chars, `4–8` words) and 3 Keywords (`20–50` chars, `3–7` words).
4. [ ] Select and SEO-rename `4–7` images + `1` H.264 video (`50–60` char title).
5. [ ] Draft Section 2 article, verify `7/7` internal links, `0` external links, `0` banned terms, and (for Product #2+) verify compiled HTML source `< 15,000` characters and within word cap.
6. [ ] Populate Sections 3 (`3000–5000` FOB), skip Section 4, populate Section 5 (`China`, `XTM`).
7. [ ] Run CMS Dashboard Gauge — verify score **`≥ 96 / 100`**.
8. [ ] Publish SKU and commit `docs/products/<sku-slug>/` + `README.md` update to GitHub.
