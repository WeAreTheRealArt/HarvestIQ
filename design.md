# HarvestIQ – Project Design Document

**Client:** Panchganga Gul Adat  
**Project:** Data Foundation and Market Analytics  
**Version:** 1.0  
**Date:** 27 December 2026  
**Approval Status:** Pending Client Approval

---

## Project Overview

HarvestIQ aims to organise and validate Panchganga Gul Adat's transaction data and build a reliable foundation for market and business analysis.

The project will use monthly transaction CSV files, the Business Requirements Document (BRD), client report formats, and publicly available agricultural market data.

The main objectives are to:

- Build a reliable and traceable transaction dataset.
- Identify missing, duplicate, inconsistent, and unusual records.
- Standardise data using documented and approved rules.
- Compare auction prices with relevant public market prices.
- Analyse transaction values, agency margins, payment timelines, and product performance.
- Present useful insights through a dashboard and final report.

The client's key business questions are whether auctions are fair and whether farmers are paid before traders pay the agency.

---

## Data Sources

The following sources will be used:

| Source | Purpose |
|---|---|
| 12 monthly transaction CSV files | Primary transaction records, December 2025–November 2026 |
| Business Requirements Document (BRD) | Business rules, calculations, and expected outcomes |
| Client report formats | Reference for understanding daily auction and transaction records |
| CEDA Agri Market Data | Proposed source for historical agricultural market-price information |
| Official Agmarknet portal | Public market-price reference and cross-checking |

Public market data is expected to provide daily minimum, maximum, and modal prices, along with arrivals where available. Prices will be compared only after confirming the appropriate commodity, market, date, and unit.

Missing public market observations will be documented rather than estimated or invented.

---

## Data flow

- **Input files:** 12 monthly transaction CSV files, BRD, client report formats, and public market data.
- **Cleaning steps:** Load and profile data, validate dates, quantities, units, rates and amounts, investigate duplicates and missing values, and apply only approved corrections.
- **Output tables:** Raw Transactions, Clean Transactions, Market Prices, and Analytical Summary.

---

## Data Processing Approach

The proposed processing workflow is:

1. Load monthly CSV files without modifying the original files.
2. Examine columns, data types, missing values, category values, and numeric ranges.
3. Validate dates, quantities, units, rates, amounts, duplicates, and missing values.
4. Investigate unusual records using available source information.
5. Apply only documented and approved formatting or category corrections.
6. Record unresolved records with reasons instead of silently deleting or changing them.
7. Prepare the clean transaction dataset.
8. Integrate relevant public market data.
9. Calculate approved business measures.
10. Present findings through a Streamlit dashboard and final report.

December 2025 is being used as the first data slice. Processing of the remaining monthly files will continue after the client approves this design.

---

## Proposed Data Tables

**Raw Transactions**

The raw table will preserve the original transaction records as received from the client.

It will contain the original transaction fields, including transaction number, date, type, party details, variety, grade, quantity, unit, rate, amount, payment date, market, remarks, commission, and hamali.

The source filename and original row number will also be retained for traceability. Original source files will not be overwritten.

**Clean Transactions**

This table will contain validated and standardised transaction records built from the raw data.

It will include standardised dates and category labels, validated numeric fields, consistent units where conversion rules are approved, source references, validation status, and relevant issue flags.

**Market Prices**

This table will contain public market-price information collected from suitable sources such as CEDA Agri Market Data and the official Agmarknet portal.

It will include date, market, commodity, minimum price, maximum price, modal price, arrivals where available, source, and unit information.

Market prices will be converted to a common unit only through documented conversion rules.

**Analytical Summary**

This table will contain aggregated results prepared from Clean Transactions and Market Prices.

It may include transaction totals, volumes, variety and grade-wise performance, auction-price comparisons, market-price differences, agency margins, payment delays, and profitability comparisons.

Only measures supported by validated data and approved business definitions will be included.

**Supporting Logs**

The processing workflow will also maintain:

- Validation Log – records checks performed and their results.
- Correction Log – records original values, approved corrected values, and reasons.
- Exception Log – records unresolved or set-aside records and the reasons for review.

These logs will help maintain traceability throughout the project.

---

## Row Accounting and Record Handling

Every row from every source CSV must be accounted for.

Each record will be tracked using its source filename and original row number, along with its transaction number where available.

Records will be assigned one of the following statuses:

| Status | Meaning |
|---|---|
| Loaded | Record passes the applicable checks. |
| Loaded with correction | A correction has been made using an approved rule and recorded in the correction log. |
| Set aside | Record cannot currently be processed reliably and requires clarification or further investigation. |

The following rules will be followed:

- Original source files will never be overwritten.
- Missing values will not be filled using assumptions.
- Duplicate-looking records will not be deleted without verification.
- Unresolved business rules will not be applied independently.
- Every correction and set-aside decision will have a recorded reason.
- Source row counts will be reconciled with processing results.

For the December 2025 first data slice, all 580 source rows have been loaded and investigated. No source rows have been silently removed.

---

