# Coffee Rewards: Excel Version (Power Query, XLOOKUP, COUNTIFS, PivotTable)

The same offer analysis rebuilt in Microsoft Excel, so the report can be
refreshed with one click instead of rerunning code.

![Excel dashboard](excel_dashboard.png)

## What is in the workbook

`Coffee_Rewards_Excel_Dashboard.xlsx` has five sheets:

| Sheet | What it holds |
| --- | --- |
| offers | 10 offers, cleaned with Power Query |
| customers | 17,000 customers, cleaned with Power Query |
| events | 306,534 events, cleaned with Power Query, plus an XLOOKUP column for offer type |
| summary | Received, completed and completion rate per offer type (COUNTIFS), with data bars |
| funnel | PivotTable of the offer funnel, a slicer on offer type, and the completion-rate chart |

## Steps

1. **Load and clean with Power Query** (the steps are saved in the workbook and rerun on Data > Refresh All)
   - offers: removed the `[`, `]` and `'` characters from `channels`, so `['web', 'email']` becomes `web, email`.
   - customers: replaced the placeholder age `118` with null (missing).
   - events: split the `value` text into three typed columns, then removed `value`:
     - `offer_id` (text) from `{'offer id': '...'}` and `{'offer_id': '...', 'reward': 2}`
     - `amount` (decimal) from `{'amount': 0.83}`
     - `reward` (whole number) from `'reward': 2}`, cutting at the closing brace. This is the
       same field where the original SQLite substring logic produced `5}` (see `dbt/README.md`).
2. **XLOOKUP**: added `offer_type` to every event by looking up `offer_id` in the offers table.
3. **COUNTIFS**: counted received and completed offers per type on the summary sheet and
   divided them to get the completion rate.
4. **PivotTable and slicer**: offer type by event (received, viewed, completed), with a slicer
   to filter by offer type.
5. **Chart and conditional formatting**: a column chart of completion rate with data labels,
   and data bars on the rate column.

## Checks

- events loaded in full: 306,534 rows (row 306,535 with the header). Every offer event has an
  offer ID, every completed offer has a reward, and every transaction has an amount.
- The COUNTIFS numbers match the PivotTable exactly, for example 76,277 offers received in both
  (30,499 BOGO + 30,543 discount + 15,235 informational).

## Results

| Offer type | Received | Completed | Completion rate |
| --- | ---: | ---: | ---: |
| BOGO | 30,499 | 15,669 | 51.4% |
| Discount | 30,543 | 17,910 | 58.6% |
| Informational | 15,235 | 0 | 0% (no completion event by design) |

Discount offers complete about 7 points more often than BOGO, the same conclusion as the
SQL/Python version.

**Why the rates differ from the Python version (60.9% and 53.7%):** this workbook divides raw
completed events by raw received events. The Python notebook builds a cleaned offer funnel
first, so it counts differently. Both methods rank discount above BOGO.

## Notes and limits

- The chart reads from the COUNTIFS table on the summary sheet, so the slicer filters the
  PivotTable but not the chart.
- Power Query reads the CSVs from a fixed folder on the author's Mac. To refresh on another
  computer, put `customers.csv`, `events.csv` and `offers.csv` (from `dbt/seeds/`) in one folder
  and update each query's Source step to that folder.
- Built in Excel for Mac (Microsoft 365).
