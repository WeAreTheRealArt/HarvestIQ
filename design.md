# HarvestIQ – Project Design Document

**Client:** Panchganga Gul Adat  
**Project:** Data Foundation and Market Analytics  
**Version:** 1.1  
**Date:** 27 December 2026  
**Status:** Revised – Pending Client Approval

---

## Project Overview

HarvestIQ aims to organise and validate Panchganga Gul Adat's transaction data and build a reliable foundation for market and business analysis.

The project will use monthly transaction CSV files, the Business Requirements Document (BRD), client report formats, and publicly available agricultural market data.

The main objectives are to maintain reliable transaction records, identify data-quality issues, match farmer pattis with trader sales, compare auction prices with public market prices, and analyse agency margins, payment timelines, and product performance.

The client's key business questions are whether auctions are fair and whether farmers are paid before traders pay the agency.

---

## Data Sources

| Source | Purpose |
|---|---|
| 12 monthly transaction CSV files | Primary transaction records, December 2025–November 2026 |
| Business Requirements Document (BRD) | Business rules and calculation requirements |
| Client report formats | Reference for understanding auction and transaction records |
| CEDA Agri Market Data | Historical agricultural market-price information |
| Official Agmarknet portal | Public market-price reference and cross-checking |

Public market data is expected to provide daily minimum, maximum, and modal prices, along with arrivals where available.

Market comparisons will use the appropriate commodity, market, date, grade, and unit. Missing public market observations will be documented rather than estimated.

---

## Data Flow

- **Input files:** 12 monthly transaction CSV files, BRD, client report formats, and public market data.
- **Cleaning steps:** Load and profile data, validate dates, quantities, units, rates and amounts, investigate duplicates and missing values, match farmer pattis with trader sales using the client's rule, and apply approved corrections.
- **Output tables:** Raw Transactions, Clean Transactions, Patti-Sale Matching, Market Prices, and Analytical Summary.

---

## Data Processing Approach

The processing workflow will follow these steps:

1. Load monthly CSV files without modifying the original files.
2. Examine columns, data types, missing values, category values, and numeric ranges.
3. Validate dates, quantities, units, rates, amounts, and duplicate records.
4. Match farmer patti records with trader sales using the client's matching rule.
5. Apply approved standardisation and correction rules.
6. Record unresolved records and matching exceptions.
7. Prepare clean transaction and matching tables.
8. Integrate relevant public market data.
9. Calculate approved business measures.
10. Present findings through a Streamlit dashboard and final report.

December 2025 will remain the first data slice. Processing of the remaining monthly files will continue only after client approval.

---

## Proposed Data Tables

**Raw Transactions**

Preserves the original transaction records received from the client.

It contains transaction number, date, type, party details, variety, grade, quantity, unit, rate, amount, payment date, market, remarks, commission, and hamali.

The source filename and original row number will be retained for traceability. Original files will not be overwritten.

**Clean Transactions**

Contains validated and standardised transaction records built from Raw Transactions.

It includes standardised dates and categories, validated numeric fields, approved unit conversions, source references, and validation status.

**Patti-Sale Matching**

Stores the relationship between farmer patti records and trader sale records.

It will contain the farmer patti reference, trader sale reference, matching date, pack, grade, quantity, matching method, and matching status.

Each match will be traceable to the original transaction records. Unmatched records and exceptions will also be retained for review.

**Market Prices**

Stores public market-price information from suitable sources such as CEDA Agri Market Data and the official Agmarknet portal.

It includes date, market, commodity, minimum price, maximum price, modal price, arrivals where available, source, and unit.

**Analytical Summary**

Contains aggregated results prepared from Clean Transactions, Patti-Sale Matching, and Market Prices.

It may include transaction totals, variety and grade-wise performance, auction-price comparisons, market-price differences, agency margins, payment delays, and profitability comparisons.

**Supporting Logs**

- Validation Log – checks performed and their results.
- Correction Log – original values, approved corrected values, and reasons.
- Exception Log – unresolved records and reasons for review.
- Decision Log – client-confirmed rules, working assumptions, and pending clarifications.

---

## Farmer Patti to Trader Sale Matching

Farmer patti records must be linked to the corresponding trader sale records to support transaction reconciliation and business analysis.

The following matching process will be used according to the client's instructions.

**Step 1 – Identify records**

Identify farmer patti records and trader sale records from the transaction data using the transaction type and available source information.

**Step 2 – Compare matching fields**

For each trader sale, compare unmatched farmer patti records using:

- Transaction date.
- Pack or variety.
- Grade.
- Quantity.

