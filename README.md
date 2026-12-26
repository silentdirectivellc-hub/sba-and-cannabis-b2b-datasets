# SBA 504/7(a) & NY Cannabis OCM Zero-PII Commercial B2B Datasets

Verified, strictly **Zero-PII** commercial entity datasets compiled from official federal and New York State public registries by **Silent Directive LLC** (`BM9 LedgerKit`).

- **Storefront & Full Commercial Packs:** [https://bm9-ledgerkit.pages.dev/](https://bm9-ledgerkit.pages.dev/)
- **Free 500-Row Samples (in this repository):**
  - [`samples/sba_504_7a_borrowers_sample_500.csv`](samples/sba_504_7a_borrowers_sample_500.csv) — **500** corporate SBA 504 & 7(a) borrower rows
  - [`samples/ny_ocm_cannabis_licensees_sample_500.csv`](samples/ny_ocm_cannabis_licensees_sample_500.csv) — **500** official NY OCM commercial cannabis licensee rows
- **Snapshot Verified:** `2026-12-26` (Zero personal emails, zero phone numbers, zero SSNs, zero residential street addresses, zero personal contact names)

---

## Year-End Close Window (Dec 26 – Dec 31 · IRC §162 Commercial Data Expense)

Teams deploying remaining Q4 research, lending, compliance, or commercial prospecting budgets before **December 31** can acquire either full dataset as a **one-time flat-fee purchase** with an itemized commercial invoice receipt (Square Invoice / Merchant-of-Record, zero recurring subscriptions). Under IRC §162, commercial market research and B2B data compilations are ordinarily expensed as business operating costs *(consult your CPA regarding tax treatment for your entity)*.

| Pack Code | Full Commercial Pack | Measured Clean Zero-PII Rows | Official Source | Flat Fee (One-Time) | Free 500-Row Sample |
| :--- | :--- | ---: | :--- | ---: | :--- |
| `qc_11` | **SBA 504 & 7(a) Commercial Borrowers** | **373,323** (62,077 504 + 311,246 7(a) across 39 states) | [data.sba.gov](https://data.sba.gov/) · [SBA FOIA](https://www.sba.gov/about-sba/open-government/foia) | **$199** | [`sba_504_7a_borrowers_sample_500.csv`](samples/sba_504_7a_borrowers_sample_500.csv) |
| `qc_12` | **NY Cannabis OCM Licensees Registry** | **2,703** (2,386 Active · 1,894 Operational · 765 Websites) | [NY Open Data OCM (`jskf-tt3q`)](https://data.ny.gov/Economic-Development/Current-OCM-Licenses/jskf-tt3q) | **$149** | [`ny_ocm_cannabis_licensees_sample_500.csv`](samples/ny_ocm_cannabis_licensees_sample_500.csv) |
| `qc_13` | **1099 Freelancer & Creator Tax-Prep 5-Workbook Kit** | **5 `.xlsx` workbooks** · **33 tabs** · **2,755 live formulas** · **0 errors** | Audited Excel & Google Sheets `.xlsx` | **$29** | [Full details on LedgerKit](https://bm9-ledgerkit.pages.dev/) |

Order full packs or request a Dec 31 itemized invoice: **[https://bm9-ledgerkit.pages.dev/](https://bm9-ledgerkit.pages.dev/)** or email `silentdirectivellc@gmail.com`.

---

## Dataset 1 — SBA 504 & 7(a) Commercial Borrowers (`qc_11`)

- **Measured Full Pack Coverage:** `373,323` verified zero-PII commercial entities across `39` U.S. states (`1` upstream record containing an email string in the borrower name field was automatically stripped).
- **Cohort Breakdown:**
  - `SBA 504 (2010-Present)`: `62,077` rows
  - `SBA 7(a) (2020-Present)`: `40,806` rows
  - `SBA 7(a) (2010-2019)`: `101,359` rows
  - `SBA 7(a) (2000-2009)`: `169,081` rows
- **Ideal Buyers:** Commercial lenders, CRE brokers, equipment finance desks, B2B insurance agencies, M&A search funds, and commercial SaaS analytics teams.

### Schema (`samples/sba_504_7a_borrowers_sample_500.csv`)

| Column | Type | Description |
| :--- | :--- | :--- |
| `record_uid` | string | Deterministic 20-char entity identifier |
| `business_name` | string | Commercial borrower legal or operating name |
| `sba_program` | string | `SBA 504` or `SBA 7(a)` |
| `approval_cohort` | string | Public FOIA filing cohort (`2010-Present`, `2020-Present`, `2010-2019`, `2000-2009`) |
| `city` | string | Commercial municipality |
| `state` | string | 2-letter U.S. state code |
| `zip` | string | 5-digit ZIP code |
| `entity_status` | string | Public record status |
| `entity_category` | string | Standardized commercial entity classification |
| `official_source_url` | url | Official `.gov` SBA portal (`https://data.sba.gov/`) |
| `verified_snapshot_utc` | iso8601 | UTC verification timestamp |

### 3-Row Live Preview (`sba_504_7a_borrowers_sample_500.csv`)

| `record_uid` | `business_name` | `sba_program` | `approval_cohort` | Location |
| :--- | :--- | :--- | :--- | :--- |
| `700e90e485b1db21ac59` | 3 Stones Properties, LLC | SBA 504 | 2010-Present | Anchorage, AK 99501 |
| `48153afd1522ec35698c` | Money Ford, Inc. | SBA 504 | 2010-Present | Abbeville, AL 36310 |
| `fc612c9a2ac73a00a3a5` | 49th State Florists LLC | SBA 7(a) | 2020-Present | Anchorage, AK 99518 |

---

## Dataset 2 — NY Cannabis OCM Licensees Registry (`qc_12`)

- **Measured Full Pack Coverage:** `2,703` official issued New York State Office of Cannabis Management licensed entities pulled directly from NY Open Data (`jskf-tt3q`, portal updated `2026-12-22`; `378` pending un-issued applications without a license number excluded from `3,081` total filings).
- **Strict Zero-PII Policy:** `primary_contact_name`, `address_line_1`, and `address_line_2` are permanently excluded prior to export. Every field is scanned for emails, phones, and SSNs (`0` violations).
- **Verified Counts:**
  - License Status: `2,386` Active · `227` Inactive · `89` Amendment Under Review · `1` PCA Under Review
  - Operational Status: `1,894` Operationally Active
  - Commercial Websites: `765` licensees with published websites · `741` with DBA names
  - Top License Classes: Retail Dispensary (`589`), Microbusiness (`469`), Processor (`426`), Conditional Retail / CAURD (`379`), Cultivator (`344`), Distributor (`278`)
- **Ideal Buyers:** Cannabis packaging & POS vendors, compliance auditors, security/armored logistics firms, commercial insurers, HVAC/lighting suppliers, and wholesale distributors.

### Schema (`samples/ny_ocm_cannabis_licensees_sample_500.csv`)

| Column | Type | Description |
| :--- | :--- | :--- |
| `license_number` | string | Official NY OCM license ID (e.g., `OCM-RETL-25-000306`) |
| `entity_name` | string | Registered commercial entity name |
| `dba` | string | Public "Doing Business As" storefront or brand name |
| `license_type` | string | Official OCM license category |
| `license_type_code` | string | OCM short class code (`OCMRETL`, `OCMMICR`, `OCMPROC`, etc.) |
| `license_status` | string | Official regulatory status (`Active`, `In-Process`, etc.) |
| `operational_status` | string | Operational state (`Active`, `Non-Operational`) |
| `city`, `county`, `region`, `state`, `zip_code` | string | Commercial geographic taxonomy (no residential street lines) |
| `issued_date`, `effective_date`, `expiration_date` | date | ISO `YYYY-MM-DD` regulatory milestone dates |
| `see_category` | string | Social & Economic Equity designation when published |
| `business_website` | string | Public commercial website URL when published |
| `tier_or_processor_type` | string | Cultivation canopy tier or processor classification |
| `retail_opened_date` | date | Retail public opening date when published |
| `official_source_url` | url | Official `.gov` NY Open Data portal (`data.ny.gov`) |
| `verified_snapshot_utc` | iso8601 | UTC source refresh timestamp |

### 3-Row Live Preview (`ny_ocm_cannabis_licensees_sample_500.csv`)

| `license_number` | `entity_name` | `dba` | `license_type` | Status / Operational | City, County |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `OCM-RETL-24-000012` | RawLeaf Enterprises LLC | THE HAZE | Adult-Use Retail Dispensary License | Active / Active | Newburgh, Orange |
| `OCM-MICR-24-000030` | Gaea Design and Management LLC | Gaea's Garden | Adult-Use Microbusiness License | Active / Active | Flushing, Queens |
| `OCM-PROC-24-000002` | Nanticoke Hemp Inc | Nanticoke Gardens | Adult-Use Processor License | Active / Active | NY, Broome |

---

## Official `.gov` Primary Sources & Related Tools

- **U.S. Small Business Administration Open Data:** [https://data.sba.gov/](https://data.sba.gov/) · [https://www.sba.gov/about-sba/open-government/foia](https://www.sba.gov/about-sba/open-government/foia)
- **New York State Office of Cannabis Management (NY Open Data):** [https://data.ny.gov/Economic-Development/Current-OCM-Licenses/jskf-tt3q](https://data.ny.gov/Economic-Development/Current-OCM-Licenses/jskf-tt3q)
- **VerifyGov Public License Lookup:** [https://verify.deltaopsgroup.com/](https://verify.deltaopsgroup.com/)
- **Free DMARC / SPF / DKIM Domain Checker:** [https://sites.silentdirectivellc.com/dmarc/](https://sites.silentdirectivellc.com/dmarc/)

---

## Non-Government Disclosure (`16 CFR § 461.2`)

> Independent private data compilation published by Silent Directive LLC. Not affiliated with, endorsed by, or connected to the U.S. Small Business Administration (SBA), the New York State Office of Cannabis Management (OCM), or any government agency (16 CFR 461.2). Underlying public records are freely available from official .gov portals.
