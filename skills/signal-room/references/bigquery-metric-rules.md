# sfsnapshots BigQuery conventions (last-resort fallback for signal-room)

**Internal reference only.** This file names real BigQuery tables, columns,
and fields so a fallback query gets written correctly — none of that should
reach the user verbatim. Translate through the signal-room skill's Step 5
glossary before answering (e.g. a table/field name becomes the plain metric
name or the page it lives on, never the raw identifier).

Adapted from the team's `sfsnapshots` skill. Only needed for Step 4 (raw
BigQuery, last resort) of the signal-room skill — most questions should be
answered from Step 2 (code) or Step 3 (the `signalroom.cache` table) instead.
If a separately-installed `sfsnapshots` skill/plugin is present, prefer its
rules, since they're the actively-maintained canonical source.

Project `sfsnapshots` (EU location). Two datasets:
- `sfsnapshots.sfsnapshots_salesforce_live` — live, already-deduped mirror.
  **Default** for current-state reads of the splits, Opportunity, and all dims.
- `sfsnapshots.sfsnapshots` — historical daily snapshots. Holds the **five
  snapshot tables**; used for point-in-time / trend, and **always for
  targets** (which have no live table).

**The five snapshot tables**: `Opportunity`, `Opportunity_Monthly_Budget_Split__c`,
`Weekly_Forecast_Snapshot(_clean)`, `ST_Target__c`, `ST_TargetBreakdown__c`.
Everything else is a **dimension** and must be read from `_salesforce_live`.

Snapshot dedup: dedup by `Id`, order `_airbyte_extracted_at DESC`, keep `rn=1`.
`_airbyte_raw_id` is unique per physical row — never dedup on it. Prune
relative to the table's own `MAX(_airbyte_extracted_at)`, never `CURRENT_DATE()`.

## Canonical metrics

- **Forecast (weighted/probability-adjusted) = `Forecast_formula_EUR__c`**
  (formula-computed; matches Salesforce reporting). Do **not** use the raw
  `Forecast_EUR__c` — wrong totals. It's already probability-weighted; do not
  multiply by `Opportunity.Probability` (double-counts).
- **Raw/unweighted pipeline = `Budget_EUR__c`.**
- **Delivered = `Delivered_EUR__c`** (+ `_USD__c` / `_local__c` / per-currency).
- **Closed / Closed Won** default: `StageName = 'Closed Won'` (exact).
- Product-line join: `Opportunity_Monthly_Budget_Split__c.Product_Line__c =
  Opportunity.Id` — NOT `Opportunity__c` (different grain, the parent opp).
- Geo/operator entity: join `split.Market__c = Market__c.Id`, use
  `Market__c.Operator_Entity__c` — NOT `Country_Sold__c` / `Country_Served__c`
  for operator entity (e.g. `'United States - Miami'` maps to `ROLA`/LATAM,
  not US).
- Targets (`ST_Target__c` / `ST_TargetBreakdown__c`) only exist in the
  snapshot dataset, dedup by `Id`.
- **Do not sum `_Total` fields across splits** — those are opportunity totals,
  not split-level amounts. Sum the split-level field instead.
- **CTV**: use `Format__c LIKE '%CTV%'` on the product line for CTV
  revenue/demand cuts — NOT `Has_CTV__c` (a parent-Opportunity rollup that
  overstates CTV by ~28%). Exception: Signal Room's CTV SPIFF resources
  (`ctv`/`ctvDetail`) correctly use `Has_CTV__c` for SPIFF eligibility
  specifically — a different question (confirmed against real deals). Don't
  apply one field's rule to the other's purpose.

## Seller / team attribution (mandatory)

Attribute a budget split to a rep/team/pod by the split's own **`Seller__c`**,
NOT `Opportunity.OwnerId`. `Seller__c` is the rep credited for that split's
market cut; `OwnerId` is only the parent opportunity's owner — they diverge on
co-sold / cross-border deals. `Forecast_formula_*__c` is already the
split-level share — sum it directly, do not multiply by `Split_Percentage__c`.

## Signal Room–specific scoping (Managed / GMF / Market Forecast views)

- **"US" = `Market__c.Operator_Entity__c = 'US'`**, not `Country_Sold__c` /
  `Country_Served__c`.
- **Exclude Curation** from every view except the Curation Tracker:
  `Opportunity.RecordTypeId NOT IN (RecordType WHERE Name LIKE '%Curation%')`.
  Confirmed as of 2026-08-14 that GMF's own BigQuery views correctly apply
  this exclusion (a gap here was found and fixed that date).
- **Forecast / commit category = `Opportunity.Probability_Type__c`**
  (`Commit` / `Stretch` / `'Pipeline (default)'`) — NOT the standard
  `ForecastCategoryName`.

## Weekly forecast snapshot (for trend / "why did it change")

`Weekly_Forecast_Snapshot` / `_clean` (prefer `_clean`), grain: Snapshot_Date ×
Region × Market × Forecast_Month × Type. `Market` = operator entity (US, ES, …).
`Type` ∈ `LT Initial Forecast` (quarter baseline, set once at quarter start —
one per month per operator entity) or `Weekly Forecast Update` (the evolving
weekly call). To explain "why did the forecast move," compare the latest
`Weekly Forecast Update` against the `LT Initial Forecast` baseline (or against
a prior week's snapshot) for the same operator entity + forecast month — don't
just report today's number in isolation. Note: for GMF/Market Forecast
specifically, prefer comparing rows in `signalroom.cache` (Step 3) over this
table when both are available — the cache reflects exactly what Code.js
computed, this table is the raw source Code.js reads from.

## Data freshness

Report `MAX(_airbyte_extracted_at)` for any table a number depends on, and
flag when a joined dimension (e.g. `Market__c`) lags the fact table.

## Cost / performance

Live tables are already deduped and modest in size. Only the snapshot
dataset's Airbyte tables are huge (`Opportunity_Monthly_Budget_Split__c` ~3GB
/ 46M+ rows) — prune `DATE(_airbyte_extracted_at)` relative to the table's own
`MAX(...)` if querying it directly, and select only needed columns.
