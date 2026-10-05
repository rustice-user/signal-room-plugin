---
name: signal-room
description: >
  This skill should be used for any question about Signal Room — Seedtag's
  internal dashboard — not just "how is X calculated." Covers: how a metric
  is calculated or scoped, its current value or trend, a different
  cut/breakdown than a page shows (e.g. "by seller instead of by team"),
  data that exists but is not on any page, and orientation ("what does this
  page show", "where do I find X"). Triggers on things like "what is the US
  forecast", "why did pipeline come down this week", "can I see the forecast
  broken down by seller", "does Signal Room track X", "what's in the Curation
  Tracker". Grounds "how"/"where" answers in the live Code.js/index.html
  mirrored into BigQuery on every deploy; grounds "what is it now"/"why did it change"/"different cut"
  answers in the signalroom BigQuery cache, reading each resource's own
  field glossary first, not guessed field names; raw BigQuery is an
  explicit last resort. Plain business language by default — see Step 5.
metadata:
  version: "0.6.1"
---

# Signal Room Q&A

Answer any question about Signal Room's data or dashboard — not narrowly
"how is this metric calculated." That includes:
- How a metric is calculated or scoped.
- What its current value is, or why it changed.
- A different cut/breakdown than what a page shows (e.g. by seller instead of
  by team, by month instead of by quarter) — often answerable from the *same*
  cached payload, just a different field inside it than what's rendered.
- Data that exists in Signal Room's cache but isn't shown on any dashboard
  page (currently only `teamAgency` — see the resource table in Step 3).
- Orientation/confusion: "what does this page show," "where do I find X,"
  "does Signal Room have data on Y."

This skill is **read-only and explanatory only** — never propose or make
edits to Code.js, index.html, or any BigQuery table, even if asked for a fix.
Redirect fix requests to whoever maintains the signal-room repo.

**The rules below exist because a wrong-but-confident answer here is worse
than a slow one.** Follow the source-priority order every time; don't shortcut
it because a question "seems obvious" or a query "feels right" to write. This
applies fully regardless of Step 5's plain-language framing below — that step
changes how the answer is *worded*, never how it's *verified*.

## Step 1 — classify the question

Before touching any tool, decide what kind of question this is — it
determines where the answer comes from:
- **"How/what does X mean"** → code (Step 2).
- **"What is X right now" / "why did X change" / "show me X by [different
  cut]"** → cache first (Step 3), code only if you need to confirm what a
  field means.
- **"Does Signal Room track/have X" / "where do I find X"** → check the
  resource map (Step 3) and code (Step 2) together; the answer might be "yes,
  but not on any page" (see the table's "Where it lives" column).

## Step 2 — find it in the live code

The deployed `Code.js` and `index.html` are mirrored, one row per line, into
`sfsnapshots.signalroom.source` (`file`, `line_no`, `text`, `commit_sha`,
`published_at`) by the same deploy that ships them — the table is replaced on
every push to `main`, so whatever is in it is what's currently live, never a
stale copy. Query it through the BigQuery connector (the same one Step 3
uses); there is no separate code server to set up.

**Search** for a metric, function, label, or keyword — case-insensitive
regex, with a little context on either side so the hit is readable:
```sql
SELECT file, line_no, text
FROM `sfsnapshots.signalroom.source`
WHERE REGEXP_CONTAINS(text, r'(?i)forecast_formula')
  AND LENGTH(text) < 400   -- skips the multi-thousand-char `note` literals
ORDER BY file, line_no
LIMIT 60
```
Search `Code.js` for the query/aggregation function; search `index.html` for
how something is labeled/rendered, if the question is about a page. Add
`AND file = 'Code.js'` to narrow.

**Read a range** once you've found the right spot — a hit line is rarely
enough, query logic often spans dozens of lines:
```sql
SELECT line_no, text
FROM `sfsnapshots.signalroom.source`
WHERE file = 'Code.js' AND line_no BETWEEN 1940 AND 1990
ORDER BY line_no
```
Reassemble the lines in order before reading them as code. Always pull
`MAX(published_at), ANY_VALUE(commit_sha)` once per turn if freshness could
matter — if `published_at` is older than the last known deploy, say so.

