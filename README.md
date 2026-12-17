# Time calculations without exploding the model

A training demo for AtScale. It gives a report TY, LY, WoW and MoM for Yesterday, WTD, a
rolling 7 days, the last full week and MTD, across several measures, **without one calculated
measure per measure-and-period pair**.

The model is deliberately small, so nothing distracts from the calculation groups:

| Object | What it is |
|---|---|
| `datasets/factinternetsales` | AdventureWorks internet sales, one row per order line |
| `dimensions/Date Dimension` | **One** calendar, Retail 4-4-5 (Year > Quarter > Month > Week > Day), and the two calculation groups |
| `dimensions/Product Dimension` | Line > Category > Product, plus `List Price`, a metric at product grain (see *Facts at different grains*) |
| `metrics/` | `Sales Amount` and `Order Quantity` (both sums) |
| `calculations/` | `Average Selling Price` = Sales ÷ Units |
| `models/time_calcs` | Fact → Date at Day, fact → Product at Product Name |

Data: the `adventureworks` schema of `training_atscale` (see `connections/`). Orders run from
July 2005 to July 2008.

## Why one calendar

Every calculation-group member shifts `CurrentMember` on one hierarchy, so the report must use
that hierarchy's Day level. A 4-4-5 calendar holds Week *and* Month in one hierarchy. One
calendar therefore serves WTD, MTD, LY, WoW and MoM. Its weeks start on Sunday and never split at
1 January, and its years line up week for week: Wed 2008-06-25 is week 25, day 4, and so is
Wed 2007-06-27.

The original tutorial model had four calendars (Gregorian month, Gregorian week, Retail 445 and a
custom 445), each role-played for order and ship dates. It also had 14 time-relative calculated
measures, each copied for one measure on one calendar. That's the explosion this demo replaces.
The full tutorial model is at commit `59596bf` if you want to show it.

## The idea

| Approach | Objects | Cost of a 4th measure |
|---|---|---|
| One calculated measure per cell (3 measures × 5 windows × 8 comparisons) | 120 | +40 |
| Two calculation groups | 3 measures + 5 window members + 8 comparison members = **16** | +0 |

A calculation group's members are dimension members whose MDX refers to
`[Measures].currentMember`, not to a named measure. The BI tool crosses measures × windows ×
comparisons at query time, so the model holds M + W + C objects and the report still gets every
cell.

## The two groups

`H` = `[Date Dimension].[Retail 445]`. Full expressions are in `dimensions/Date Dimension.yml`.

**Time Window** (`precedence: 10`): which days to add up, anchored on the Day in the query.

| Member | Expression |
|---|---|
| Selected Day | `template: Current` |
| WTD | `Aggregate(PeriodsToDate(H.[Week], H.CurrentMember), [Measures].currentMember)` |
| Rolling 7 Days | `Aggregate(H.CurrentMember.Lag(6) : H.CurrentMember, …)` |
| Last Full Week | `Aggregate(Descendants(Ancestor(H.CurrentMember, H.[Week]).PrevMember, H.[Day]), …)` |
| MTD | `Aggregate(PeriodsToDate(H.[Month], H.CurrentMember), …)` |

**Time Comparison** (`precedence: 20`): which period to compare with.

| Member | Expression |
|---|---|
| TY | `template: Current` |
| LY, vs LY, vs LY Pct | `(ParallelPeriod(H.[Year], 1, H.CurrentMember), [Measures].currentMember)`, the difference, and the percent |
| Prior Week, vs Prior Week Pct | `ParallelPeriod(H.[Week], 1, …)`: the same weekday last week |
| Prior Month, vs Prior Month Pct | `ParallelPeriod(H.[Month], 1, …)`: the same day of the 4-4-5 month |

One `Prior Week` member gives WoW for every window. Under WTD it is last week's WTD for the same
days; under Rolling 7 Days it is the 7 days ending a week ago.

## The report

Rows: Time Window. Columns: Sales Amount, Order Quantity and Average Selling Price, each with TY,
LY, vs LY Pct and vs Prior Week Pct. Filter: the anchor day.

```sql
SELECT "Day", "Time Window", "Time Comparison",
       "Sales Amount", "Order Quantity", "Average Selling Price"
FROM "atscale_catalogs"."<schema>"."time_calcs"
WHERE "Day" = 'Wednesday, June 25 2008'
  AND "Time Comparison" IN ('TY', 'LY', 'vs LY Pct', 'vs Prior Week Pct')
GROUP BY "Day", "Time Window", "Time Comparison"
```

A calc-group query needs at least one base measure and the Day level in the query. Without the
level, the members resolve against `[All]` and return wrong numbers with no error. Check the
column names the deployed model shows.

## Acceptance tests

