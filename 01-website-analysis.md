# Srikem Laboratories: Website Analysis

**Site reviewed:** https://srikem.com (all public pages, captured 12 Dec 2026)
**Screenshots of the current site:** `previews/current-site/`

---

## 1. Who Srikem is

| | |
|---|---|
| **Company** | Srikem Laboratories Pvt. Ltd., Mumbai, India |
| **Business** | Manufacturer and supplier of **Active Pharmaceutical Ingredients (APIs)** and excipients (B2B) |
| **Founded** | 1994, by Mr. Srinivasan (42+ years in the industry) |
| **Plant** | Multi-purpose organic-synthesis unit at **MIDC Taloja, Navi Mumbai** (Plots 17/13, 17/22, 17/23, 17/24) |
| **Offices** | Head office in Chembur (Signature Business Park); registered office in Chunabhatti (Jogani Indl. Estate) |
| **Quality** | cGMP aligned with **ICH Q7**. Plant meets FDA, Pollution Control Board and Health & Safety standards. Upgrades are under way for approval by international regulators. **Permethrin EP: CEP under submission.** |
| **R&D** | In-house R&D facility, **DSIR approved** |
| **Market** | Approved vendor to **India's top 10 pharma companies**; present in **40+ countries** |
| **Services** | Catalogue APIs, **new molecules on request (custom synthesis)**, **custom / toll manufacturing**, expanded capacity |
| **Portfolio** | **23 unique products** to BP, EP, USP, JP, IP and in-house (INH) specifications. 7 are flagged "NEW". |

### Product portfolio by therapeutic class (as labelled on the site)

| Class | Products | Count |
|---|---|---|
| Antihistamines | Hydroxyzine HCl, Hydroxyzine Pamoate, Thonzylamine HCl, Chlorcyclizine HCl, Cyclizine HCl, Cyclizine Base, Meclizine HCl, Meclizine Base, Meclozine, Buclizine HCl, Clocinizine HCl, Chlophedianol HCl, Flunarizine HCl | 13 |
| Anti-fungals | Bifonazole, Clotrimazole | 2 |
| Dermatology | Tretinoin (retinoid), Monobenzone (depigmenting agent) | 2 |
| Anti-bacterial | Silver Sulphadiazine | 1 |
| Anti-scabies & veterinary | Permethrin | 1 |
| NSAID | Diclofenac Diethylamine | 1 |
| Haematinic | Iron Poly Sucrose | 1 |
| Excipient | Sodium Stearyl Fumarate (lubricant) | 1 |
| Not stated | Buzepide | 1 |

> The site lists Chlophedianol and Flunarizine as antihistamines, and Buzepide has no class. The client's QA/RA team should confirm the classes before launch.

---

## 2. Why this website matters

API buying is a long, high-trust B2B process. People rarely buy an API from a website, but they often **shortlist suppliers from one**. A typical buyer journey looks like this:

1. A sourcing manager in Germany, Brazil or Vietnam searches *"Meclizine HCl USP manufacturer India"*.
2. They land on a product page and check, in under a minute, that Srikem **makes that molecule, to the grade they need, under cGMP**.
3. They check credibility: years in business, plant location, audits, regulatory documents, who else buys from Srikem.
4. They send an **RFQ** (quantity, grade, destination country, documents needed: CoA, SDS, DMF/CEP status).
5. QA/Regulatory then runs a supplier qualification. The website is often the first document they read.

**The website is Srikem's 24×7 export sales office and its first quality dossier.** Today it undersells a 30-year-old manufacturer with a DSIR-approved R&D lab, a top-10 Indian pharma client base and a 40-country footprint. To a first-time visitor it looks like a small trader.

### Primary audiences

| Persona | What they need from the site | Today |
|---|---|---|
| **Procurement / sourcing manager** (India and export) | Find the molecule fast, check grade, send an RFQ for several products | Single-product enquiry form; no search; 25 identical cards |
| **QA / Regulatory affairs** | Compliance proof: cGMP, ICH Q7, audits, CEP/DMF status, documents available | One paragraph of text; no badges, certificates or document list |
| **Formulation / R&D scientist** | Custom synthesis capability, new molecules, technical data (CAS, specs) | Hidden on "Future Plans" page; no specs on product pages |
| **Distributors and agents abroad** | Product range, export experience, contact person | No export or region information |
| **Job seekers** | Openings, culture, location | One line: "Send your resume" |

---

## 3. Audit of the current website

### 3.1 Visual design and brand

- **Dated, generic WordPress theme** (circa 2019 template with stock "rt-icons"). Nothing in it says *pharma* or *chemistry*.
- **Brand colours are right, the use of them is not.** The logo blue `#045EA4` and amber `#F4AC24` are strong, but amber is used for the whole top bar and every button, which reads as "construction" rather than "laboratory".
- **No photography** of the plant, lab, QC equipment or team, the strongest proof a manufacturer has. The hero is a faded, blurry stock image.
- **The logo is low-resolution** (`Final-Low-Res-Logo.png`, 600×197) and there is no reversed (white) version. The footer places the colour logo on a dark teal background.
- **Weak hierarchy:** the homepage is mostly a 25-card grid where every card has the same arrow icon, so nothing stands out.

### 3.2 Information architecture

- The menu has 7 items, and 2 are the same intent ("Contact Us" and "Product Enquiry").
- **"Future Plans"** is an unusual top-level page. Its content (R&D, custom synthesis, toll manufacturing, capacity expansion) is really Srikem's **capabilities** pitch and deserves a better name and place.
- **There is no Quality / Compliance page**, which is the most important page for an API supplier.
- The homepage and products page show the same grid, and the about text appears 3 times per page (body, footer, product pages).