**Step 3 – Apply the exact matching rule**

First, match records having the same date, pack, grade, and quantity.

**Step 4 – Apply the fallback rule**

If an exact match is not available, use the oldest unmatched farmer patti item as the next matching candidate, following the client's instruction.

The fallback match will be recorded separately from an exact match so that it can be identified during review.

**Step 5 – Record the result**

Store the linked farmer patti and trader sale references, matching method, and matching status in the Patti-Sale Matching table.

**Step 6 – Handle unmatched records**

Records that cannot be matched will remain unmatched and be recorded in the exception log. They will not be silently removed or assigned an invented match.

This process will be tested on the December 2025 first data slice before being applied to the remaining monthly files.

---

## Row Accounting and Record Handling

Every row from every source CSV must be accounted for.

Each record will be tracked using its source filename and original row number, along with its transaction number where available.

Records will have one of the following statuses:

| Status | Meaning |
|---|---|
| Loaded | Record passes the applicable checks. |
| Loaded with correction | A correction has been made using an approved rule and recorded in the correction log. |
| Set aside | Record cannot currently be processed reliably and requires clarification or further investigation. |

The following rules will be followed:

- Original source files will never be overwritten.
- Missing values will not be filled using unsupported assumptions.
- Duplicate-looking records will not be deleted without verification.
- Matching decisions will be recorded and traceable.
- Unmatched records will remain available for investigation.
- Every correction and set-aside decision will have a recorded reason.
- Source row counts will be reconciled with processing results.

For December 2025, all 580 source rows have been loaded and investigated. No source rows have been silently removed.

---

## Commission Handling

As confirmed by the client, when the commission field is blank, a commission rate of **3%** will be assumed.

Existing recorded commission values will be retained and reviewed according to the available source data.

The assumed 3% rate will be documented in the correction or processing log so that it is distinguishable from commission values originally recorded in the CSV.

The calculation basis for commission will be documented separately if further clarification is required.

---

## Market Price Comparison and Powder Treatment

Market price comparisons will be performed using relevant public market data and validated transaction records.

For the main comparison, prices will be analysed across suitable varieties and grades using the appropriate market benchmark.

**Powder will be excluded from the main market comparison.**

Powder transactions will be retained in the dataset and analysed separately. They will not be mixed with other varieties when calculating market-price differences or comparing auction performance.

The appropriate public market benchmark for Powder will remain a separate matter for client confirmation.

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
| Unit validation | Qtl, Kg, and Box values and conversion requirements |
| Rate validation | Numeric values and applicable rate-unit rules |
| Amount reconciliation | Recorded amount compared with a provisional calculated amount |
| Category consistency | Variations in transaction types, varieties, grades, and other categories |
| Patti-sale matching | Exact matching, oldest-unmatched fallback, and unmatched records |
| Commission validation | Recorded commission values and the 3% rule for blanks |
| Remarks investigation | Moisture, auction, colour low, and own sale remarks |
| Numeric range checks | Unusual quantity, rate, and amount values |

Statistical outliers and calculation mismatches will be treated as investigation candidates, not automatically as incorrect records.

---

## First Data Slice – December 2025

**Source file:** December 2025 transaction CSV  
**Total source records:** 580  
**Total columns:** 18

The following findings were identified during initial profiling and investigation.

**Missing Values**

| Field | Missing records |
|---|---:|
| Party Code | 35 |
| Market | 156 |
| Payment Date | 41 |
| Commission | 187 |
| Hamali | 204 |
| Remarks | 243 |

A total of 392 records contain at least one missing value among the important fields examined. This is a count of affected records, not missing cells.

Blank commission values will now be handled using the client's confirmed 3% rule.

**Duplicate Investigation**

- 12 exact duplicate candidate rows were identified.
- These involve 6 unique transaction numbers.
- No non-exact repeated transaction-number records were identified in the additional investigation.

These records require verification against the original registers before any removal.

**Date Investigation**

- Invalid transaction dates: 0.
- Transaction dates outside December 2025: 0.
- Missing payment dates: 41.
- Payment dates before transaction dates: 6.

The six earlier payment dates require investigation. They may represent advance payments or date-entry issues and cannot be classified as errors without clarification.

**Quantity, Unit, and Amount Investigation**

- Box records: 181.
- Kg and Qtl records examined for provisional amount reconciliation: 399.
- Amount mismatch candidates among those records: 353.
- Amount differences greater than ₹1,000: 10.
- Unusual amount multiplier records: 6.

The amount comparison is provisional because unit conversions, rate interpretation, and transaction-specific business rules must be confirmed. Box quantities have not been converted because the applicable weight mapping is not yet confirmed for every variety.

