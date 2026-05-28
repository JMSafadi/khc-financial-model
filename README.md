# KHC Financial Model
### The Kraft Heinz Company (NASDAQ: KHC) | Technical Assessment — NoNighter LLC

**Analyst:** Julian Safadi | **Date:** May 2026 | **Historical source:** 10-K FY2025 (SEC Filing)

---

## Overview

3-statement integrated financial model for KHC with a 5-year forward projection (FY2026E–FY2030E). Built with a focus on accounting integrity, auditability, and clean structure — not complexity for its own sake.

---

## Model Structure (12 tabs)

| Tab | Description |
|-----|-------------|
| `00_Control` | Index, metadata, color coding legend and key assumptions summary |
| `01_Assumptions` | All model inputs centralized in one place |
| `02_Historicals` | FY2023A–FY2025A financials sourced directly from the 10-K |
| `03_Revenue` | Revenue buildup by segment (North America, International, Emerging Markets) |
| `04_Operating_Costs` | COGS and SG&A as % of net sales |
| `05_NWC` | Working capital schedule using DSO, DIO, DPO methodology |
| `06_Capex_DA` | CapEx, D&A and PP&E roll forward |
| `07_Debt` | Debt roll forward and interest expense schedule |
| `08_IS` | Projected Income Statement |
| `09_BS` | Projected Balance Sheet (with retained earnings roll) |
| `10_CFS` | Projected Cash Flow Statement (cash as model plug) |
| `11_Checks` | QA dashboard verifying model integrity across all periods |

---

## Key Assumptions

All assumptions are centralized in `01_Assumptions` and driven into the model via cross-sheet links. No hardcodes inside formulas.

| Driver | Assumption |
|--------|------------|
| Projection period | FY2026E – FY2030E (5 years) |
| Revenue — North America | −2.0% FY26E, recovering to +2.0% by FY30E |
| Revenue — International | +2.0% FY26E, stabilizing at +2.5% |
| Revenue — Emerging Markets | +2.0% FY26E, reaching +3.0% by FY28E+ |
| COGS | 67.5% of net sales FY26E, improving to 66.5% from FY28E |
| SG&A | 16.5% of net sales (flat) |
| DSO / DIO / DPO | 37d / 69d / 95d — held at FY25A levels |
| CapEx | 4.0% of net sales (flat) |
| D&A | 4.4% of net sales (flat) |
| Interest rate | 5.0% on average debt balance |
| Debt amortization | $500M/year — no new issuance assumed |
| Tax rate | 25.0% normalized (vs. distorted historical rates) |
| Dividends | $700M–$850M (reduced from ~$1.9B historical to match FCF) |
| Impairments | Excluded from projections (non-recurring) |
| Goodwill / Intangibles | Held flat at FY2025A — no acquisitions assumed |

> **Note on dividends:** KHC's historical dividend (~$1.9B/year) significantly exceeded its Free Cash Flow (~$900M in FY2025A). The projected dividend was reduced to reflect a sustainable payout given the current earnings and debt profile. This assumption is explicitly flagged in the model.

---

## Tools & Resources

| Tool | Use |
|------|-----|
| Microsoft Excel | Final model delivery |
| Google Sheets | Initial structuring and formula drafting |
| Claude (Anthropic) | Financial modeling assistance, formula logic, structure review and QA |
| ChatGPT (OpenAI) | Additional reference and validation of modeling concepts |
| Notion | Notes, assumption documentation and workflow |

---

## Data Sources

All historical figures come exclusively from the **KHC 10-K FY2025** (fiscal year ended December 27, 2025), filed with the SEC. No third-party data sources were used as inputs.

- **Income Statement:** Net sales, COGS, SG&A, D&A, interest expense, taxes, net income
- **Balance Sheet:** All asset, liability and equity line items as of FY2024A and FY2025A
- **Cash Flow Statement:** CFO, CFI and CFF for FY2023A–FY2025A
- **Source:** [KHC SEC Filings](https://ir.kraftheinzcompany.com/financials/sec-filings)

> **Note on FY2023A:** Certain balance sheet line items (PP&E, non-current assets and liabilities) were not available in the FY2025 10-K for FY2023A. These cells are marked with `--` in the model.

## Screenshots

### Assumptions
![Assumptions](01_Assumptions.png)

### Income Statement (Projected)
![Income Statement](08_IS_Income_Statement.png)

### QA Dashboard
![QA Checks](11_Checks_QA_Dashboard.png)