## Data Validation Checks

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

---

## First Data Slice – December 2025

**Source file:** December 2025 transaction CSV  
**Total source records:** 580  
**Total columns:** 18

The following findings were identified during initial profiling and investigation.

**Missing values**

| Field | Missing records |
|---|---:|
| Party Code | 35 |
| Market | 156 |
| Payment Date | 41 |
| Commission | 187 |
| Hamali | 204 |
| Remarks | 243 |

A total of **392 records** contain at least one missing value among the important fields examined. This is a count of affected records, not missing cells.

**Duplicate investigation**

- 12 exact duplicate candidate rows were identified.
- These involve 6 unique transaction numbers.
- No non-exact repeated transaction-number records were identified in the additional investigation.

These records require verification against the original registers before any removal.

**Date investigation**

- Invalid transaction dates: 0.
- Transaction dates outside December 2025: 0.
- Missing payment dates: 41.
- Payment dates before transaction dates: 6.

The six earlier payment dates require investigation. They may represent advance payments or date-entry issues and cannot be classified as errors without clarification.

**Quantity, unit, and amount investigation**

- Box records: 181.
- Kg and Qtl records examined for provisional amount reconciliation: 399.
- Amount mismatch candidates among those records: 353.
- Amount differences greater than ₹1,000: 10.
- Unusual amount multiplier records: 6.

The amount comparison is provisional because unit conversions, rate interpretation, and transaction-specific business rules must be confirmed. Box quantities have not been converted because the applicable weight mapping is not yet confirmed for every variety.

**Category investigation**

The following category variations were observed:

- Transaction type: `Sale` and `SALE`.
- Variety: `Powder` and `Pavdar`; `Rawa` and `Ravva`.
- Commission: `3`, `3%`, and `3 %`.
- Hamali: `10`, `12`, `15`, and `Rs 10`.
- Grades include numeric and descriptive labels.

These are potential standardisation opportunities. Their equivalence must be confirmed before mapping them into common categories.

**Remarks investigation**

| Remark | Records |
|---|---:|
| Moisture | 83 |
| Colour low | 84 |
| Auction | 82 |
| Own sale | 88 |
| Blank remarks | 243 |

The meaning and effect of these remarks on quantity, grade, price, and business calculations require clarification.

**Numeric range investigation**

- Quantity outlier candidates: 67.
- Amount outlier candidates: 59.
- Rate outlier candidates: 0.
- Total numeric outlier candidates: 126.

These results are based on statistical IQR limits. They are flags for further review, not confirmed errors.

**First-slice conclusion:** December 2025 has been loaded, profiled, and investigated. The findings provide an initial understanding of the data-quality issues and business rules that need confirmation before full processing.

---

## Planned Business Measures

The following measures are proposed for the analytical stage:

**Auction Price Analysis**

Compare transaction prices across varieties, grades, and dates to understand price differences and auction outcomes.

**Market Price Comparison**

Compare relevant client transaction prices with public market modal prices and, where appropriate, minimum and maximum prices.

**Agency Margin Analysis**

Examine the difference between relevant purchase and sale values, considering approved commission, hamali, and other applicable charges.

**Payment Timeline Analysis**

Measure the time between farmer payments and trader payments, subject to confirmation of payment-date meanings and transaction matching.

**Variety and Grade Performance**

Identify varieties, grades, and packs associated with higher transaction values and margins.

**Profitability Analysis**

Compare business performance across products, grades, and relevant periods using approved cost and revenue definitions.

All measures depend on validated records and confirmed business rules. No measure will be calculated using unsupported assumptions.

---

## Business Rules Requiring Client Confirmation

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

The BRD provides initial rules, including a 3% commission reference, rate interpretation based on the recorded rate, grade benchmarks, and an 11% annualised early-payment cost reference.

These will be treated as provisional wherever the source data or other BRD sections leave room for ambiguity. Conflicting or incomplete rules will be referred to the client through the designated SPOC before implementation.

---

## Technology Stack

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

---

## Risks and Mitigation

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

---

## Implementation Plan

| Phase | Planned work | Status |
|---|---|---|
| Week 1 | Requirements, repository setup, environment, design document, and team allocation | Completed |
| Week 2 | Load, validate, and reconcile monthly transaction files | First data slice investigated; full processing pending approval |
| Week 3 | Market data integration, clean tables, and analytical measures | Pending |
| Week 4 | Dashboard, final report, testing, and demonstration | Pending |

---

## Approval and Next Steps

The December 2025 file is the first data slice used to understand the source structure, test validation checks, and identify data-quality and business-rule issues.

The next steps are:

- Review and approve this design document.
- Confirm the outstanding business rules.
- Incorporate approved decisions into the processing workflow.
- Continue with the remaining monthly files.
- Build the final analytical tables, dashboard, and report.

**Development beyond the first data slice will remain on hold until the client provides approval.**

---

**Submitted for client approval:** 27 December 2026  
**Approval status:** Pending

**Prepared by:** HarvestIQ Project Team  
**Client:** Panchganga Gul Adat