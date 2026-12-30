# Tap AAC Open Data (CC BY 4.0)

Open, hand-checked Augmentative and Alternative Communication (AAC) datasets maintained by **LMNOP LABS LLC** ([tapaac.com](https://tapaac.com/)).

All three datasets are released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) so researchers, speech-language pathologists, school districts, journalists, parent advocates, and assistive-technology teams can analyze, reuse, and cite them freely.

---

## Included Datasets

### 1. AAC App Price Guide 2026 (`datasets/aac-app-prices-2026.csv` & `.json`)
- **Canonical guide & interactive charts:** [https://tapaac.com/aac-app-prices/](https://tapaac.com/aac-app-prices/)
- **Snapshot date:** December 15, 2026
- **Coverage:** All **43 AAC apps** with at least 50 ratings in the US App Store or US Google Play (58 store listings folded across iOS/Android and lite/trial/lifetime editions).
- **Headline findings (December 15, 2026):**
  - **16 of 43** apps are free to use in full; **25 of 43** let a person speak without paying.
  - **33 of 43** run on Android (Google Play); **10 of 43** are iPhone/iPad-only (including Proloquo2Go, TD Snap, TouchChat, LAMP Words For Life, and Speak for Yourself).
  - **12 of 43** sell full use via subscription ($24.99–$119.99/year); **7** offer subscription-only with no one-time unlock.
  - **10 of 43** sell a one-time unlock only (up to $299.99); **5** offer both one-time and annual options.
  - **7 of 43** had not been updated in more than two years as of December 15, 2026 (6 of those 7 are free apps).

### 2. US State AAC & IEP Reference Dataset 2026 (`datasets/us-aac-iep-state-reference-2026.csv` & `.json`)
- **Canonical guides & goal bank:**
  - [AAC IEP Goals Bank (50 Sample Goals)](https://tapaac.com/aac-guides/aac-iep-goals-bank.html)
  - [AAC and the IEP (US Plain-Language Guide)](https://tapaac.com/aac-guides/aac-and-the-iep.html)
- **Coverage:** All **51 US jurisdictions** (50 states + District of Columbia).
- **Fields included:** State team terminology (e.g., IEP team, ARD committee, PPT, CSE), initial special education evaluation timeline & regulatory source, K–12 ELA and alternate achievement standards, statewide Assistive Technology Act loan program, Parent Training and Information (PTI) center, Procedural Safeguards / parent rights notice URL, Grade 3 speaking & listening anchor standard, and an aligned sample AAC IEP goal.

### 3. CMS Medicare Speech-Generating Device (SGD) Supplier Costs 2023–2024 (`datasets/medicare-sgd-costs-2023-2024.csv` & `.json`)
- **Canonical guides & interactive tables:**
  - [What Is a Speech-Generating Device? (Medicare Costs Table)](https://tapaac.com/aac-guides/what-is-a-speech-generating-device.html#medicare-costs)
  - [Affordable AAC Device Alternatives (Medicare Suppliers)](https://tapaac.com/aac-apps/affordable-aac-device-alternatives.html#medicare-suppliers)
- **Coverage:** **60 rows** across **2023 and 2024** covering **19 Medicare DMEPOS suppliers** and HCPCS codes **`E2508`**, **`E2510`**, **`E2512`**, and **`E2599`**.
- **Headline findings (CMS DMEPOS public data):**
  - **2023 `E2510` purchases:** 11 suppliers, **3,006 claims**, average Medicare allowed amount **$4,989.63–$9,001.71** per device.
  - **2024 `E2510` purchases:** 11 suppliers, **3,012 claims**, average Medicare allowed amount **$4,955.48–$9,234.92** per device.
  - Includes submitted charges, Medicare allowed amounts, average Medicare payments, beneficiary counts, claim counts, and rental vs. purchase flags.

---

## Data Dictionary

### `aac-app-prices-2026.csv` / `.json`

| CSV Column | JSON Key | Type | Description |
| --- | --- | --- | --- |
| `name` | `name` | string | App name (folded across iOS/Android and companion editions) |
| `stores` | `stores` | enum | `apple`, `play`, or `both` |
| `model` | `model` | enum | Full-use payment model: `free`, `once`, `once_or_sub`, `sub`, or `unclear` |
| `once` | `once_usd` | number / null | Hand-checked one-time USD price for full use |
| `per_year` | `per_year_usd` | number / null | Hand-checked annual USD subscription price for full use |
| `free_to_talk` | `free_to_talk` | boolean | Whether a person can speak with the app without paying |
| `price_note` | `price_note` | string / null | Clarifying note from the public store listing |
| `price_apple` | `download_price_apple_usd` | number / null | Upfront US App Store download price (USD) |
| `price_play` | `download_price_play_usd` | number / null | Upfront US Google Play download price (USD) |
| `highest` | `highest_single_purchase_usd` | number / null | Highest single listed upfront or in-app purchase (USD) |
| `subscription` | `lists_subscription_iap` | enum | `yes`, `no`, or `unknown` |
| `updated` | `last_updated` | date | Most recent update date across stores (`YYYY-MM-DD`) |
| `released` | `first_released` | date | Earliest release date across stores (`YYYY-MM-DD`) |
| `ratings_apple` | `ratings_apple_us` | integer / null | US App Store rating count on collection date |
| `ratings_play` | `ratings_play` | integer / null | Google Play rating count on collection date |
| `kind` | `kind` | enum | Primary modality: `symbols`, `text`, or `both` |
| `privacy_apple` | `privacy_apple` | enum / null | Apple privacy label (`not_collected`, `not_linked`, `linked`, `tracks`, `none_given`) |
| `listings` | `listings_folded` | integer | Number of store listings folded into this app row |
| `urls` | `store_urls` | string / array | Public App Store and/or Google Play source URLs |

### `us-aac-iep-state-reference-2026.csv` / `.json`

| Column / Key | Type | Description |
| --- | --- | --- |
| `state` | string | US state or District of Columbia name |
| `abbr` | string | Two-letter USPS postal code |
| `meeting_name` | string | Local special education team term |
| `meeting_source` | URL | Official federal/state citation for the team term |
| `eval_days` | string | Initial evaluation timeline under state rule |
| `eval_source` | URL | Official state regulation or agency citation |
| `standards_name` / `standards_url` | string / URL | State K–12 English Language Arts standards |
| `alt_standards_name` / `alt_standards_url` | string / URL | State alternate achievement standards or assessment |
| `at_program_name` / `at_program_url` | string / URL | Statewide Assistive Technology Act program (device loans/demos) |
| `pti_name` / `pti_url` | string / URL | Parent Training and Information (PTI) center |
| `safeguards_name` / `safeguards_url` | string / URL | State Procedural Safeguards / Parent Rights notice |
| `sl_code` / `sl_text` / `sl_url` | string / URL | Grade 3 speaking & listening anchor standard and source |
| `sample_goal` | string | Sample measurable AAC IEP goal aligned to that standard |

### `medicare-sgd-costs-2023-2024.csv` / `.json`

| Column / Key | Type | Description |
| --- | --- | --- |
| `year` | integer | CMS DMEPOS reporting year (`2023` or `2024`) |
| `hcpcs_code` / `hcpcs_description` | string | HCPCS code (`E2508`, `E2510`, `E2512`, `E2599`) and description |
| `supplier_name` / `city` / `state` | string | Medicare DMEPOS supplier name and location |
| `rental` | enum | `Y` (rental) or `N` (purchase) |
| `beneficiaries` / `claims` / `services` | integer | Beneficiary count (blank if CMS suppressed <11), claim count, and service count |
| `avg_submitted_charge_usd` | number | Average supplier submitted charge (USD) |
| `avg_medicare_allowed_usd` | number | Average Medicare allowed amount (USD) |
| `avg_medicare_payment_usd` | number | Average Medicare payment (USD) |

---

## Methodology, Limitations & Disclosure

- **Conflict-of-interest disclosure:** These datasets are compiled and published by **LMNOP LABS LLC** (Chris Robbins), the studio that builds Tap AAC and free printable AAC resources at [tapaac.com](https://tapaac.com/). Because we make an AAC app, we stick strictly to verifiable public store listings and official government/agency sources, publish every row openly, and link every record to its primary source URL.
- **AAC App Price Guide scope:** Reflects US App Store and US Google Play listings on December 15, 2026 for apps with at least 50 ratings. It does not measure clinical fit, total active users, school volume licensing, insurance funding, dedicated speech-generating hardware, or non-US stores.
- **IEP State Reference disclaimer:** General informational reference for US jurisdictions only — **not legal advice**. State rules, timelines, and agency URLs change; always confirm current procedural safeguards with your state department of education or PTI center.

---

## Related Free Resources on tapaac.com

- [Free AAC App & Board Finder](https://tapaac.com/aac-finder/) — offline 4-question matcher for boards, guides, and SLP/IEP checklists
- [Free Printable AAC Boards](https://tapaac.com/printable-aac-boards/) — 71 US Letter & A4 PDF boards + Open Board Format (`.obz`) files
- [Free AAC Board Maker](https://tapaac.com/aac-board-maker/) & [Free Visual Schedule Maker](https://tapaac.com/visual-schedule-maker/) — offline browser tools, no sign-up
- [AAC Guides Hub](https://tapaac.com/aac-guides/) — plain-language guides for families, teachers, SLPs, and adults

---

## Citation

**APA:**
> Robbins, C., & LMNOP LABS LLC. (2026). *AAC App Price Guide 2026 and US State AAC & IEP Reference Datasets* [Data set]. Tap AAC. https://tapaac.com/aac-app-prices/

**BibTeX:**
```bibtex
@dataset{robbins_tapaac_open_data_2026,
  author       = {Robbins, Chris and {LMNOP LABS LLC}},
  title        = {AAC App Price Guide 2026 and US State AAC \& IEP Reference Datasets},
  year         = {2026},
  month        = dec,
  publisher    = {Tap AAC (LMNOP LABS LLC)},
  version      = {2026-12-15},
  url          = {https://tapaac.com/aac-app-prices/},
  note         = {Licensed under CC BY 4.0. IEP reference canonical guide: https://tapaac.com/aac-guides/aac-iep-goals-bank.html}
}
```

## Corrections & Contact

Spotted a changed price, broken state agency link, or missing app with 50+ US store ratings? Email **support@lmnoplabs.fun**.
