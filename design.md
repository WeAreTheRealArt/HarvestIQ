# HarvestIQ – Project Design Document

**Client:** Panchganga Gul Adat  
**Project:** Data Foundation and Market Analytics  
**Version:** 1.0  
**Date:** 27 December 2026  
**Status:** Submitted for Client Review and Approval

---

## 1. Project Overview

HarvestIQ aims to organise and validate Panchganga Gul Adat's transaction data and develop a reliable foundation for market and business analysis.

The project will use the client's monthly transaction CSV files, Business Requirements Document (BRD), report formats, and publicly available agricultural market data.

The main objectives are:

- Build a reliable and traceable transaction dataset.
- Identify missing, duplicate, inconsistent, and unusual records.
- Standardise data using documented and approved rules.
- Compare auction prices with relevant public market prices.
- Analyse transaction values, agency margins, payment timelines, and product performance.
- Provide understandable insights through a dashboard and final report.

The client's key business questions are whether auctions are fair and whether farmers are paid before traders pay the agency.

## 2. Data Sources

The project will use the following sources:

| Source | Purpose |
|---|---|
| 12 monthly transaction CSV files | Primary transaction records, December 2025–November 2026 |
| Business Requirements Document (BRD) | Business rules, calculations, and expected outcomes |
| Client report formats | Reference for understanding daily auction and transaction records |
| CEDA Agri Market Data | Proposed source for historical agricultural market-price information |
| Official Agmarknet portal | Public market-price reference and cross-checking |

Public market data is expected to provide daily minimum, maximum, and modal prices, along with arrivals where available. Prices will be compared only after confirming the appropriate commodity, market, date, and unit.

Missing public market observations will be documented rather than estimated or invented.

## 3. Data Processing Workflow

The proposed processing workflow is:

1. **Source loading:** Load monthly CSV files without modifying the original files.
2. **Initial profiling:** Examine columns, data types, missing values, category values, and numeric ranges.
3. **Validation:** Run checks for dates, quantities, units, rates, amounts, duplicates, and missing values.
4. **Investigation:** Review unusual records and compare them with available source information.
5. **Standardisation:** Apply only documented and approved formatting or category corrections.
6. **Exception handling:** Record unresolved records with reasons; do not silently delete or alter them.
7. **Clean data preparation:** Build the structured transaction dataset.
8. **Market-data integration:** Prepare comparable public market-price records.
9. **Analytics:** Calculate approved business measures.
10. **Reporting:** Present findings through a Streamlit dashboard and final report.

The December 2025 file will be used as the first data slice. Processing of the remaining monthly files will proceed after client approval of this design.

## 4. Proposed Data Tables

The following tables are planned for the data foundation.

### 4.1 Raw Transactions

**Purpose:** Preserve the original transaction records as received.

**Built from:** The monthly client CSV files.

**Contains:**
- Original transaction fields.
- Transaction number and date.
- Transaction type and party details.
- Variety, grade, quantity, and unit.
- Rate and amount.
- Payment date, market, remarks, commission, and hamali.
- Source filename and original row number for traceability.

The raw table will remain unchanged and serve as the reference for all subsequent processing.

### 4.2 Clean Transactions

**Purpose:** Store validated and standardised transaction records.

**Built from:** Raw Transactions after applying approved validation and correction rules.

**Contains:**
- Standardised transaction dates and category labels.
- Validated numeric fields.
- Consistent units where conversion rules are approved.
- Original source references.
- Validation status and relevant issue flags.

Each source record will retain its link to the original file and row.

### 4.3 Market Prices

**Purpose:** Store public market-price information for comparison with client transaction prices.

**Built from:** CEDA Agri Market Data and official Agmarknet data, subject to source and market suitability.

**Contains:**
- Date.
- Market and commodity.
- Minimum price.
- Maximum price.
- Modal price.
- Arrivals, where available.
- Source and unit information.

Market prices will be converted to a common unit only through documented conversion rules.

### 4.4 Analytical Summary

**Purpose:** Store aggregated results for dashboard visualisations and business reporting.

**Built from:** Clean Transactions and Market Prices.

**May include:**
- Transaction totals and volumes.
- Variety and grade-wise performance.
- Auction-price comparisons.
- Market-price differences.
- Agency margin measures.
- Payment-delay measures.
- Profitability comparisons.

Only measures supported by validated data and approved business definitions will be included.

### 4.5 Supporting Validation and Investigation Logs

The processing workflow will also maintain supporting records:

- **Validation Log:** Records checks performed and their results.
- **Correction Log:** Records approved corrections, original values, corrected values, and reasons.
- **Exception Log:** Records unresolved or set-aside records and the reason for review.

