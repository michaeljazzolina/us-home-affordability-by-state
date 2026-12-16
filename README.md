# How much house the median household can afford in every US state

This is the highest home price a household earning its state's median income can afford, at this week's mortgage rate and at the rate a year ago. One row per state, plus DC.

**Source and live version:** [How Much House the Median Household Can Afford in Every State](https://www.simplemoneyadvice.com/home-affordability-by-state) on Simple Money Advice, by Michael Azzolina, CPA. The page updates weekly. This copy is as of **2026-12-10**, with a 30-year fixed rate of 7.23% (Freddie Mac, week of 2026-12-10) compared with 6.22% a year earlier.

## Columns

| Column | Meaning |
| --- | --- |
| `state`, `abbr` | State name and postal code |
| `median_household_income` | Census ACS 2025 1-year, table B19013 |
| `property_tax_rate` | Effective rate: median real estate taxes paid ÷ median home value (ACS B25103, B25077) |
| `homeowners_insurance` | Average annual HO-3 premium, NAIC 2023, as published by the Insurance Information Institute |
| `max_price_now` | Highest affordable price at this week's rate |
| `max_price_year_ago` | The same at the rate a year ago, with income, tax and insurance held at today's levels |
| `change`, `change_pct` | Dollar and percent change between the two |
| `median_home_value` | Median value of owner-occupied homes as estimated by owners (ACS B25077), not sale prices |
| `gap_vs_median_home` | `max_price_now` minus `median_home_value` (negative means out of reach) |
| `income_needed_for_median_home` | Gross income whose payment on the median home fits the 28% rule at this week's rate |

## Method

The full housing payment (principal and interest on a 30-year fixed loan, property tax, insurance, and PMI at 0.5% of the loan a year) is capped at 28% of gross monthly income. It assumes 10% down and no other debt, so the 36% total-debt limit never applies. It leaves out HOA fees, closing costs, the down payment itself, differences within a state, and lender overlays. Results are rounded to the nearest dollar.

These are estimates for education only. They are not a loan approval or advice for anyone's situation.

## Using the data

You're welcome to use these figures with a link back to the [source page](https://www.simplemoneyadvice.com/home-affordability-by-state). Suggested citation:

> Azzolina, Michael. "How Much House the Median Household Can Afford in Every State." Simple Money Advice, data as of 2026-12-10. https://www.simplemoneyadvice.com/home-affordability-by-state

For your own numbers, try the [house affordability calculator](https://www.simplemoneyadvice.com/calculator-house-affordability).