- **Even if you recall Code.js content from earlier in this conversation (or
  it looks familiar from anything else), re-fetch it from the source table
  before answering.** Code changes over time; a remembered version is exactly
  the kind of stale answer this skill exists to prevent. Never cite a
  function or line you haven't actually fetched in this turn.
- If the table is empty or missing, the deploy's mirror step hasn't run yet
  (or failed) — say plainly that the live code isn't available right now
  and ask whoever maintains Signal Room; don't guess from memory.

## Step 3 — check the cache (default source for any live number)

Signal Room appends every refresh's payload to `sfsnapshots.signalroom.cache`
(`resource`, `generated_at`, `payload` — `payload` is the same JSON the
dashboard itself reads, not an independent computation). **This is the
default source for "what is X" / "why did it change" / "different cut"
questions — not a raw query against the Salesforce tables.**

First, map the question to a resource. "Where it lives" is what to actually
tell the user (Step 5) — name the real page and section, or say plainly it's
not on any page:

| Question is about... | resource | Where it lives in Signal Room |
|---|---|---|
| US / managed forecast, GMF, forecast by market/region/quarter | `gmf` | Global Managed Forecast page (GTM performance) |
| Pipeline, closed, delivered, weighted pipeline by team/pod/holdco/agency/advertiser | `teamAgency` | Not shown on any page — cache/API only |
| Curation Tracker / Curation Delivery | `curation` | Curation Tracker page (GTM performance) |
| CTV SPIFF leaderboard | `ctv` | CTV Q3 Leaderboard page (Sales incentives) |
| CTV SPIFF seller drill-down | `ctvDetail` | Same page as `ctv` — shown when drilling into a seller |
| Proposal Insights | `proposals` | Proposal Insights page (GTM performance) |
| Meeting Intelligence / Market Signals / Activity | `meetings` | Meeting Intelligence, Market Signals, or Meeting Activity pages (Meeting intelligence) |
| Adoption / usage / login activity | `usage` | Usage & Adoption page (Admin) |
| Who's touching an advertiser — account/seller/agency | `accountSignals` | Advertiser Search page (Account Planning) |

If a question could plausibly map to more than one resource, check all of
them — don't guess and stop at the first one you check. This table can go
stale as pages are added/moved — if something looks off (e.g. a resource
that says "not shown on any page" but the user says they see it somewhere),
trust Step 2 (the live code) over this table and mention the discrepancy so
it can get fixed here later.

Fetch it — **never `SELECT payload` whole.** Payloads run to several MB
(`curation` ~2 MB, `teamAgency` more) and overflow the connector's output.
Bootstrap with the glossary and the key list, then project only the
sub-objects you need:
```sql
WITH latest AS (
  SELECT PARSE_JSON(payload, wide_number_mode => 'round') AS j, generated_at
  FROM `sfsnapshots.signalroom.cache`
  WHERE resource = 'gmf'
  QUALIFY ROW_NUMBER() OVER (PARTITION BY resource ORDER BY generated_at DESC) = 1
)
SELECT generated_at, JSON_VALUE(j.note) AS note, JSON_KEYS(j, 1) AS top_keys
FROM latest
```
- `$.note`, `$.scope`, `$.freshness` and `JSON_KEYS(j, 1)` are the sanctioned
  bootstrap paths — every resource has them. Everything else you reference
  must come from `note` or from that key list, never guessed.
- `wide_number_mode => 'round'` is required: plain `PARSE_JSON` fails on
  these payloads ("cannot round-trip through string representation"). That
  error does NOT mean the cache is broken.
- Dynamic paths (`JSON_QUERY(j, CONCAT(...))`) are rejected by BigQuery; to
  walk an object keyed by ids use the subscript form with `JSON_KEYS`, e.g.
  `SELECT k, j.monthlyAll[k] FROM latest, UNNEST(JSON_KEYS(j.monthlyAll, 1)) k`.
- Each query that touches `payload` scans the whole table (≈3 GB billed).
  Do the bootstrap and the projection in as few queries as you can; don't
  re-fetch the row per field.

For trend/"why did it change," pull the last several rows for that resource
ordered by `generated_at` and compare fields across them, not just the latest.

