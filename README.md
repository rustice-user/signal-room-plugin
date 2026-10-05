# signal-room

A Claude plugin that lets you ask anything about Signal Room — Seedtag's
internal dashboard — in plain business language: how a metric is calculated,
what it is right now, why it changed, a different cut than the page shows,
and where to find things.

## What it does

Adds one skill, **`signal-room`**, for any question about Signal Room's data
or dashboard, e.g.:

- "How is the forecast calculated?" / "What does attainment % include?"
- "What is the US forecast?" / "Why did pipeline come down this week?"
- "Can I see GMF broken down by seller instead of by team?"
- "Does Signal Room track which sellers are touching an advertiser?"
- "What does this page show?" / "Where do I find X?"

**How something is calculated or labeled** is answered from a line-by-line
mirror of the deployed `Code.js` / `index.html` in BigQuery
(`sfsnapshots.signalroom_plugin.source`), refreshed by the deploy pipeline on every
release — so it is always the code that is actually live.

**What is it now / why did it change / a different cut** is answered from
the `sfsnapshots.signalroom_plugin` `*_latest` / `*_recent` views over the dashboard cache, the same JSON the dashboard itself computed on
each refresh. Every cached resource carries its own field glossary (`note`),
read first as the authoritative definition. Raw queries against the underlying
Salesforce tables are an explicit, gated last resort.

This skill is **read-only and explanatory only**. It will not propose or make
changes to Signal Room's code, data, or BigQuery tables.

## Requirements

1. **The BigQuery connector** connected to your Claude (Google sign-in), with
   read access to the `signalroom_plugin` dataset in project `sfsnapshots`
   and permission to run query jobs in that project. The last-resort fallback
   also needs the `sfsnapshots` and `sfsnapshots_salesforce_live` datasets;
   without them the skill simply says it can't run a fresh query. If you get a
   permissions error, ping Gabriel Rustice.
2. Nothing else. There are no bundled servers, tokens, or credentials in this
   plugin.

## Security and data handling (for IT review)

- **Contents:** two Markdown files and a manifest. No code, no executables,
  no MCP server, no network calls of its own, no secrets.
- **Data path:** the skill only issues read queries through the user's own
  BigQuery connector, so everything runs under the user's Google identity and
  is limited by, and logged against, their BigQuery permissions.
- **Read surface:** one dataset, `signalroom_plugin`. It holds a mirror of the
  deployed Signal Room source and views over the dashboard cache. The views
  are authorized views, so users need no access to the underlying
  `signalroom` dataset. Each cached resource has its own view, so access can
  be granted per resource (page) instead of for the whole dataset.
- **Write path:** only the deploy pipeline writes to it, using keyless
  Workload Identity Federation limited to this repo's main branch. There is no
  stored key. The service account can write only that dataset.
- **Cost:** `_latest` views prune to the last 4 days (about 0.65 GB per
  query, down from 3.25 GB); the skill requires a limit/filter/dry run and a
  user check before any raw query over about 10 GB. Consider a per-user daily
  query quota on the project as a backstop.
- **Freshness:** the skill reports when the code mirror is more than 3 days
  old or the cache is more than about 36 hours old.

## Contents

- `skills/signal-room/SKILL.md` — the workflow: code first for "how/where",
  cache first for "what/why/different cut" (reading each resource's own
  `note` field before interpreting any other field, and recomputing any
  derivable ratio/percentage before reporting it), raw BigQuery only as a
  gated last resort.
- `skills/signal-room/references/bigquery-metric-rules.md` — dedup/join/
  attribution conventions for the last-resort fallback.

## Maintaining it

- The source mirror is written by `harness/publish_source.py` in the
  signal-room repo, run by the deploy GitHub Action. Auth is Workload Identity
  Federation: repo variables `WIF_PROVIDER` and `WIF_SERVICE_ACCOUNT`, no
  secret. If the variable is unset the mirror step skips with a warning.
- To ship a new plugin version: bump `version` in `.claude-plugin/plugin.json`
  and in `SKILL.md`'s metadata, re-zip (`zip -r signal-room.plugin . -x
  '*.DS_Store' '.git/*'`), and re-upload to the organization plugin catalog.
