# Salesforce Record Type IDs Reference Table

## Table / task summary
Built a small Clay reference table from user-provided Salesforce record type labels and org-specific record type IDs. The final table contains seven records and text columns for object type, role, record type label, record type ID, and notes. Exact Salesforce IDs are intentionally omitted from this learnings file.

Plan: `plans/2026-05-15-salesforce-record-type-ids.md`

## What worked
- `ClayClient.create_table(...)` successfully created a new workbook and table.
- `PATCH /v3/tables/:tableId` with a `name` payload successfully renamed the table after creation.
- Reusing the default `New Column` text field by renaming it to the first planned column avoided one unnecessary extra user field.
- `POST /v3/tables/:tableId/records` via `ClayClient.create_records(...)` worked with direct scalar cell values.
- `GET /v3/tables/:tableId` plus `GET /v3/tables/:tableId/views/:viewId/records/ids` was enough to verify the final record count.

## What did not work
- Creating a text column with only `{"type": "text", "name": "Role"}` returned a 400 response: `Missing data type settings.`
- The successful payload included `typeSettings.dataTypeSettings.type = "text"`.
- The default `basic` table template created one blank starter record. It needed to be detected and deleted after inserting the requested rows.

## Mistakes made
- I initially trusted the older local `clay-api` skill example for simple text column creation even though the live Clay API now requires explicit data type settings.
- I did not account for the default starter row before inserting records, so the first record count check showed eight records instead of the requested seven.

## Recommendations for the next agent
- Update the `clay-api` skill text-column example to include:
  ```json
  {
    "type": "text",
    "name": "My Column",
    "typeSettings": {
      "dataTypeSettings": {
        "type": "text"
      }
    }
  }
  ```
- For static reference tables, rename the default `New Column` instead of creating a replacement field.
- After creating records in a new `basic` table, always check for and remove a fully blank starter record if the target table should contain only user-provided rows.
- Consider adding a small helper in `ClayClient` for `create_text_column(...)` so column creation stays consistent with live Clay requirements.

## Open questions
- Whether `template: "no_views"` also avoids the blank starter record for simple tables.
- Whether the local `ClayClient.create_table(...)` should default to `template: "no_views"` for builder tasks that need exact shape control.
