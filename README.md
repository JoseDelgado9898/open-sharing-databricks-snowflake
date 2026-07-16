# Open Sharing: Databricks → Snowflake

A self-contained Databricks notebook that sets up **Delta Sharing (Open Sharing)** from a Databricks Unity Catalog table to Snowflake, using Snowflake's Iceberg REST catalog integration. No manual UI steps required for the Databricks side — provider, share, and recipient are all created programmatically.

## What it does

1. **Generates a demo dataset** — 100 fake user records via `Faker`, written to a Unity Catalog table.
2. **Enables Iceberg compatibility** on the table (`UPGRADE UNIFORM(ICEBERG_COMPAT_VERSION=2)`), which is required for Snowflake to read it through the Iceberg REST catalog.
3. **Creates the Delta Sharing objects** — idempotently:
   - `CREATE SHARE` with the demo table added `WITH HISTORY` (needed for CDC-style updates to replicate)
   - `CREATE RECIPIENT` (token-based, for the Snowflake side)
   - `GRANT SELECT` on the share to the recipient
4. **Builds the Snowflake `CREATE CATALOG INTEGRATION` statement** for you, including:
   - The correct Iceberg REST endpoint, derived from the recipient's activation link (not the workspace URL — these are different hosts)
   - A bare metastore UUID (no `aws:<region>:` prefix)
   - A one-time activation link to retrieve the bearer token
5. **Includes a live-update test** (Part II) — inserts and deletes rows so you can confirm changes propagate to Snowflake in near real time.

## Prerequisites

- A Databricks workspace with Unity Catalog and a Delta Sharing–enabled metastore.
- A Snowflake account with `ICEBERG_REST` catalog integration support (Snowflake Enterprise Edition or higher).
- Permission to create shares/recipients in Databricks and catalog integrations in Snowflake.

## Usage

1. Import the notebook into your Databricks workspace.
2. Set the widgets at the top:
   - `Catalog` / `Schema` — where the demo table gets created
   - `ShareName` / `RecipientName` — names for the Delta Sharing objects (defaults provided)
3. Run **Part I** top to bottom. The last cell prints a ready-to-paste `CREATE CATALOG INTEGRATION` SQL block for Snowflake.
4. Open the printed **activation link** in a browser (it's a one-time, browser-only page — it can't be fetched by `requests` since it returns an HTML page rather than JSON) and copy the bearer token, or download the credential file directly.
5. Paste the bearer token into the `BEARER_TOKEN` placeholder and run the SQL in Snowflake.
6. Once the catalog integration exists in Snowflake, run **Part II** in Databricks to insert/delete rows and confirm they show up in Snowflake.

## Notes

- The recipient token is rotated automatically if the activation link has already been used (e.g. on a re-run) — no manual cleanup needed.
- The share, recipient, and table-share relationship are all idempotent, so the notebook is safe to re-run.
- `CATALOG_URI` is built from the recipient's activation link host rather than `spark.databricks.workspaceUrl`, since Delta Sharing endpoints live on the metastore's region/shard host, which can differ from the workspace's own subdomain.
