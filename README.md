# Jubilant FoodWorks: Three-Statement Model and DCF Valuation

An integrated income statement, balance sheet and cash flow model for **Jubilant FoodWorks Ltd (NSE: JUBLFOOD)**, the master franchisee of Domino's in India, with a discounted cash flow (DCF) valuation. Built in Excel from the FY26 consolidated filing.

> Educational project. Not investment advice.

## Headline result

| | |
|---|---|
| Base-case value per share | **₹132.1** (valued at 25 Dec 2026) |
| Market price used | ₹437.75 |
| WACC | 12.95% |
| Terminal growth | 6.0% |
| Sensitivity range | ₹81 to ₹316 per share (WACC about 11% to 15%, growth 4% to 8%) |

My model implies a value well below the market price. The market appears to assume faster or longer growth, higher margins or a lower discount rate than my base case. Terminal value is about 61% of enterprise value, so the result depends mainly on WACC and terminal growth.

## Previews

One-page summary: [Jubilant FoodWorks DCF Summary.pdf](Jubilant%20FoodWorks%20DCF%20Summary.pdf)

![DCF valuation summary]([Previews of the model](https://github.com/yash-khatiwala/jubilant-foodworks-dcf-model/tree/49893c03a70095ed9ae07d469c43b4425351b839/Previews%20of%20the%20model))

![Sensitivity table](images/sensitivity.png)

![Forecast summary](images/forecast-summary.png)

![Model integrity checks](images/checks.png)

## What is in the workbook

| Tab | Purpose |
|---|---|
| Project Brief | The ten steps of the project |
| Raw Data | FY26 consolidated figures as filed (₹ lakh) plus market data |
| Historical | Filed statements converted to ₹ crore, reconciled to reported profit before tax, total profit and total assets |
| Assumptions | Forecast drivers for FY27E to FY36E, each with a written reason |
| Schedules | Lease liability, debt and interest, working capital, fixed assets, equity |
| IS, BS, CF | Forecast income statement, balance sheet and cash flow statement |
| DCF | Free cash flow, WACC, terminal value, equity bridge, value per share |
| Sensitivity | Value per share across WACC and terminal growth (live formulas) |
| Checks | Nine automatic tests and a five-line conclusion |

## Method in brief

- **Forecast:** ten years (FY27E to FY36E). Revenue growth starts at 12% and fades to 6.5%. EBITDA margin rises from 19.9% to 21.5%.
- **Leases (Ind AS 116):** reported EBITDA is before rent. The DCF deducts cash lease payments from cash flow and excludes lease liabilities from debt, so rent is not counted twice.
- **Free cash flow:** unlevered, after tax on EBIT, with capex and working capital changes.
- **Discount rate:** CAPM cost of equity of 13.35% (risk-free 7.3%, beta 1.10, equity risk premium 5.5%), after-tax cost of debt of 6.36%, weighted by market capitalisation and borrowings.
- **Discounting:** mid-year convention, Gordon growth terminal value, equity value rolled forward from 31 March 2026 to the valuation date at the cost of equity.
- **Equity bridge:** enterprise value less borrowings, plus cash and liquid investments, less non-controlling interest.

## Model integrity

- The balance sheet balances in every forecast year.
- Closing cash on the cash flow statement equals cash on the balance sheet.
- FY26 profit before tax, total profit and total assets agree with the reported figures.
- Colour code: blue is a typed input, black is a formula, green is a link to another sheet.
- All nine checks on the Checks tab pass.

## Limitations

- Beta (1.10) and the equity risk premium are judgements.
- Terminal year free cash flow includes a working capital release of about ₹56 crore, which flatters the value slightly.
- Terminal growth of 6% on low reinvestment implies a very high return on capital, so the base case may be generous.
- Interest rates on leases (10%) and borrowings (8.5%) are assumptions.
- One share price and one valuation date are used. There is no peer comparison or scenario analysis yet.

## Sources

- Jubilant FoodWorks consolidated results for the year ended 31 March 2026 (NSE and BSE filings).
- Reported lease liabilities at 31 March 2026 (current ₹395.1 crore, non-current ₹2,761.9 crore).
- Company commentary on store additions, like-for-like growth and margin outlook.

## How to use

1. Open `Jubilant FoodWorks DCF Model.xlsx` in Excel.
2. Change blue inputs on the Assumptions and DCF tabs. Everything else recalculates.
3. Check the Checks tab still shows ALL CHECKS PASS.

## Possible extensions

- Base, bull and bear scenario switch.
- Peer comparison with Devyani International and Westlife Foodworld.
- Reverse DCF to show the growth the market price implies.

## Author

Yash Khatiwala
