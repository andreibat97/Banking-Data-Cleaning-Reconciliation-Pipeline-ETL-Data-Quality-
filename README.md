# Banking Data Quality, Cleaning & Reconciliation Pipeline (ETL & Governance)

<p align="center">
  <img src="reports/banking_ss.png" alt="Executive BI Dashboard" width="850">
</p>

<p align="center">
  👉 <a href="https://andreibat97.github.io/Banking-Data-Cleaning-Reconciliation-Pipeline-ETL-Data-Quality-/reports/KYC-dashboard.html" target="_blank"><strong>Open Live Interactive Dashboard (KYC Command Center)</strong></a>
</p>

End-to-end **Data Engineering, Data Quality, and Business Intelligence** pipeline built across **5 heterogeneous banking data sources** (*card transactions, core banking accounts, CRM/KYC records, multi-branch loan origination, and nested JSON card events*).

The workflow ingests raw operational extracts containing real-world production defects—corrupt encodings, sentinel values, duplicate identities, mixed decimal/date formats, denormalized merchant names, statistical outliers, and invalid IBANs—and transforms them into **5 contract-certified Silver tables**, a unified **Customer 360° & KYC Gold mart (`kyc_table.csv`)**, automated HTML profiling reports, and an executive BI dashboard (`dashboard.pdf`).

<p align="center">
  <img src="datasets-processed/cleaning_ss.png" alt="Example of data cleaning process" width="850">
</p>

<p align="center">
  👉 <a href="[https://github.com/andreibat97/Banking-Data-Cleaning-Reconciliation-Pipeline-ETL-Data-Quality-/blob/main/datasets-processed/comparison_df1.html](https://htmlpreview.github.io/?https://github.com/andreibat97/Banking-Data-Cleaning-Reconciliation-Pipeline-ETL-Data-Quality-/blob/main/datasets-processed/comparison_df1.html)" target="_blank"><strong>Open Live Interactive Dashboard (KYC Command Center)</strong></a>
</p>
---

## Key Highlights & Results

* **Two-Phase Data Contracts (`Pandera`):** Lenient structural schemas (`lazy=True`) at ingestion prevent pipeline crashes on dirty inputs, while strict output models (`pa.DataFrameModel`, `strict=True`) certify regex patterns, numeric bounds, and closed categorical domains.
* **Cent-Level Financial Precision (`Int64`):** Monetary amounts and balances are stripped of mixed European/Anglo-Saxon separators and converted to exact integer cents (`_intdec`), eliminating floating-point rounding drift and standardizing currencies under **ISO-4217** (`EUR`, `USD`, `GBP`).
* **Entity Resolution & Identity Clustering (`thefuzz`):**
  * Consolidated **39 dirty merchant variants into 12 canonical merchants** using deterministic rules plus fuzzy `token_set_ratio` matching.
  * Restored missing Spanish diacritics via frequency-based clustering (protected by a `do_not_merge` exclusion list) and corrected **127 inverted customer names** and **78 postal address variants**.
* **Cryptographic IBAN Validation & Cross-Table Reconciliation (ISO-13616):** Implemented the **Modulo 97** check-digit algorithm to detect **75 corrupted IBANs** in Core Banking (`df2`), automatically repairing **70 via cross-table lookup** against validated card events (`df5`) and remediating the remaining **5 edge cases** to achieve **100% compliance across all 1,500 accounts**.
* **Robust Outlier Detection (MAD):** Flagged anomalous transaction amounts (`is_outlier`) per merchant using a **Modified Z-Score based on Median Absolute Deviation** (`|Z| > 3.5`).
* **Customer 360° Gold Mart & BI Reporting:** Reconciled CRM profiles, deposit balances, active loan exposure, and deduplicated card spend into `kyc_table.csv` (1,000 unique customers), powering the 5-page executive report in `dashboard.pdf`.

---

## Data Sources & Pipeline Coverage

| Source File | Layer ID | Raw Format & Quirks | Raw Shape | Clean Shape | Key Transformations Applied |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `card_transactions.csv` | `df1` | Pipe-delimited (`\|`), mixed dates & currencies | `20,600 × 8` | `20,600 × 8` | ISO-4217/8601 normalization, `Int64` cents, fuzzy merchant resolution, modal MCC imputation |
| `core_banking_accounts.csv` | `df2` | Semicolon-delimited (`;`), `cp1252` encoding, 75 invalid IBANs | `1,500 × 8` | `1,500 × 9` | Encoding fix, sentinel removal, Modulo 97 IBAN validation & cross-table recovery |
| `crm_kyc.xlsx` | `df3` | Excel (`customers` sheet, header at row 3), `-DUP` rows | `1,060 × 11` | `1,000 × 10` | Deduplication (`-DUP`), diacritic & name-order restoration, address cleanup, legal-age flag (`teenager`) |
| `loan_origination.xlsx` | `df4` | Multi-sheet Excel (`north_office` + `south_office`) | `400 × 10` | `400 × 14` | Multi-branch consolidation with `source_sheet` lineage, chronological error flags, ambiguous status resolution |
| `card_events_nested.json` | `df5` | Nested JSON with composite amounts & Unix timestamps | `3,000 × 15` | `3,000 × 14` | JSON flattening, regex rescue of nested card hashes/channels, EUR conversion, MAD outlier flagging |