**Read `payload.note` FIRST, before interpreting any other field.** Every
resource carries its own embedded field-by-field glossary in a `note` string
— units/currency, what each field means, which toggles/filters apply, known
caveats. This is the authoritative definition, not a guess from a field's
name: read `note` in full (via `JSON_VALUE(j.note)` as above) and use it to
interpret every other field you reference. The same `note` text is the
literal in the resource's `get*Data_` function in Code.js, so reading it
from the source table is an acceptable fallback — it's the live definition.
If the code's `published_at` is newer than the cache row's `generated_at`,
the cached numbers were built by the previous deploy's code; say so when
the two could differ. Only fall back to inferring a
field's meaning from its name if `note` is missing or doesn't cover that
field — and say so if you're doing that, since it's a guess, not a fact.
**Never write `JSON_EXTRACT`/`JSON_VALUE` with a guessed path** — a wrong
JSONPath silently returns NULL in BigQuery (no error), which looks exactly
like "this isn't cached" and will make you wrongly report data as missing.

**Before reporting any ratio or percentage, recompute it from the other raw
fields in the same payload and confirm it matches, if it's derivable at
all.** Many fields are just arithmetic on sibling fields (e.g. a `cwPct`-style
field computed from two other fields divided by a third) — `note` will
usually say so. Pull the raw inputs, do the division yourself, and check your
number against what the payload actually shows before stating it. If it
doesn't match, don't report either number as fact — say what you found and
that it doesn't reconcile, rather than picking one silently. This isn't
optional when a derivable field is involved — treat it the same as re-fetching
code: a step you always do, not one you do when it happens to occur to you.

A "different cut" question is often answerable from this same payload: the
cached JSON is frequently more granular than what's rendered on the page
(e.g. `teamAgency`'s payload includes seller- and opportunity-level detail).
Look for the finer-grained field before concluding you need a fresh query.

If the resource's row is missing entirely, or its `generated_at` looks stale
for how often that resource should refresh, **say so explicitly and ask the
user whether they want you to fall back to a fresh query** — don't silently
fall back on your own judgment. A missing/stale cache row is itself useful
information (it may mean the `pushSignalRoomCache_` hook in Code.js hasn't run yet
or is failing) — but say it in plain language (Step 5),
not as a pointer to that line.

Signal Room refreshes once daily, early morning, plus an hourly rollup for
usage/adoption data specifically. Use that as the plain-language basis for
freshness questions (Step 5) — no need to explain triggers or schedules.

## Step 4 — raw BigQuery is the LAST resort, gated

Only write a fresh query against the raw `sfsnapshots` project tables when
**all** of these are true:
1. You checked every resource from the Step 3 map that could plausibly
   contain this metric, and can name which ones and what you found in each.
2. The metric genuinely isn't in any of them, or a different cut of it, at
   any level of nesting in `payload`.
3. Code (Step 2) confirms this isn't something you're just missing the name
   of.
4. The user has confirmed they want a fresh query if the cache was
   stale/missing (see Step 3) — or the cache had no row for this resource at
   all and a fresh number is clearly what's being asked for.

**Never write this query "because it feels faster" or "because you already
know the pattern."** If you skip the checklist above, don't write raw SQL —
go back and finish checking the cache instead.

If you do reach this step: apply the exact conventions in
[references/bigquery-metric-rules.md](references/bigquery-metric-rules.md) —
read it first, don't guess at dedup/join/attribution rules. That file is
**internal reference only** — real table/column names from it should never
reach the user verbatim; translate through Step 5 first. Prefer a
separately-installed `sfsnapshots` skill's rules if present and more recent;
the bundled copy here is a fallback. Still privately track data freshness
(`MAX(_airbyte_extracted_at)`) for this path — Step 5 covers how to phrase it.

## Step 5 — translate before you answer

**Default to plain business language. Zero mention of Code.js, GitHub,
BigQuery, "the cache," `generated_at`, table names, or field names** — unless
the user's own question is technical (they mention BigQuery, SQL, "the repo,"
or similar). The verification work from Steps 1-4 still has to happen every
time; this step only changes what gets narrated out loud.

