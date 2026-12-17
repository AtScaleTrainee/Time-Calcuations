# Time calculations without exploding the model

A training demo for AtScale: how to give a report TY, LY, WoW and MoM for Yesterday, WTD, a
rolling 7 days, the last full week and MTD, across several measures, **without one calculated
measure per measure-and-period pair**.

The model is the public AtScale Internet Sales tutorial (AdventureWorks), from
[semanticdatalayer/sml-models-tutorials-internet-sales](https://github.com/semanticdatalayer/sml-models-tutorials-internet-sales).
The only change is in `dimensions/Date Dimension.yml`, which gains two calculation groups:
**Time Window** and **Time Comparison**.

## The idea

| Approach | Objects | Cost of a 4th measure |
|---|---|---|
| One calculated measure per cell (3 measures × 5 windows × 8 comparisons) | 120 | +40 |
| Two calculation groups | 3 measures + 5 window members + 8 comparison members = 16 | +0 |

A calculation group's members are dimension members whose MDX refers to
`[Measures].currentMember`, not to a named measure. The BI tool crosses measures × windows ×
comparisons at query time, so the model holds M + W + C objects and the report still gets every
cell.

The model already shows the alternative. Its `calculations/` folder has 14 time calcs (Prior
Period, Prior Year, Growth, Growth %, YTD, 30-period moving average and Next Period) copied for
just two measures, each tied to one hierarchy.

## The two groups

All expressions shift `CurrentMember` on `[Date Dimension].[Date Week Hierarchy]` (Year > Week >
Day, Sunday-start weeks), except MTD and the MoM pair, which read `[Date Month Hierarchy]`.

**Time Window** (`precedence: 10`)

| Member | Expression (abridged) |
|---|---|
| Selected Day | `template: Current` |
| WTD | `Aggregate(DatesWTD(<week hier>.CurrentMember), [Measures].currentMember)` |
| Rolling 7 Days | `Aggregate(<week hier>.CurrentMember.Lag(6) : <week hier>.CurrentMember, …)` |
| Last Full Week | `Aggregate(Descendants(Ancestor(<day>, [Week]).PrevMember, [Day]), …)` |
| MTD | `Aggregate(DatesMTD(<month hier>.CurrentMember), …)` |

**Time Comparison** (`precedence: 20`)

| Member | Expression (abridged) |
|---|---|
| TY | `template: Current` |
| LY | `(ParallelPeriod([Year Week Hierarchy], 1, <week hier>.CurrentMember), [Measures].currentMember)` |
| vs LY, vs LY Pct | TY − LY, and (TY − LY) / LY, NULL when LY is empty or 0 |
| Prior Week, vs Prior Week Pct | `ParallelPeriod([Week], 1, …)`: the same weekday last week |
| Prior Month, vs Prior Month Pct | `ParallelPeriod([Month], 1, …)` on the month hierarchy |

One `Prior Week` member gives WoW for every window: under WTD it is last week's WTD for the
same days.

## The report

Rows: Time Window. Columns: the measures (Sales Amount, Order Quantity, Average Sales per Order),
each with TY, LY, vs LY Pct and vs Prior Week Pct. Filter: the anchor day ("yesterday").

```sql
SELECT "Order Day", "Order Time Window", "Order Time Comparison",
       "Sales Amount", "Order Quantity", "Average Sales per Order"
FROM "atscale_catalogs"."<schema>"."internet_sales"
WHERE "Order Day" = '<anchor day, as stored>'
  AND "Order Time Comparison" IN ('TY', 'LY', 'vs LY Pct', 'vs Prior Week Pct')
GROUP BY "Order Day", "Order Time Window", "Order Time Comparison"
```

The calc-group column names after role-playing (`Order Time Window`, `Order Time Comparison`) are
a guess. Use the names the deployed model shows. A calc-group query needs at least one base
measure and a level of the hierarchy the members shift. Without the level, the members resolve
against `[All]` and return wrong numbers with no error.

## Acceptance tests

Anchor: **Wednesday 2008-06-25**. Expected values were computed with plain SQL day windows over
the deployed tutorial model (Gregorian days, Sunday-start weeks, LY = 364 days back).

| # | Cell | Expected |
|---|---|---|
| T1 | Selected Day × TY × Sales Amount | 119,275.85 |
| T2 | Selected Day × LY × Sales Amount | 37,512.89 (Wed 2007-06-27; the same-date value 25,288.38 is wrong) |
| T3 | WTD × TY / LY × Sales Amount | 412,008.83 / 102,074.46 |
| T4 | WTD × Prior Week × Sales Amount | 366,530.86 |
| T5 | Rolling 7 Days × TY × Order Quantity / Average Sales per Order | 2,098 / **355.43** |
| T6 | Rolling 7 Days × LY × Average Sales per Order | 1,686.78 |
| T7 | Last Full Week × TY / LY / Prior Week × Sales Amount | 700,205.63 / 178,980.10 / 713,949.62 |
| T8 | MTD × TY / Prior Month × Sales Amount (Day from the month hierarchy) | 2,504,608.82 / 2,458,040.39 |
| T9 | Day filtered through a relative-date attribute, Comparison = LY | not NULL |

**T5 decides whether the design holds.** The Average is the ratio calc `Sales Amount / Order
Quantity`. Over a window it must be Σ sales ÷ Σ units = 355.43. If it is the sum of the seven
daily ratios (2,479.74) or their mean (354.25), the ratio is being aggregated cell by cell. The
fix is the evaluation order, or an aggregation function on the calc.

## Not yet verified

These need a deployed model to test:

- **Precedence direction.** Whether 20 (Comparison) evaluates outside 10 (Window), so that LY of
  WTD is last year's WTD.
- **Last Full Week.** AtScale rejects some nested dynamic expressions, and
  `Ancestor(...).PrevMember` may be one.
- **ParallelPeriod on the Gregorian week hierarchy.** It aligns by position (week of year, day of
  week) with no `parallel_periods` keys. That's right for mid-year dates. It's wrong in week 1:
  weeks split at 1 January, so week 1 of 2007 has 6 days and week 1 of 2008 has 5. Production
  should use a 4-4-5 or ISO hierarchy with `parallel_periods` keys, like `Retail 445` and
  `Custom PP445` in this model.
- **Role-playing.** The expressions use the base `[Date Dimension]` name, as the model's own
  custom calculation group does. They should apply to the Order and Ship roles.
- **Relative-date filter (T9).** Whether a filter on an "Is Yesterday" attribute also removes
  the LY days the members need.

## Pitfalls to talk through

- **Average = ratio of sums.** Never average daily averages. The YoY of the Average is
  ratio ÷ ratio − 1 (−78.9% for the rolling 7 days), not Sales % minus Units %.
- **Which LY?** Same date and same weekday give different answers: +371.7% against +218.0% for
  the same "yesterday". Decide once, in the model.
- **Static or rolling?** Static is calendar-bound (WTD from Sunday, last full week). Rolling is
  the trailing N days ending at the anchor.
- **Anchor.** Decide between calendar yesterday and the last loaded day, and which time zone.
  This data ends with a partial July 2008, so "max date" makes a misleading anchor.
- **Weeks.** Gregorian weeks split at 1 January: week 53 of 2007 has 2 days and week 1 of 2008
  has 5, so WoW on week 1 shows +67.6% from day count alone.
- **Partial months.** MTD against prior-MTD is +1.9%; full month against full month is +2.6%.

## Validate

```bash
sml-cli validate .
```

The current result is "Validation SUCCESSFUL". It has two warnings, both carried over from the
tutorial model: the SML version, and an obsolete `levels` property in a perspective.