**Category Investigation**

The following category variations were observed:

- Transaction type: `Sale` and `SALE`.
- Variety: `Powder` and `Pavdar`; `Rawa` and `Ravva`.
- Commission: `3`, `3%`, and `3 %`.
- Hamali: `10`, `12`, `15`, and `Rs 10`.
- Grades include numeric and descriptive labels.

These are potential standardisation opportunities. Their equivalence must be confirmed before mapping them into common categories.

**Remarks Investigation**

| Remark | Records |
|---|---:|
| Moisture | 83 |
| Colour low | 84 |
| Auction | 82 |
| Own sale | 88 |
| Blank remarks | 243 |

The meaning and effect of these remarks on quantity, grade, price, and business calculations require clarification.

**Numeric Range Investigation**

- Quantity outlier candidates: 67.
- Amount outlier candidates: 59.
- Rate outlier candidates: 0.
- Total numeric outlier candidates: 126.

These results are based on statistical IQR limits. They are flags for further review, not confirmed errors.

**First-slice conclusion:** December 2025 has been loaded, profiled, and investigated. The client's matching and commission rules have now been incorporated into the proposed design. Their application will be tested on this first data slice before full processing.

---

## Planned Business Measures

**Auction Price Analysis**

Compare transaction prices across suitable varieties, grades, and dates to understand price differences and auction outcomes.

**Market Price Comparison**

Compare relevant client transaction prices with public market modal prices and, where appropriate, minimum and maximum prices. Powder will be shown separately.

**Agency Margin Analysis**

Examine the difference between relevant purchase and sale values, considering the approved commission, hamali, and other applicable charges.

**Payment Timeline Analysis**

Measure the time between farmer payments and trader payments, subject to confirmation of payment-date meanings and transaction matching.

**Variety and Grade Performance**

Identify varieties, grades, and packs associated with higher transaction values and margins.

**Profitability Analysis**

Compare business performance across products, grades, and relevant periods using approved cost and revenue definitions.

All measures will depend on validated records and confirmed business definitions.

---

## Decision Log

| Area | Decision or assumption | Status |
|---|---|---|
| Patti-sale matching | Match using same date, pack, grade, and quantity. If no exact match exists, use the oldest unmatched item. | Confirmed by client |
| Blank commission | Assume 3% when commission is blank. | Confirmed by client |
| Powder comparison | Exclude Powder from the main market comparison and report it separately. | Confirmed by client |
| Original data | Preserve original CSV files without modification. | Project handling rule |
| Duplicate records | Treat exact duplicates as candidates and verify before removal. | Project handling rule |
| Box conversion | Do not assume a common weight for every Box record until mapping is confirmed. | Pending clarification |
| Commission calculation basis | Confirm the base amount to which the 3% rate applies, if not already defined by the BRD. | Pending clarification |
| Payment dates | Confirm the meaning of PAY_DATE for different transaction types and how partial payments are represented. | Pending clarification |
| Grade benchmarks | Confirm the appropriate public market benchmark for each grade. | Pending clarification |
| Powder benchmark | Determine the suitable market and commodity benchmark for separate Powder analysis. | Pending clarification |
| Remarks | Confirm the business impact of moisture, colour low, auction, and own sale. | Pending clarification |
| Category mapping | Confirm whether spelling and formatting variations represent the same business categories. | Pending clarification |

No pending business rule will be treated as confirmed without client clarification.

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
| Incorrect patti-sale matching | Apply the client's matching priority and retain matching references and methods. |
| Unmatched transactions | Keep unmatched records visible for review. |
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
| Week 2 | Load, validate, and reconcile monthly transaction files | December 2025 first slice investigated; revised matching rules to be tested |
| Week 3 | Market data integration, clean tables, and analytical measures | Pending |
| Week 4 | Dashboard, final report, testing, and demonstration | Pending |

---

## Approval and Next Steps

The December 2025 file is the first data slice used to understand the source structure, test validation checks, and identify data-quality and business-rule issues.

The revised design incorporates the client's instructions on farmer patti matching, commission, and Powder market comparison.

The next steps are:

- Review and approve this revised design document.
- Test the matching and commission rules on the December 2025 first data slice.
- Record any remaining exceptions and unresolved decisions.
- Continue processing the remaining monthly files only after written client approval.

**Development beyond the first data slice will remain on hold until the client provides approval.**

---

**Submitted for client review:** 27 December 2026  
**Approval status:** Pending

**Prepared by:** HarvestIQ Project Team  
**Client:** Panchganga Gul Adat