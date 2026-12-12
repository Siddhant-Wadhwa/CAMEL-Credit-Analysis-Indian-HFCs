# CAMEL Credit Analysis of Indian Housing Finance Companies (FY2019 to FY2023)

A comparative assessment of the financial strength of five listed Indian housing finance companies (HFCs) using the CAMEL framework, built from 25 company annual reports. Originally completed as my BBA Finance dissertation at UPES (2024), and rebuilt here as a transparent, formula-driven Excel workbook.

## Why this project

Housing finance companies are non-bank lenders that fund long-term mortgages with borrowed money, which makes capital strength, leverage, asset quality and liquidity central to their credit profile. After the IL&FS and DHFL defaults (2018 to 2019) and the COVID-19 period, the sector went through a real stress test. This project asks a simple question: **across FY2019 to FY2023, which of these lenders looked financially strongest, and why?**

## Companies covered

| Company | Type |
|---|---|
| HDFC Ltd | Private HFC (merged into HDFC Bank, July 2023) |
| LIC Housing Finance Ltd | Promoted by LIC of India |
| Indiabulls Housing Finance Ltd | Private HFC |
| PNB Housing Finance Ltd | Promoted by Punjab National Bank |
| HUDCO | Government-owned housing and urban infrastructure lender |

Selected by market capitalisation.

## Method

CAMEL is a supervisory framework used by banking regulators, including the RBI, to assess financial institutions across five pillars. I followed the CAMEL scoring approach applied to Indian HFCs by Kumar, Kumar, Hamid and Pandey (2022), and applied it to updated FY2019 to FY2023 data.

| Pillar | Ratio | Better when |
|---|---|---|
| **C**apital adequacy | Capital Adequacy Ratio (CAR) | Higher |
| | Debt-to-Equity | Lower |
| **A**sset quality | Net NPA Ratio | Lower |
| | Return on Assets | Higher |
| **M**anagement efficiency | Return on Net Worth | Higher |
| **E**arnings | Net Profit Margin | Higher |
| | Return on Capital Employed | Higher |
| **L**iquidity | Current Ratio | Closest to 2.0 |
| | Dividend Payout Ratio | Higher |

**Scoring:** for each ratio, I took each lender's 5-year average and scored it 1 (weakest) to 5 (strongest) relative to the peer group. Scores add up to pillar totals and an overall score out of 45.

## Results

| | HDFC | LIC HFL | Indiabulls | PNB HF | HUDCO |
|---|---|---|---|---|---|
| Capital adequacy | 7 | 2 | 9 | 4 | 8 |
| Asset quality | 9 | 3 | 6 | 3 | 9 |
| Management | 5 | 4 | 2 | 1 | 3 |
| Earnings | 8 | 3 | 8 | 6 | 5 |
| Liquidity | 7 | 6 | 9 | 5 | 3 |
| **Overall (/45)** | **36** | **18** | **34** | **19** | **28** |
| **Rank** | **1** | **5** | **2** | **4** | **3** |

## Key findings

- **All five lenders met the 12% NHB capital adequacy minimum** in every year. HUDCO held by far the largest buffer (65.1% average CAR), reflecting its government ownership and lower leverage.
- **HDFC ranked first overall** on consistent strength across every pillar, with the highest ROA (2.37%), RONW (13.5%) and net profit margin (26.6%).
- **Indiabulls ranked a close second** on capital, earnings and liquidity, but its management score suffered as RONW fell from 21.6% in FY2019 to about 5% by FY2023.
- **LIC Housing Finance ranked last.** It was the most leveraged lender, averaging 10.2x debt-to-equity against roughly 4.2x to 4.7x for HDFC, Indiabulls and HUDCO. It also had the lowest ROA (1.08%) and net profit margin (12.8%), and its net NPAs rose from 1.08% to about 2.5%.
- **PNB Housing Finance ranked fourth.** It had the weakest asset quality, with net NPAs peaking at 5.06% in FY2022, and paid no dividends from FY2020 to FY2023.

## Credit memo: LIC Housing Finance

LIC HFL scores lowest in the peer group, yet it holds a CRISIL AAA/Stable rating. The [one-page credit memo](LIC_HFL_Credit_Memo.pdf) explains why: its standalone metrics are the weakest of the five (10.2x leverage, 1.08% ROA, rising net NPAs), but support from its parent, LIC of India (45.24% stake), underpins its overall credit profile.

## Repository contents

| File | What it is |
|---|---|
| `CAMEL_Analysis_Indian_HFCs.xlsx` | Ratio data for all 5 years, scoring logic and final ranking. All scores and totals are live Excel formulas, so changing any input updates the ranking. |
| `LIC_HFL_Credit_Memo.pdf` | One-page credit memo on LIC Housing Finance: business profile, key ratios vs peers, strengths, weaknesses and outlook |
| `README.md` | This summary |

## Limitations and data notes

- **Management efficiency is measured by Return on Net Worth**, so the overall score is out of 45 (9 ratios x 5 points).
- **ROCE is averaged over FY2019 to FY2022**, as FY2023 figures were not consistent across sources. FY2023 dividend payouts are calculated from each company's declared dividend and EPS. Sources are noted in the workbook.
- Scores are **relative to this peer group only**, and CAMEL here uses public financial data, so it leaves out the qualitative judgement (management, governance, funding access) that a real credit rating includes.
- This is an academic exercise, not a credit rating or investment advice.

## Skills demonstrated

Financial statement analysis · credit and ratio analysis (capital adequacy, leverage, asset quality, liquidity) · peer benchmarking · Excel modelling with transparent, formula-driven scoring

## Reference

Kumar, M., Kumar, S., Hamid, M. A. and Pandey, S. (2022). *Comparative Analysis of the Financial Performance of Selected Indian Housing Finance Companies*. Preprint, Investment Management and Financial Innovations.

Company annual reports, FY2018-19 to FY2022-23: HDFC Ltd, LIC Housing Finance Ltd, Indiabulls Housing Finance Ltd, PNB Housing Finance Ltd, HUDCO.
