# Deposit Calculator (Excel)

An Excel model that calculates how a bank deposit grows month by month with compound interest, and compares the final amount across different interest rates and terms.

![Deposit growth chart](images/chart.png)

## How it works

The interest is capitalized monthly, so the balance at the end of the term is:

```
Final amount = Deposit × (1 + Annual rate / 12) ^ Months
```

In Excel this is calculated with the `FV` function:

```
=FV(Annual rate / 12, Months, 0, -Deposit)
```

## Workbook structure

**Kalkulyator (Calculator)**
- Input cells (yellow): deposit amount, annual interest rate, term in months (1–36)
- Outputs: monthly rate, final amount, total interest earned, effective annual yield
- Month-by-month table: opening balance, interest for the month, closing balance, accumulated interest
- Line chart of the balance over time

**Müqayisə (Comparison)**
- Final amount for 4 interest rates (6%, 8%, 10%, 12%) × 4 terms (6, 12, 24, 36 months)
- Interest earned for each combination
- Line chart comparing the scenarios

Rates and terms in the comparison table can be changed, and every result updates automatically.

## Example

| Deposit | Annual rate | Term | Final amount | Interest earned |
|---|---|---|---|---|
| 5,000 AZN | 10% | 36 months | 6,740.91 AZN | 1,740.91 AZN |

With monthly capitalization, a 10% nominal annual rate gives an effective annual yield of about 10.47%.

## Key observations

- The longer the term, the bigger the effect of compounding: interest is earned on previously earned interest.
- At 12% for 36 months, interest earned (2,153.84 AZN) is more than double the 6% result (983.40 AZN), not just double, because of compounding.
- The effective annual yield is always higher than the nominal rate when interest is capitalized more than once a year.

## Tools

Microsoft Excel: `FV`, `IF`, cell references, data validation, conditional table logic, line charts.

## How to use

1. Download `Emanet_Kalkulyatoru.xlsx`.
2. Open the **Kalkulyator** sheet and enter your own values in the yellow cells.
3. See the comparison of rates and terms on the **Müqayisə** sheet.

## Author

Aysel Əmirova, Mathematics student, Baku State University
