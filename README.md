# Coffee Rewards - End-to-End Data Analytics Project

![dbt CI](https://github.com/Abhi-singhh/Coffee-Rewards-End-to-End-Data-Analytics-Project/actions/workflows/dbt-ci.yml/badge.svg)

An end-to-end analysis of a coffee loyalty rewards program: 17,000 customers,
306,000+ tracked events, and 10 promotional offers. The project covers the
full pipeline from raw data to business-ready insights, in three
implementations: SQL/Python/Tableau, dbt on BigQuery, and Excel.

## What's here

**SQL + Python + Tableau** (original)
- Coffee_rewards SQL.sql - core analysis queries: offer performance,
  customer segmentation by age and income, high-value customer ranking
- Coffee Rewards Python.ipynb - feature engineering and exploratory
  analysis in Pandas
- Coffee_Rewards.db - SQLite database backing the analysis
- Tableau dashboard: [link here]

**dbt + BigQuery** (dbt/)
- The same transformation logic rebuilt as a tested, documented dbt
  project running on Google BigQuery
- Details, including a real bug found and fixed during the migration,
  in the dbt section below
- Includes 6 passing dbt data quality tests

**Excel** (excel/)
- The offer analysis rebuilt as a refreshable Excel workbook: Power Query
  cleaning of all three files (306,534 events), XLOOKUP, COUNTIFS, a
  PivotTable with a slicer, and a completion-rate chart
- Details in the Excel section below

## Key findings

- Discount-type offers had the highest completion rate (60.9%) among the
  three offer types tested
- Top-spending customers accounted for a disproportionate share of total
  revenue, identified via a spend-ranked customer view
- Average transaction value varied meaningfully by age group, informing
  which segments respond best to which offer types

## Tech stack

SQL (SQLite, BigQuery), Python (Pandas), dbt, Tableau, Excel (Power Query,
XLOOKUP, COUNTIFS, PivotTables)

## Structure

Coffee_rewards SQL.sql, Coffee Rewards Python.ipynb, Coffee_Rewards.db,
and the Data/ folder hold the original SQL/Python/Tableau analysis.
The dbt/ folder holds the dbt on BigQuery rebuild.
The excel/ folder holds the Excel workbook and its dashboard image.

## dbt on BigQuery version (dbt/)

A dbt project rebuilding the transformation layer on BigQuery, replacing
the original ad hoc SQLite queries with tested, documented,
version-controlled data models.

**Pipeline**

Raw seeds (customers, events, offers in dbt/seeds/) feed into
stg_events.sql, which parses the raw JSON-like event log into clean
offer_id, amount, and reward columns. That feeds into
fct_customer_summary.sql, which produces one row per customer with total
spend, total rewards, and a spend rank.

**Notable fix**

The original SQLite version parsed the reward field using manual
substring offset math. For single-digit rewards this produced malformed
values like "5}" - SQLite's lenient CAST() silently truncated the
garbage and returned 5.0, masking the bug. BigQuery's stricter CAST()
rejected these rows outright, surfacing the issue. Fixed by rewriting
the parsing logic with REGEXP_EXTRACT, which is both more robust and
easier to read than the original offset math.

**Tests and CI**

Six dbt tests run across the staging and mart layers: not_null and
unique on primary keys, plus accepted_values on the event type column.
All currently passing. A GitHub Actions workflow
(.github/workflows/dbt-ci.yml) runs dbt debug, dbt seed, dbt run, and
dbt test on every push and pull request that changes dbt/.

**Stack**

dbt-core, dbt-bigquery, Google BigQuery (free tier), GitHub Actions

## Excel version (excel/)

The same offer analysis rebuilt in Microsoft Excel, so the report can be
refreshed with one click instead of rerunning code.

![Excel dashboard](excel/excel_dashboard.png)

**Sheets in Coffee_Rewards_Excel_Dashboard.xlsx**

| Sheet | What it holds |
| --- | --- |
| offers | 10 offers, cleaned with Power Query |
| customers | 17,000 customers, cleaned with Power Query |
| events | 306,534 events, cleaned with Power Query, plus an XLOOKUP column for offer type |
| summary | Received, completed and completion rate per offer type (COUNTIFS), with data bars |
| funnel | PivotTable of the offer funnel, a slicer on offer type, and the completion-rate chart |

**Steps**

1. Load and clean with Power Query (the steps are saved in the workbook and
   rerun on Data > Refresh All):
   - offers: removed the `[`, `]` and `'` characters from `channels`, so
     `['web', 'email']` becomes `web, email`
   - customers: replaced the placeholder age `118` with null (missing)
   - events: split the `value` text into three typed columns, `offer_id`,
     `amount` and `reward`, then removed `value`. The reward is cut at the
     closing brace, the same field where the original SQLite substring logic
     produced `5}` (see the dbt section above)
2. XLOOKUP: added `offer_type` to every event by looking up `offer_id` in
   the offers table
3. COUNTIFS: counted received and completed offers per type on the summary
   sheet and divided them to get the completion rate
4. PivotTable and slicer: offer type by event (received, viewed, completed),
   with a slicer to filter by offer type
5. Chart and conditional formatting: a column chart of completion rate with
   data labels, and data bars on the rate column

**Checks**

- events loaded in full: 306,534 rows. Every offer event has an offer ID,
  every completed offer has a reward, and every transaction has an amount.
- The COUNTIFS numbers match the PivotTable exactly, for example 76,277
  offers received in both (30,499 BOGO + 30,543 discount + 15,235
  informational).

**Results**

| Offer type | Received | Completed | Completion rate |
| --- | ---: | ---: | ---: |
| BOGO | 30,499 | 15,669 | 51.4% |
| Discount | 30,543 | 17,910 | 58.6% |
| Informational | 15,235 | 0 | 0% (no completion event by design) |

Discount offers complete about 7 points more often than BOGO, the same
conclusion as the SQL/Python version. The rates differ from the Python
version (60.9% and 53.7%) because this workbook divides raw completed events
by raw received events, while the notebook builds a cleaned offer funnel
first. Both methods rank discount above BOGO.

**Notes and limits**

- The chart reads from the COUNTIFS table on the summary sheet, so the
  slicer filters the PivotTable but not the chart.
- Power Query reads the CSVs from a fixed folder on the author's Mac. To
  refresh on another computer, put customers.csv, events.csv and offers.csv
  (from dbt/seeds/) in one folder and update each query's Source step.
- Built in Excel for Mac (Microsoft 365).
