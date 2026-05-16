# Salesforce Record Type IDs Clay Table Plan

## Goal
Create a simple Clay reference table containing the Salesforce record type labels and IDs provided by the user.

## Source of truth
The user provided seven Salesforce record type label-to-ID pairs in chat. The exact IDs are intentionally not repeated in this plan because they are destination-specific values. They will be used only during the approved Clay write.

## Target table shape
Proposed table/workbook name: `Salesforce Record Type IDs - 2026-05-15`

Fields:

- `Object Type` text column. Values: `Lead`, `Contact`, or `Account`.
- `Role` text column. Values: `Lender`, `Owner/Contractor`, `Contractor`, or `Owner`.
- `Record Type Label` text column. Values such as `Lead Lender`, `Contact Owner/Contractor`, and `Account Owner`.
- `Salesforce Record Type ID` text column. Values are the seven exact IDs supplied in chat.
- `Notes` text column. Optional empty notes for later user annotations.

Rows:

- Lead Lender -> provided Salesforce record type ID
- Lead Owner/Contractor -> provided Salesforce record type ID
- Contact Lender -> provided Salesforce record type ID
- Contact Owner/Contractor -> provided Salesforce record type ID
- Account Lender -> provided Salesforce record type ID
- Account Contractor -> provided Salesforce record type ID
- Account Owner -> provided Salesforce record type ID

## Field-by-field mapping
This is not a clone from an existing Clay source table, so there is no source-to-target field ID mapping beyond the generated Clay field IDs for the new columns.

## Endpoints and methods
Use the local `ClayClient` from `/Users/grant.beckmann/rex/clay_client.py`.

- `POST /v3/workbooks` via `clay.create_table(...)` when no workbook ID is supplied.
- `POST /v3/tables` via `clay.create_table(...)`.
- `POST /v3/tables/:tableId/fields` via `clay.create_column(...)` for text columns as needed.
- `POST /v3/tables/:tableId/records` via `clay.create_records(...)`.
- `GET /v3/tables/:tableId` via `clay.get_table(...)` for readback verification.

These endpoint patterns are documented in `docs/frontend-api-patterns.md` as observed frontend API behavior. The local `ClayClient` already wraps these calls.

## Browser automation steps
None planned. This is a static table with text columns and seven rows, so API readback should be enough.

## Known risks / unknowns
- Clay may create a default table with one or more initial fields. If so, leave harmless default fields alone unless they block the requested table shape.
- `clay.create_table(...)` currently uses Clay's `template: "basic"`, not `template: "no_views"`. Exact view parity is not relevant for this static reference table.
- The exact Salesforce record type IDs are org-specific and should not be committed into AutoClayBuilder artifacts.

## What I will not do
- I will not run enrichments or external integrations.
- I will not mutate any existing Clay table.
- I will not commit the exact Salesforce IDs to the AutoClayBuilder repo.
- I will not use browser automation unless the API path fails and the user approves a fallback.

## Verification plan
After creating the table, fetch a fresh Clay table readback and confirm:

- the table exists
- the expected text columns exist or the equivalent default/manual field shape is present
- seven records were created
- each row contains the expected label and Salesforce ID from the user-provided list

## Estimated steps and order
1. Confirm Clay auth by initializing `ClayClient`.
2. Create a new workbook/table named `Salesforce Record Type IDs - 2026-05-15`.
3. Inspect the generated table schema/readback.
4. Create the required text columns if they are not already present.
5. Insert the seven records using direct scalar cell values.
6. Fetch the table readback and/or records to verify the rows.
7. Write a redacted learnings file under `docs/learnings/`.