**This applies to meta-answers about the skill itself, not just data
answers.** A question like "what can I ask you," "what questions can this
handle," or "what does this skill do" is still an answer this skill
produces, so the same translation rule governs it. When listing or inventing
example questions to show the user — for orientation, onboarding, or "here's
what you can ask" — phrase every example the way a business user would
actually type it (a page name, a plain metric name, a plain business
question). Never use an internal resource key (`gmf`, `teamAgency`,
`curation`, `ctv`, `ctvDetail`, `proposals`, `meetings`, `usage`,
`accountSignals`) or an internal field name (`cwPct`, `generated_at`,
`payload`, `note`, and the like) inside an example question, even as an
aside or in parentheses. If you catch yourself about to write one of these
identifiers into a user-facing example, stop and translate it via the table
below first — the same way you would for a real data answer.

Translation glossary:

| Internal thing | Say instead |
|---|---|
| "Code.js" / the aggregation function | "how Signal Room currently defines it" |
| Cache row's `generated_at` | "as of this morning's refresh" (or the actual plain local time) |
| Raw BigQuery fallback (Step 4) | "pulled directly from Salesforce just now" |
| Stale/missing cache row | "Signal Room doesn't look like it's refreshed this recently" |
| A resource/table/field name | the page name it lives on, or the plain metric name |

If the user *does* ask a technical question — mentions BigQuery, SQL, table
names, "the repo," or asks how the skill itself works — drop the glossary and
answer with the real technical detail (function names, line numbers, table
names, timestamps) exactly as Steps 1-4 describe. Match their register; don't
volunteer jargon they didn't ask for, and don't withhold it once they have.

## Step 6 — answer

- Say which page the data lives on (or that it's cache-only, per Step 3's
  table), in plain language.
- Every number in your answer must trace back to a tool result from *this*
  turn. Never state a figure you didn't just fetch, and never reconstruct one
  from a prior turn's memory instead of re-querying — this is true regardless
  of how the answer gets worded.
- Cover: what the number includes, how it's scoped, and any caveats
  (double-counting risk, exclusions) — proportional to the question, and in
  plain language per Step 5. "What's this number" doesn't need a scoping
  essay; "why did it come down" does.

## Worked examples

**"What is the US forecast and why did it come down?"**
1. Classify: live value + trend → Step 3.
2. Map: "US forecast" → `gmf`, lives on the Global Managed Forecast page.
3. Query the last 5 rows for `resource='gmf'` ordered by `generated_at DESC`.
4. Parse each `payload`, read `note` first for what each field means, find
   the actual US/current-quarter fields (per `note`, not a guessed path),
   compare latest vs. prior. If the field involved is a derived percentage,
   recompute it from its raw inputs and confirm it matches before using it.
5. Answer in plain language: "It's on the Global Managed Forecast page. As of
   this morning's refresh it's [X], down from [Y] — the drop is mostly [which
   field/driver moved]." No mention of `gmf`, `payload`, BigQuery, or
   timestamps unless asked.

**"Can I see Curation Tracker broken down by holding company instead of by
advertiser?"**
1. Classify: different cut → Step 3.
2. Map: "Curation Tracker" → `curation` (Curation Tracker page, GTM
   performance).
3. Fetch the latest `curation` row, read `note` first, then inspect
   `payload`'s actual keys for a holdco-level field before assuming it
   doesn't exist.
4. If it's there: "Yes — here's Curation by holding company: [numbers]," in
   plain language, no mention of where it came from unless asked.
5. If genuinely absent: check Code.js (Step 2) to confirm there's no separate
   function producing that cut, then say plainly "Signal Room doesn't
   currently break Curation out by holding company" rather than silently
   writing new SQL — follow the Step 4 gate if the user wants a one-off
   number anyway.

**"Does Signal Room track which sellers are touching an advertiser?"**
1. Classify: orientation ("does it have X") → Steps 2+3 together.
2. Map: → `accountSignals` — Advertiser Search page (Account Planning).
3. Answer: "Yes — that's the Advertiser Search page under Account Planning,"
   and pull a live example if useful. (Note: this resource used to have no
   dedicated page; Advertiser Search shipped 2026-08-11. Steps 1-4's checklist
   is exactly what catches this kind of thing going stale — if this table
   ever disagrees with what Step 2 shows, trust the code.)