These logs ensure that data changes and investigation decisions remain traceable.

## 5. Row Accounting and Record Handling

Every row from every source CSV must be accounted for.

Each record will be tracked using its source filename and original row number, along with its transaction number where available.

Records will be assigned one of three statuses:

| Status | Meaning |
|---|---|
| Loaded | Record passes the applicable checks. |
| Loaded with correction | A correction has been made using an approved rule and recorded in the correction log. |
| Set aside | Record cannot currently be processed reliably and requires clarification or further investigation. |

Important handling rules:

- Original source files will never be overwritten.
- Missing values will not be filled with assumptions.
- Duplicate-looking records will not be deleted without verification.
- Unresolved business rules will not be applied independently.
- Every correction and set-aside decision will have a recorded reason.
- Source row counts will be reconciled with the processing results.

For the first December 2025 data slice, all 580 source rows have been loaded and investigated. No source rows have been silently removed.

## 6. Data Validation Checks

The first data slice has been examined using Python and Pandas. The following checks form the initial validation framework.

| Check | What it examines |
|---|---|
| Missing values | Missing party codes, market, payment dates, commission, hamali, and remarks |
| Duplicate records | Exact duplicate rows and repeated transaction numbers |
| Date validation | Date formats, invalid dates, and dates outside the expected month |
| Payment-date validation | Missing payment dates and payment dates before transaction dates |
| Quantity validation | Zero, negative, unusual, or inconsistent quantities |
| Unit validation | Qtl, Kg, and Box values and their conversion requirements |
| Rate validation | Numeric values and the applicable rate-unit rules |
| Amount reconciliation | Recorded amount compared with a provisional calculated amount |
| Category consistency | Variations in transaction types, varieties, grades, and other categories |
| Remarks investigation | Moisture, auction, colour low, and own sale remarks |
| Numeric range checks | Unusual quantity, rate, and amount values |

Statistical outliers and calculation mismatches will be treated as investigation candidates, not automatically as incorrect records.

## 7. First Data Slice: December 2025 Findings

**Source file:** December 2025 transaction CSV  
**Total source records:** 580  
**Columns:** 18

The following findings were identified during initial profiling and investigation.

### 7.1 Missing Values

| Field | Missing records |
|---|---:|
| Party Code | 35 |
| Market | 156 |
| Payment Date | 41 |
| Commission | 187 |
| Hamali | 204 |
| Remarks | 243 |

A total of **392 records** contain at least one missing value among the important fields examined. This is a count of affected records, not missing cells.

### 7.2 Duplicate Investigation

- 12 exact duplicate candidate rows were identified.
- These involve 6 unique transaction numbers.
- No non-exact repeated transaction-number records were identified in the additional investigation.

These records require verification against the original registers before any removal.

### 7.3 Date Investigation

- Invalid transaction dates: 0.
- Transaction dates outside December 2025: 0.
- Missing payment dates: 41.
- Payment dates before transaction dates: 6.

The six earlier payment dates require investigation. They may represent advance payments or date-entry issues and cannot be classified as errors without clarification.

### 7.4 Quantity, Unit, and Amount Investigation

- Box records: 181.
- Kg and Qtl records examined for provisional amount reconciliation: 399.
- Amount mismatch candidates among those records: 353.
- Amount differences greater than ₹1,000: 10.
- Unusual amount multiplier records: 6.

The amount comparison is provisional because unit conversions, rate interpretation, and transaction-specific business rules must be confirmed. Box quantities have not been converted because the applicable weight mapping is not yet confirmed for every variety.

### 7.5 Category Investigation

The following category variations were observed:

- Transaction type: `Sale` and `SALE`.
- Variety: `Powder` and `Pavdar`; `Rawa` and `Ravva`.
- Commission: `3`, `3%`, and `3 %`.
- Hamali: `10`, `12`, `15`, and `Rs 10`.
- Grades include numeric and descriptive labels.

These are potential standardisation opportunities. Their equivalence must be confirmed before mapping them into common categories.

### 7.6 Remarks Investigation

| Remark | Records |
|---|---:|
| Moisture | 83 |
| Colour low | 84 |
| Auction | 82 |
| Own sale | 88 |
| Blank remarks | 243 |

The meaning and effect of these remarks on quantity, grade, price, and business calculations require clarification.

### 7.7 Numeric Range Investigation

- Quantity outlier candidates: 67.
- Amount outlier candidates: 59.
- Rate outlier candidates: 0.
- Total numeric outlier candidates: 126.

