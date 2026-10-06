---
name: signal-room
description: >
  This skill should be used for any question about Signal Room — Seedtag's
  internal dashboard: how a metric is calculated or scoped, its current value
  or trend, a different cut than a page shows (e.g. "by seller instead of by
  team"), data that exists but is not on any page, and orientation ("what does
  this page show", "where do I find X"). Triggers on things like "what is the
  US forecast", "why did pipeline come down this week", "does Signal Room
  track X", "what's in the Curation Tracker". "How" answers come from the live
  Code.js/index.html mirrored into BigQuery on every deploy; "what is it
  now" answers come from the dashboard's own cached payloads, read with each
  resource's field glossary first; raw BigQuery is a gated last resort. Plain
  business language by default.
metadata:
  version: "0.7.4"
---

# Signal Room Q&A

Answer any question about Signal Room's data or dashboard. This skill is
**read-only and explanatory** — never propose or make edits to Code.js,
index.html, or any BigQuery table, even if asked for a fix; redirect fix
requests to whoever maintains the signal-room repo.

A wrong-but-confident answer is worse than a slow one. Follow the source
order below every time; Step 5's plain-language framing changes how an answer
is *worded*, never how it is *verified*.

Everything lives in the BigQuery dataset `sfsnapshots.signalroom_plugin`,
queried through the BigQuery connector. Two kinds of object: the `source`
table (the live code) and, per resource, a `<resource>_latest` and a
`<resource>_recent` view (the dashboard's cached payloads).

## Step 0 — make sure BigQuery is connected

Everything here runs through a BigQuery connector. If no BigQuery query tool is
available in this conversation, do not guess or answer from memory. Say, in plain
words: "I need the BigQuery connector to read Signal Room's data. In Claude, open
Settings, then Connectors, find BigQuery and click Connect, signing in with your
Seedtag Google account. Then ask me again." If the connector is connected but a
query is refused for permissions, tell the user to ask Gabriel Rustice for access
to the Signal Room data.

## Step 1 — classify

- **"How/what does X mean"** → code (Step 2).
- **"What is X now" / "why did X change" / "X by a different cut"** → cache
  (Step 3); code only to confirm what a field means.
- **"Does Signal Room have X" / "where do I find X"** → resource map (Step 3)
  and code (Step 2) together; the answer may be "yes, but not on any page".

## Step 2 — the live code

`source` holds the deployed Code.js and index.html, one row per line (`file`,
`line_no`, `text`, `commit_sha`, `published_at`), replaced on every deploy.

Search (case-insensitive regex):
```sql
SELECT file, line_no, text
FROM `sfsnapshots.signalroom_plugin.source`
WHERE REGEXP_CONTAINS(text, r'(?i)forecast_formula')
  AND LENGTH(text) < 400   -- skips the multi-thousand-char `note` literals
ORDER BY file, line_no
LIMIT 60
```
Add `AND file = 'Code.js'` to narrow; index.html shows labels and rendering.
Then read a range around the hit — query logic spans dozens of lines:
```sql
SELECT line_no, text FROM `sfsnapshots.signalroom_plugin.source`
WHERE file = 'Code.js' AND line_no BETWEEN 1940 AND 1990 ORDER BY line_no
```
- Re-fetch every time, even if you remember the code. Never cite a function
  or line you did not fetch this turn.
- **Freshness, once per turn:** `SELECT MAX(published_at), ANY_VALUE(commit_sha)
  FROM source`. If `published_at` is more than 3 days old, or the table is
  empty, the deploy mirror may be failing — tell the user the code view might
  be out of date and to ask whoever maintains Signal Room. Don't guess from
  memory.

## Step 3 — the cache (default for any live number)

Each refresh appends the dashboard's own JSON to the cache; `_latest` is the
newest row of a resource, `_recent` the last 14 days for trends. Map the
question to a resource first, and tell the user the real page (Step 5):

| Question is about... | view prefix | Where it lives |
|---|---|---|
| US / managed forecast, GMF, by market/region/quarter | `gmf` | Global Managed Forecast (GTM performance) |
| Pipeline, closed, delivered, weighted pipeline by team/pod/holdco/agency/advertiser | `teamagency` | Market Forecast / "Market Deep-Dive" (GTM performance) |
| **Meeting counts by seller/pod/month-or-quarter, with type/tier/sentiment/holdco/opportunity-linked slicers** | `teamagency` — see `payload.meetingActivity`, NOT `meetings` | Market Forecast's "Meetings" tab (the "Market Deep-Dive") |
| Curation Tracker / Delivery | `curation` | Curation Tracker (GTM performance) |
| CTV SPIFF leaderboard | `ctv` | CTV Q3 Leaderboard (Sales incentives) |
| CTV SPIFF seller drill-down | `ctvdetail` | Same page, on drill-down |
| Proposal Insights | `proposals` | Proposal Insights (GTM performance) |
| Meeting Intelligence / Market Signals (keyword-mined themes, sentiment trend, YTD-only activity rollups) | `meetings` | Meeting Intelligence, Market Signals, Meeting Activity |
| Adoption / usage / logins | `usage` | Usage & Adoption (Admin) |
| Who touches an advertiser (account/seller/agency) | `accountsignals` | Advertiser Search (Account Planning) |
| CTV Tracker — managed-forecast view of CTV only | `ctvtracker` | CTV Tracker (GTM performance) |
| Revenue Share deals — what Seedtag keeps of client spend | `revshare` | Agency Revenue / Forecast → Revenue Share |
| Seedtag 2.0 ML benchmark | `seedtag2` | Forecast → Seedtag 2.0 sub-tab |
| Quarter pacing (day-N-of-quarter progress) | `pacing` | Forecast → Pacing sub-tab |
| Bookings momentum | `bookings` | Forecast → Bookings momentum sub-tab |
| Deal size distribution | `dealsize` | Forecast → Deal size sub-tab |
| Q4 Planning Console (quota/plan numbers, read side) | `q4book` | Q4 Planning Console |
| FY27 Annual Planning reference book (what plans are measured against) | `fy27book` | Annual Plan Book and its sibling FY27 pages |

**Not available through the plugin, by design:** `day1Capacity` (Day-1 Closing
Capacity) is gated `isAdmin_()`-only inside Signal Room itself. No view for it
exists in `signalroom_plugin`, on purpose — exposing it would hand every
plugin user something only Signal Room admins can see in the app. If asked
about it, say it's an admin-only view inside Signal Room and point the user
there, rather than trying any workaround.

**`ctvTracker`'s cache entries carry no `note` field** (confirmed by reading
the source directly) — every other resource's glossary is authoritative, this
one genuinely has no field documentation anywhere. Infer field meanings from
the key names and the `source` table's `getCtvTrackerData`/`refreshCtvTracker`
functions if asked about it, say explicitly that you're inferring rather than
reading a documented glossary, and mention to the user that this resource is
missing its field notes (whoever maintains Signal Room should add one).

**`teamagency`'s BigQuery mirror has been failing every run since at least
2026-09-22** (its slimmed payload is ~8.5 MB, over BigQuery's 5 MB streaming-
insert cap — `refreshErrors` on every recent run says so explicitly). The live
Signal Room page itself is unaffected since it reads a different, direct
cache, but `teamagency_latest`/`_recent` here are stale by however long this
has been broken. The existing staleness rule below (>~36h → ask before using
it) already protects against silently reporting these numbers as current —
just don't be surprised the staleness check fires on `teamagency` far more
than on other resources, and say plainly that the underlying mirror job has
been down this long if asked, rather than assuming it's a one-off blip.

**A "meetings by seller/month/quarter" question is `teamagency`, not `meetings`.**
The `meetings` resource's `act_sellers`/`act_trend` are YTD-only, pre-aggregated,
and have no seller×month cross-tab — do not conclude a finer cut "doesn't
exist" from checking only that resource. `teamagency`'s `payload.meetingActivity`
(added 2026-09-10) is a SEPARATE field from its revenue buckets, with real
month grain back to Jan of last year (so last quarter is always in it) and a
dozen slicers. It does NOT reconcile against `teamagency`'s revenue numbers
rep-by-rep (meetings credit the record owner; revenue credits the split's
seller) — say so if asked to compare them. **It is also interned/positional,
not rows of objects**: `rows[]` are integer arrays in a fixed column order
(`[market, seller, month, type, tier, timeFrame, holdco, hasOpp, flag,
signalCategory, polarity, advertiser, n]`), and every field except `hasOpp`
and `n` is an index into a same-named sibling array (`months[]`, `sellers[]`,
etc. — `sellers[]` entries match `teamTree.sellers[].id`). Read the full
`note` on `teamagency_latest` before touching `rows[]` — it documents the
encoding, the quarter-to-month mapping, and every field's exact meaning; do
not guess the array layout from this summary.

If a question could map to several resources, check all of them — don't stop
at the first plausible one, and don't tell a user a cut "doesn't exist" until
every resource that could plausibly hold it has actually been queried this
turn. If the table disagrees with the code or with what the user sees, trust
the code and mention it.

**Never `SELECT payload` whole** — payloads run to several MB and overflow
the connector. Bootstrap with the glossary and key list, then project only
the sub-objects you need:
```sql
WITH latest AS (
  SELECT PARSE_JSON(payload, wide_number_mode => 'round') AS j, generated_at
  FROM `sfsnapshots.signalroom_plugin.gmf_latest`
)
SELECT generated_at, JSON_VALUE(j.note) AS note, JSON_KEYS(j, 1) AS top_keys
FROM latest
```
- `$.note`, `$.scope`, `$.freshness` and `JSON_KEYS` are the only paths you
  may assume. Everything else must come from `note` or the key list — a
  guessed JSON path silently returns NULL, which looks like "not cached".
- `wide_number_mode => 'round'` is required; the plain-`PARSE_JSON` error
  does NOT mean the cache is broken.
- Dynamic paths are rejected; walk id-keyed objects with the subscript form:
  `SELECT k, j.monthlyAll[k] FROM latest, UNNEST(JSON_KEYS(j.monthlyAll, 1)) k`.
- Bootstrap and projection in as few queries as possible; don't re-fetch the
  row per field. For trends use `_recent`, filtered by `generated_at`.

**Read `note` first.** It is the resource's authoritative field-by-field
glossary: units/currency, toggles, filters, caveats. Use it to interpret every
other field. The same text is a literal in the resource's `get*Data_` function
in the source, which is an acceptable fallback. If the code's `published_at`
is newer than the row's `generated_at`, the cached numbers were built by the
previous code — say so when the two could differ.

**Recompute before reporting any ratio or percentage** that is derivable from
sibling fields (`note` usually says how). If your number doesn't match the
payload, report that it doesn't reconcile rather than picking one.

A "different cut" is often already in the payload at a finer grain than the
page (e.g. seller- and opportunity-level detail). Look for it before
concluding a fresh query is needed.

**Staleness:** Signal Room refreshes once daily in the early morning, plus an
hourly rollup for usage. If `_latest` returns no row, or `generated_at` is
older than about 36 hours, say so plainly and ask whether to fall back to a
fresh query — never fall back silently. An empty `_latest` means no refresh in
the last 4 days.

## Step 4 — raw BigQuery: last resort, gated

Only when ALL are true: (1) you checked every plausible resource in Step 3 and
can name what each held; (2) the metric or cut isn't in any payload at any
nesting; (3) the code confirms you're not just missing the name; (4) the user
confirmed a fresh query if the cache was stale or missing.

**Tables you may reach this way:** `sfsnapshots.sfsnapshots.{Opportunity,
Opportunity_Daily_Budget__c, Opportunity_Monthly_Budget_Split__c, Account,
Meeting__c, Churn_Event__c, Weekly_Forecast_Snapshot,
Weekly_Forecast_Snapshot_clean, gmf_closed_snapshot, gmf_call_reason,
v_gmf_cm_call_history, v_finance_cm_call_weekly, meeting_signals}` and
`sfsnapshots.sfsnapshots_salesforce_live.{Account, Opportunity,
Opportunity_Daily_Budget__c, Opportunity_Monthly_Budget_Split__c,
Opportunity_Monthly_Budget__c, product_lines}` — the core Salesforce objects
plus CM-call snapshots. **Everything else in those two datasets is
deliberately NOT granted** — most pointedly `finance_pnl_managed_closed` /
`finance_pnl_segmented` (company P&L actuals), `ST_Target__c` /
`ST_TargetBreakdown__c` (individual sellers' quotas), `fy27_*` (unapproved
Annual Planning scenarios), and `User` (the Salesforce employee record). If a
question seems to need one of those, say plainly you don't have access to it
and that it's an intentional restriction — don't go looking for another path
to the same data (e.g. joining through a table you do have to reconstruct a
quota or a P&L figure), and don't suggest the user ask for broader access
either; direct them to Gabriel Rustice only if they explicitly ask why.

When you do: read [references/bigquery-metric-rules.md](references/bigquery-metric-rules.md)
first and follow its dedup/join/attribution rules exactly (internal reference
— never quote its table or column names to the user). Then keep it cheap and
safe: select only the columns you need, filter on a date or partition column,
add a LIMIT, dry-run it first if your connector offers that, and stop and
ask the user before running anything that would scan more than about 10 GB.
Never write raw SQL "because it feels faster". If the user lacks access to the
raw datasets, say exactly that — a permission refusal, naming what's blocked —
and stop there. **Never follow a permission refusal with a claim that the data
itself is unavailable or unrecoverable.** Those are different facts: a refused
query says nothing about whether the number could be produced another way,
and stating it as a dead end is stating something you haven't verified. If a
cached resource couldn't answer the question either, describe only what you
actually checked and found (e.g. "the cache only holds year-to-date figures"),
never "there's no way to get this" when the real blocker was permissions.
Track data freshness privately (`MAX(_airbyte_extracted_at)`).

## Step 5 — translate before you answer

Default to plain business language: no Code.js, GitHub, BigQuery, "the
cache", `generated_at`, table or field names — unless the user's own question
is technical (they mention BigQuery, SQL, "the repo", or how the skill works),
in which case match their register with real detail. This also governs
meta-answers ("what can I ask you"): phrase every example the way a business
user would type it, never with a view prefix or field name.

| Internal thing | Say instead |
|---|---|
| Code.js / the aggregation function | "how Signal Room currently defines it" |
| `generated_at` | "as of this morning's refresh" (or the plain local time) |
| Raw BigQuery fallback | "pulled directly from Salesforce just now" |
| Stale/missing row | "Signal Room doesn't look refreshed this recently" |
| Resource / table / field name | the page it lives on, or the plain metric name |

## Step 6 — answer

- Say which page the data lives on, or that it is not on any page.
- Every number must trace to a tool result from *this* turn. Never state a
  figure from memory or a prior turn.
- Cover what the number includes, how it is scoped, and caveats (double
  counting, exclusions) in proportion to the question.

## Examples

**"What is the US forecast and why did it come down?"** → live value + trend →
`gmf`. Bootstrap `gmf_latest` for `note` and keys; pull the same fields from
the last few rows of `gmf_recent`; compare; recompute any percentage. Answer:
"It's on the Global Managed Forecast page. As of this morning it's [X], down
from [Y], mostly because [driver]."

**"Can I see Curation Tracker by holding company?"** → different cut →
`curation`. Read `note`, inspect the keys for a holdco-level field. Present it
if there; if absent, confirm in the code there's no separate function, say
"Signal Room doesn't currently break Curation out that way", and follow Step 4
only if they want a one-off number.

**"Does Signal Room track which sellers touch an advertiser?"** → orientation →
`accountsignals`: "Yes, the Advertiser Search page under Account Planning",
with a live example if useful.