### 3.3 Product catalogue (the core of the business)

- **No search, filter or grouping** for 23 molecules. Buyers have to scan the whole grid.
- **Product pages are thin:** one descriptive paragraph, no CAS number, molecular formula, specification, pack sizes or documents.
- **Duplicate and inconsistent data:**
  - Chlorcyclizine HCl appears **twice** on the homepage grid.
  - **Buclizine HCl → "Know More" opens the Monobenzone page** (broken link; Buclizine has no page).
  - Spelling: *Cyclzine* (should be Cyclizine), *Flunarazine* (should be Flunarizine), *HCL* (should be HCl).
  - **Meclizine HCl (USP) and Meclozine (EP) are the same molecule** under USP/INN names, so they belong on one product page with two grades.
  - Grades differ between the homepage and the enquiry form (for example Cyclizine HCl "BP/USP" vs "BP/EP" vs "BP/USP/EP"; Tretinoin "USP" vs "BP/USP"; Hydroxyzine HCl listed twice).
- "Enquire Now" appears 25 times but opens a generic form, and **a buyer can enquire about only one product at a time**.

### 3.4 Conversion and contact

- **Placeholder theme email is still live:** every page has a `mailto:pharmacom@example.com` link (a leftover from the theme demo), so those enquiries are lost.
- The header email icon points to an individual employee's mailbox instead of a role address (sales@ / info@).
- The contact form has no product, quantity or company fields, so sales has to email back before it can quote.
- The Google Map shows the **factory only**, with no context; the three addresses are not explained (which one should a visitor go to?).
- No WhatsApp or click-to-call on mobile, although WhatsApp is the norm for Indian B2B and many export markets.

### 3.5 Mobile (see `previews/current-site/current-home-mobile.png`)

- **Horizontal overflow:** the hero heading and the card text are cut off at the right edge of a 390 px screen.
- The amber top bar and logo take about 300 px of a 844 px screen before any content appears.
- The GTranslate widget floats over content.

### 3.6 SEO and technical

| Issue | Evidence |
|---|---|
| Homepage has **no meta description** | `<title>Home \| Srikem Laboratories</title>` only |
| Broken meta descriptions | Contact: `"Contact Form * * * * * Recaptcha"`; Hydroxyzine: `"(Antihistamine)"` |
| Weak titles | "Home \| Srikem…" misses the key phrase "API manufacturer India" |
| URL slugs contain typos and noise | `/cyclzine-base-bp-ep/`, `/buzepidenew-inh/`, `/sodium-stearyl-fumaratelubricant-bp-usp/` |
| Images have no `alt` text | Logo and hero images |
| No structured data | No `Organization` / `Product` schema, which helps for "[molecule] manufacturer" searches |
| Copyright stuck at **2023** | Footer |
| Stack | WordPress 7.2 + LiteSpeed cache + GTranslate + reCAPTCHA + Google Site Kit: fine to keep, but the theme needs replacing |

### 3.7 What is worth keeping

- The **brand colours and logo mark** (atom + flask), which are recognisable. We keep them and modernise how they are used.
- The **straightforward, factual tone**, which suits regulated buyers.
- **Product URLs** (keep them working with 301 redirects to the corrected slugs).
- The **facts**: 1994, 42+ years, top-10 Indian pharma vendor, 40+ countries, ICH Q7, DSIR. They are excellent proof points and currently buried in paragraphs.

---

## 4. Goals for the redesign

| # | Goal | How the design delivers it | KPI to track |
|---|---|---|---|
| 1 | **Look like the serious manufacturer Srikem is** | Lab-grade visual system, real plant photography, proof numbers above the fold | Bounce rate, time on site |
| 2 | **Let buyers find a molecule in 10 seconds** | Hero search, filterable catalogue (class, pharmacopoeia, new), data-rich product pages | Search usage, product-page views |
| 3 | **Turn visits into qualified RFQs** | Multi-product "Enquiry list", structured RFQ (grade, quantity, country, documents), WhatsApp/call on mobile | RFQs per month, % with full details |
| 4 | **Pass the QA reviewer's first check** | Dedicated Quality & Compliance page; certificates; document list | Document-request submissions |
| 5 | **Sell capabilities, not only catalogue** | Custom synthesis, toll manufacturing and R&D presented as services | Custom-synthesis enquiries |
| 6 | **Rank for "[molecule] manufacturer India"** | One clean page per molecule, proper titles/meta, schema, fixed slugs | Organic impressions per product |
| 7 | **Work on any phone** | Mobile-first layouts, no overflow, sticky enquiry action | Mobile conversion rate |

---

## 5. Content the client needs to supply (blockers for build)

These are shown as clearly marked placeholders in the mockups. No facts have been invented.

1. **Photography:** plant exterior, reactors/production floor, QC lab (HPLC/GC), R&D lab, warehouse/packing, founder portrait, team.
2. **High-resolution / vector logo** (SVG or AI) plus a white version.
3. **Certificates:** GMP certificate, WHO-GMP (if any), ISO, DSIR recognition letter, Drug Manufacturing Licence, and **CEP / DMF status per product**.
4. **Per-product technical data:** CAS no., molecular formula and weight, available grades, pack sizes, documents available (CoA, SDS, MoA, TSE/BSE, etc.).
5. **Export details:** regions or countries served (for the "40+ countries" section), and any approvals.
6. **Client logos:** only with written permission. Otherwise keep the claim as text ("approved vendor to India's top 10").
7. **Founder message** (2–3 sentences) and a short company timeline with years.
8. **Careers:** current openings, or keep a general application form.
9. **Role-based emails:** sales@, qa@ (document requests), careers@, plus a WhatsApp business number.