These results are based on statistical IQR limits. They are flags for further review, not confirmed errors.

**First-slice conclusion:** December 2025 has been loaded, profiled, and investigated. The findings provide an initial understanding of the data quality issues and business rules that need confirmation before full processing.

## 8. Planned Business Measures

The following measures are proposed for the analytical stage.

### 8.1 Auction Price Analysis

Compare transaction prices across varieties, grades, and dates to understand price differences and auction outcomes.

### 8.2 Market Price Comparison

Compare relevant client transaction prices with public market modal prices and, where appropriate, minimum and maximum prices.

### 8.3 Agency Margin Analysis

Examine the difference between relevant purchase and sale values, considering approved commission, hamali, and other applicable charges.

### 8.4 Payment Timeline Analysis

Measure the time between farmer payments and trader payments, subject to confirmation of payment-date meanings and transaction matching.

### 8.5 Variety and Grade Performance

Identify varieties, grades, and packs associated with higher transaction values and margins.

### 8.6 Profitability Analysis

Compare business performance across products, grades, and relevant periods using approved cost and revenue definitions.

All measures depend on validated records and confirmed business rules. No measure will be calculated using unsupported assumptions.

## 9. Business Rules Requiring Client Confirmation

The following matters remain open and must be confirmed before final analytical calculations.

| Area | Clarification required |
|---|---|
| Transaction types | Relationship and treatment of Aavak, Purchase, Patti, Vikri, Sale, and SALE |
| Patti-sale matching | How farmer patti records are matched with trader sales, including combined lots |
| Box conversion | Applicable weight conversion by variety and pack |
| Rate and amount | Correct calculation and unit interpretation for each transaction type |
| Commission | Treatment of blank commission values and confirmation of the applicable calculation basis |
| Hamali | Whether charges are per transaction, box, or quantity |
| Payment dates | Meaning of PAY_DATE for different transaction types and treatment of partial payments |
| Grade benchmarks | Confirmation of the appropriate market-price benchmark for each grade |
| Powder benchmark | Appropriate commodity and market for comparison |
| Remarks | Business impact of moisture, colour low, auction, and own sale |
| Market mapping | Appropriate public market and commodity for comparison |

The BRD provides initial rules, including a 3% commission reference, rate interpretation based on the recorded rate, grade benchmarks, and an 11% annualised early-payment cost reference. These will be treated as provisional wherever the source data or other BRD sections leave room for ambiguity.

Conflicting or incomplete rules will be referred to the client through the designated SPOC before implementation.

## 10. Technology Stack

| Component | Technology |
|---|---|
| Programming | Python |
| Data processing | Pandas |
| Data validation | Pandera |
| Analytical database | DuckDB |
| Dashboard | Streamlit |
| Version control | Git and GitHub |
| Environment | Python virtual environment |
| Deployment | Docker and GitHub Actions, where required |

## 11. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Missing or incomplete records | Track missing values and maintain exception logs. |
| Duplicate-looking transactions | Verify against source records before removal. |
| Inconsistent categories | Apply only confirmed standardisation mappings. |
| Unclear units and conversions | Obtain client confirmation before calculations. |
| Incorrect amount reconciliation | Use approved rate and unit rules for each transaction type. |
| Missing public market data | Document unavailable dates and avoid unsupported estimates. |
| Unclear payment relationships | Confirm payment meanings and matching rules before measuring delays. |
| Incorrect business assumptions | Maintain a decision log and seek client approval. |
| Sensitive party information | Restrict access to raw data and exclude personal details from public reports and repositories. |

## 12. Implementation Plan

| Phase | Planned work | Status |
|---|---|---|
| Week 1 | Requirements, repository setup, environment, design document, and team allocation | Completed |
| Week 2 | Load, validate, and reconcile monthly transaction files | First data slice investigated; full processing pending approval |
| Week 3 | Market data integration, clean tables, and analytical measures | Pending |
| Week 4 | Dashboard, final report, testing, and demonstration | Pending |

## 13. Approval and Next Steps

The December 2025 file is the first data slice used to understand the source structure, test validation checks, and identify data-quality and business-rule issues.

The next steps are:

1. Review and approve this design document.
2. Confirm the outstanding business rules.
3. Incorporate approved decisions into the processing workflow.
4. Continue with the remaining monthly files.
5. Build the final analytical tables, dashboard, and report.

**Development beyond the first data slice will remain on hold until the client provides approval.**

---

**Prepared by:** HarvestIQ Project Team  
**Client:** Panchganga Gul Adat  
**Document status:** Submitted for review and approval