Anchor: **Wednesday 2008-06-25**. Expected values come from the warehouse tables, summed over the
4-4-5 dates each cell should cover. Where both exist, they match the deployed Internet Sales
model's numbers to the cent.

| # | Window × Comparison | Days | Sales | Units | Avg Selling Price |
|---|---|---|---:|---:|---:|
| T1 | Selected Day × TY | 2008-06-25 | 119,275.85 | 307 | 388.52 |
| T2 | Selected Day × LY | 2007-06-27 (not 06-25, the same date) | 37,512.89 | 17 | 2,206.64 |
| T3 | WTD × TY / LY | 06-22..25 / 2007-06-24..27 | 412,008.83 / 102,074.46 | 1,175 / 55 | 350.65 / 1,855.90 |
| T4 | WTD × Prior Week | 06-15..18 | 366,530.86 | 1,182 | 310.09 |
| T5 | Rolling 7 Days × TY | 06-19..25 | 745,683.60 | 2,098 | **355.43** |
| T6 | Rolling 7 Days × LY / Prior Week | 2007-06-21..27 / 06-12..18 | 170,364.51 / 701,151.35 | 101 / 2,073 | 1,686.78 / 338.23 |
| T7 | Last Full Week × TY / LY / Prior Week | 06-15..21 / 2007-06-17..23 / 06-08..14 | 700,205.63 / 178,980.10 / 713,949.62 | 2,105 / 110 / 2,086 | 332.64 / 1,627.09 / 342.26 |
| T8 | MTD × TY / LY / Prior Month | 06-01..25 / 2007-06-03..27 / 05-04..28 | 2,504,608.82 / 698,933.56 / 2,402,876.60 | 7,301 / 409 / 7,000 | 343.05 / 1,708.88 / 343.27 |
| T9 | Any cell with the Day chosen through a relative-date attribute, × LY | | not empty | | |

**T5 decides whether the design holds.** Over a window the Average must be Σ sales ÷ Σ units
(355.43). It must not be the sum of the seven daily ratios (2,479.74) or their mean (354.25). If
it is wrong, the ratio is being aggregated day by day: change the evaluation order, or give the
calc an aggregation function.

T8 is a good teaching cell. MTD is a 4-4-5 month, so LY MTD starts on 2007-06-03, not 06-01, and
the prior month is the 4-week May (05-04 to 05-31), lined up by day of month (day 25 = 05-28).

## Facts at different grains

`List Price` is defined on the Product level of the Product Dimension, so it sits at product
grain while sales sit at order-line grain. By Product Line both measures answer. By Day,
`List Price` is empty: the engine's `unrelated_dimensions_handling` decides, and the default is
empty. A plan fact at CLASS_STYLE_COLOR next to a sales fact at SKU works the same way. One Item
dimension holds both grains, each fact joins at its own level, and the coarser fact is empty (or
repeated, or an error) below its level.

## Not yet verified

These need a deployed model to test:

- **Precedence direction.** Whether 20 (Comparison) evaluates outside 10 (Window), so that LY of
  WTD is last year's WTD (T3).
- **Last Full Week.** AtScale rejects some nested dynamic expressions, and
  `Ancestor(...).PrevMember` may be one (T7).
- **53-week years.** `ParallelPeriod` lines up by position. 2006 is a 53-week year in this
  calendar, so LY of a date in 2006's week 53 has no partner in 2005. Production calendars handle that
  with `parallel_periods` keys on the levels (the table has `rpt_*_lykey` columns for this).
  2008 against 2007 is unaffected.
- **Relative-date filter (T9).** Whether filtering the Day through an attribute such as
  "Is Yesterday" also removes the LY days the members need.

## Pitfalls to talk through

- **Average = ratio of sums.** Never average daily averages. The YoY of the Average is
  ratio ÷ ratio − 1 (−78.9% for the rolling 7 days), not Sales % minus Units %.
- **Which LY?** Same date and same weekday give different answers: +371.7% against +218.0% for
  the same "yesterday". The calendar decides, once.
- **Static or rolling?** Static is calendar-bound (WTD from Sunday, last full week). Rolling is
  the trailing N days ending at the anchor.
- **Anchor.** Decide between calendar yesterday and the last loaded day, and which time zone.
  This data ends with a partial July 2008, so "max date" makes a misleading anchor.
- **Gregorian weeks.** They split at 1 January: week 53 of 2007 had 2 days and week 1 of 2008 had
  5, so WoW shows +67.6% from day count alone. That's why this model uses a 4-4-5 calendar.

## Validate

```bash
sml-cli validate .
```

The current result is "Validation SUCCESSFUL", with no warnings. Every dataset column exists in
`training_atscale.adventureworks`.
