---
id: disabled-model-leaves-deny-list
title: >-
  Disabling an internal dbt model took its table off the execute_query deny list,
  though dbt leaves the table in the warehouse — the loader must read the
  manifest's `disabled` section too
status: observed
layer: mcp-tool
scope: >-
  the raw-SQL deny list (safety.INTERNAL_ONLY_TABLES) that loaders/manifest.py
  fills from models tagged internal_only / privacy:tier_internal or carrying
  meta.expose_to_mcp = false; bites every dbt archive that sets `+enabled: false`
  on such a model and keeps its table (the HOPR and Celo archive convention).
  First instance: the 2026-12 Mixpanel archive, 77 models of which 9 internal
symptom: >-
  execute_query returns rows from an internal-only or privacy table it used to
  refuse; a table blocked as internal-only becomes queryable after the MCP
  restarts; models were archived or set to enabled false in dbt and their privacy
  protection disappeared; the deny list got smaller after a dbt change
last_verified: 2026-12-14
evidence:
  - >-
    src/cerebro_mcp/loaders/manifest.py _build_indexes_internal collected
    internal_only_names from data["nodes"] only; dbt moves a disabled model to
    data["disabled"] and never drops its table
  - >-
    src/cerebro_mcp/safety.py register_internal_only_tables only adds to
    INTERNAL_ONLY_TABLES, so a running pod keeps the old names and the gap opens at
    the first pod start after the manifest is republished (gh-pages, on every push
    to dbt-cerebro main)
  - >-
    verified 2026-12-14: the gh-pages manifest (generated 2026-12-11) keeps
    disabled models under `disabled` with their resolved tags and config.meta
    (e.g. contracts_hopr_Announcements_events). Moving the 77 Mixpanel-archive
    models to `disabled` in a copy of it gives 9 internal ones; the HEAD loader
    refused 0 of the 9 by name, the fixed loader refuses 9 of 9, and a
    non-internal table is still allowed
  - tests/test_manifest_loader.py::TestInternalOnlyFilter::test_disabled_internal_models_stay_on_raw_sql_deny_list
  - fix in tree, pending deploy (src/cerebro_mcp/loaders/manifest.py, _is_internal_only and the `disabled` loop)
---
## Symptom

A query on an internal-only or privacy-tagged table that `execute_query` used to
refuse ("is internal-only ... cannot be queried via execute_query") now returns
rows. It follows a dbt change that set `+enabled: false` on the model, usually an
archive, and an MCP pod restart. Nothing errors, and `search_models` still hides the
model, so everything looks protected.

## Root cause

The deny list is derived from manifest `nodes`. dbt moves a disabled model into
`disabled` and leaves its table in the warehouse; the archive convention relies on
that. The loader never read `disabled`, so the internal flag vanished with the node
while the allowlisted `dbt` database still held the table.
`register_internal_only_tables` only adds, which hides the gap until the next pod
start loads the new manifest.

## Forbidden action

Never derive a privacy control from active manifest nodes alone when the protected
object outlives the node. Never assume that `+enabled: false`, or deleting a model's
files, removes its table.

## Detection

After a dbt change that disables models, load the published manifest, list the
`disabled` models carrying an internal tag or `expose_to_mcp: false`, and run
`safety.validate_query("SELECT * FROM dbt.<name>")` for each: every one must be
refused. A model whose files were deleted is in neither section, so its table must
be dropped, or its name hardcoded in `INTERNAL_ONLY_TABLES`.

## Safe remediation

The loader applies the same `_is_internal_only` predicate to `disabled` nodes and
registers their names and aliases. When a dbt change deletes an internal model
outright, drop its table in the same change, or add its name to the hardcoded seed
set in `safety.py`.

## Enforcement

`tests/test_manifest_loader.py::TestInternalOnlyFilter::test_disabled_internal_models_stay_on_raw_sql_deny_list`
failed on the unfixed loader on 2026-12-14 and passes with the fix. The record stays
`observed` until the fix is deployed, then moves to `enforced`.
