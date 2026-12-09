# Clearpath

A single-file, responsive tax-filing UX prototype. Answer plain-language questions about filing status, dependents, W-2 income, business income and expenses, interest, and deductions; the app calculates a 2025 federal estimate and shows a refund, balance due, or even.

**Live demo:** https://henrimety.github.io/tax-services-app/

## What it does

- **W-2 builder.** Box 1 and Box 2 are up front. Expand any card for Boxes 3–20, including Social Security/Medicare withholding (Boxes 4 and 6), state and local boxes (16–19), Box 12 codes, Box 13 checkboxes, and Box 14/15/20 references. Box 4 + 6 feed the federal payment total; state/local amounts are shown for reference but excluded from the federal estimate.
- **Business income (Schedule C).** Gross receipts, returns & allowances, cost of goods sold, and an editable expense list. Net profit feeds income; the app estimates 15.3% self-employment tax on 92.35% of net profit and deducts half above the line.
- **Other income, deductions, and credits.** Interest income, standard vs. itemized deductions (SALT capped at $10,000), and the $2,200 Child Tax Credit per qualifying child under 17.
- **Review and results.** A review screen with edit links, a full results summary, print/PDF, and a clearly labeled simulated e-file.

## Run locally

Open `index.html` in a browser. No build step or server required.

## Scope and limitations

- 2025 federal brackets, standard deduction, Child Tax Credit, and a simplified self-employment tax estimate only. No state tax, credit phaseouts, other credits, or business loss limits.
- Demonstration only: no return is transmitted to the IRS, and no data is collected or stored.
- Not tax advice.