---

## Repository Structure

```text
├── code.ipynb                     # Main ETL, Data Quality, Reconciliation & Gold Modeling notebook
├── card_transactions.csv          # Raw card transaction ledger (pipe-delimited)
├── core_banking_accounts.csv      # Raw core banking account master (cp1252, semicolon-delimited)
├── crm_kyc.xlsx                   # Raw CRM & KYC customer workbook
├── loan_origination.xlsx          # Raw multi-branch loan origination workbook
├── card_events_nested.json        # Raw nested JSON card payment events
├── kyc_table.csv                  # Final Gold-layer Customer 360° & KYC analytical table
├── dashboard.pdf                       # 5-page Executive BI Dashboard export
└── docs_generated/                # Generated pipeline artifacts (created on execution)
    ├── initial_report_summary.csv # Pre-cleaning missingness & cardinality audit
    ├── clean_report_summary.csv   # Post-cleaning certification metrics
    ├── df1_clean.csv .. df5_clean.csv
    ├── df1raw_report_profile.html # ydata-profiling baseline report
    ├── df1clean_report_profile.html # ydata-profiling certified report
    └── comparison_df1.html        # Side-by-side raw vs. clean differential report
```

---

## Pipeline Architecture

1. **Environment Setup & Tech Stack:** Configures `pandas`, `numpy`, `pandera`, `thefuzz`, and `ydata-profiling`.
2. **Multi-Source Ingestion & Lineage:** Loads CSV, multi-sheet Excel, and nested JSON sources while preserving branch provenance (`source_sheet`).
3. **Lenient Ingestion Contracts:** Validates raw column structures via `Pandera` (`lazy=True`) and enforces row-count assertions in `load_all()`.
4. **Initial Quality Audit:** Standardizes non-standard null tokens (`NA`, `null`, `-`, `?`, `nan`) and exports `initial_report_summary.csv`.
5. **Silver Layer Cleaning & Enrichment:** Applies ISO-4217 currency mapping, sentinel filtering (`-1`, `-999`, `9999`, `1900-01-01`), cent-level `Int64` casting, ISO-8601 date parsing, fuzzy merchant/customer entity resolution, modal MCC imputation, and MAD outlier detection.
6. **Strict Schema Certification:** Validates all cleaned datasets against strict `pa.DataFrameModel` contracts.
7. **Cross-Table IBAN Reconciliation:** Executes ISO-13616 Modulo 97 verification and repairs corrupted account IBANs using validated card event records.
8. **Post-Cleaning Audit & HTML Profiling:** Generates `clean_report_summary.csv` and interactive before/after `ydata-profiling` HTML reports.
9. **Gold Layer Modeling (`crm_loans_core` & `kyc_table`):** Consolidates customer demographics, primary account metadata, total deposits (`EUR`), active loan exposure (`EUR`), net bank liquidity (`customer_balance_bank`), and deduplicated card spend (`total_spent`) using `one_to_one` relational integrity checks.

---

## Gold Layer Schema (`kyc_table.csv`)

The final analytical mart (`1,000 rows × 19 columns`) provides a single source of truth per customer:

* **Customer & KYC Attributes:** `customer_id`, `customer_name`, `document_id`, `customer_phone`, `customer_email`, `customer_birth_date`, `customer_address`, `country`, `teenager`
* **Primary Banking Relationship:** `account_id`, `IBAN`, `status`, `open_date`, `total_accounts`
* **Financial & Behavioral Metrics (EUR):** `total_balance_eur`, `total_loans`, `total_principal_eur`, `customer_balance_bank` (*Deposits − Active Loan Principal*), `total_spent` (*Deduplicated Card Spend*)

---

## Quickstart

### 1. Install Dependencies
```bash
pip install "numpy<2.3" pandas pandera thefuzz numba ydata-profiling openpyxl
```

### 2. Run the Pipeline
Open `code.ipynb` in Jupyter Lab / VS Code and execute all cells sequentially. Make sure all 5 raw data files remain in the root directory alongside `code.ipynb`. All certified CSVs and HTML profiling reports will be exported automatically to `docs_generated/`.
