# Development Journey & Decision Log — Product #1 (`XTM-01(G)`)

* **SKU:** `XTM-01(G)` — `200T General Purpose Servo Hydraulic Powder Forming Machine`
* **Session Date:** `2026-12-23`
* **Milestone:** First end-to-end standardized product build and GitHub documentation repository initialization.

---

## Chronological Build Timeline

| Phase | Action / Milestone | Key Decision & Technical Rationale |
| :--- | :--- | :--- |
| **1. SOP Lock** | Finalized Sections 3–5 workflow (`Transaction`, skipped `Logistics`, `Additional Info`) and 100-point Dashboard Gauge (`≥ 96` pass gate). | Established full 5-module publishing architecture and mandatory 1:1 GitHub documentation trigger per uploaded SKU. |
| **2. Category Selection** | Selected `Powder Forming Machine` → `Servo Hydraulic Powder Forming Machine`. | Prioritized empty secondary category (`0` products vs. `≥ 5` minimum) and enabled high-relevance 3-category internal linking across all powder-forming drive types. |
| **3. Rule #0 Lock** | Locked **Ironclad Rule #0 (Manufacturability & Physical Feasibility)** permanently across all modules. | Verified 200T press engineering mathematically: `Ø320 mm` main bore (`24.87 MPa`), `Ø160 mm` `500 kN` ejection cylinder, `4 × Ø95 mm` columns (`5.03×` SF), `22 kW` PMSM servo (`4–9 mm/s`), `4–8 strokes/min`. |
| **4. Model & Title Pivot** | Revised initial model `XTM-PF200(G)` → **`XTM-01(G)`** and initial title `200T Four Column...` → **`200T General Purpose Servo Hydraulic Powder Forming Machine`**. | Aligned sequential `XTM-XX` numbering for Product #1 and enforced Rule #4: appending `(G)` requires general-purpose scope in the product title (`59` chars, `8` words, exact L2 embedded). |
| **5. Keyword Matrix Lock** | Generated and verified 3 collision-free 7-word keywords covering Metal Compaction (`44C`), Ceramics (`47C`), and Carbide Parts (`46C`). | Verified zero banned terms, zero duplicate strings, and zero substring collisions with L2 category anchors inside the 7-term matrix. |
| **6. Image Library Audit** | Screened 4 catalog screenshot pages; rejected Page 1 (neon AI backgrounds), Page 2 (outdoor rows/collages as hero), and Page 3 (mixed light/caster machines). Selected **`34`** (Page 4, R1C4) as Hero and **`26`** (Page 2, R1C4) for in-body export crating. | Selected real XTM-branded floor-mounted hardware on pure white background without needing synthetic image generation. |
| **7. Video Library Audit** | Screened 28 videos across 2 pages; selected **`powder compc...`** (Page 1, R2C7) as the sole authentic powder-compaction video. | Reconciled cabinet paint difference (cream-white/blue hero `34` vs. charcoal-gray video unit) inside Section 2 copy as standard vs. optional OEM finish. |
| **8. Article Drafting** | Drafted full Section 2 Product Details (`12,576` Markdown chars / `11,113` plain chars / `1,546` words) with `2` embedded images, `7/7` verified internal links, spec table, 3 case studies, and 5 bespoke FAQs. | Passed automated compliance script (`0` external links, `0` homepage links, `0` prohibited terms). |
| **9. Pricing & Ceiling Governance Updates** | Initial engineering cost floor (`$35,000–$45,000`) overridden by platform SOP rule restricting CMS FOB to **`3,000 – 5,000` USD** → locked **`4000 – 5000`**. Simultaneously discovered CMS **`15,000`-character HTML source-code translation ceiling** and added a **maximum word-count rule** starting Product #2. | Product #1 draft intentionally **frozen as-is** (no rework); both constraints codified into `docs/OPERATING_MANUAL.md` for all future products. |
| **10. Repo Initialization** | Generated initial GitHub documentation baseline (`README.md`, `OPERATING_MANUAL.md`, `STYLE_GUIDE.md`, and `xtm-01-g` 3-file package). | Established Master Product Registry and Reserved Keyword/Media Ledger to prevent duplication on Product #2 onward. |

---

## Lessons Learned & Carry-Forward Rules (For Product #2 Onward)

1. **Enforce Tight HTML Source Budget Early:** Product #1 reached `12,576` Markdown characters (`1,546` words), which risks crossing `15,000` characters once CMS HTML tags (`<table>`, `<tr>`, `<td>`, `<a href="...">`, `<p>`) are added. Starting with **Product #2**, keep Markdown drafts around `7,500–9,500` characters (`≤ 1,100–1,200` words, or the exact word cap specified by operations) and verify compiled HTML character length before CMS paste.
2. **Pre-Lock Platform FOB Ceiling:** Always set Section 3 FOB directly within `3,000 – 5,000` USD (left-hand input box) without proposing commercial `30,000–50,000` bands in the CMS field.
3. **Verify Physical Asset Tonnage Before Copy Lock:** When selecting library cutouts (`34`, etc.), confirm factory tonnage up front so model number, title, and hydraulic bore math bind to the physical unit on the first pass.
4. **Prevent Asset & Keyword Reuse:** Check `README.md` Reserved Ledger before selecting Product #2's model (`XTM-02` or `XTM-02(G)`), title, 3 keywords, and hero image.
