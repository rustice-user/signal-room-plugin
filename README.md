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
(`sfsnapshots.signalroom.source`), refreshed by the deploy pipeline on every
release — so it is always the code that is actually live.

**What is it now / why did it change / a different cut** is answered from
`sfsnapshots.signalroom.cache`, the same JSON the dashboard itself computed on
each refresh. Every cached resource carries its own field glossary (`note`),
read first as the authoritative definition. Raw queries against the underlying
Salesforce tables are an explicit, gated last resort.

This skill is **read-only and explanatory only**. It will not propose or make
changes to Signal Room's code, data, or BigQuery tables.

## Requirements

1. **The BigQuery connector** connected to your Claude (Google sign-in), with
   read access to the `signalroom` dataset in project `sfsnapshots` — and,
   only for the last-resort fallback, the `sfsnapshots` and
   `sfsnapshots_salesforce_live` datasets. If you get a permissions error,
   ping Gabriel Rustice for read access.
2. Nothing else. There are no bundled servers, tokens, or credentials in this
   plugin — version 0.6.0 removed the GitHub code server and its baked-in
   token entirely.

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
  signal-room repo, run by the deploy GitHub Action. Its only credential is
  the `GCP_SA_KEY` Actions secret (a service account with BigQuery Data Editor
  on `signalroom` and BigQuery Job User). Rotate it by replacing the secret;
  nothing needs to be redistributed.
- To ship a new plugin version: bump `version` in `.claude-plugin/plugin.json`
  and in `SKILL.md`'s metadata, re-zip (`zip -r signal-room.plugin . -x
  '*.DS_Store'`), and re-upload to the organization plugin catalog.
