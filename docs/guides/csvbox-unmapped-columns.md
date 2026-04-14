---
title: "Capture Unmapped Columns from CSV Uploads with CSVBox"
description: "How to enable and access unmapped column data in CSVBox — reading _unmapped_data from the webhook payload and callback."
csvbox_features: ["unmapped columns", "_unmapped_data", "webhook payload", "callback data"]
frameworks: []
tags: [csvbox, csv-import, unmapped-columns, extra-columns, flexible-import]
---

# Capture Unmapped Columns from CSV Uploads with CSVBox

> Preserve extra columns from user-uploaded files that don't match your template — read them from `_unmapped_data` in the webhook payload.

## What you'll build

A CSVBox integration that captures extra columns from the user's CSV file (beyond the template columns) and stores them in a flexible `metadata` field in the database.

## Prerequisites

- csvbox.io account with a sheet configured
- Webhook destination or callback mode enabled

## How unmapped columns work

When a user uploads a file with columns that don't exist in the CSVBox template (or that they choose not to map during the column mapping step), those extra columns are preserved in the `_unmapped_data` object on each row in the webhook payload and callback data.

If the user's file has columns with no header at all, CSVBox names them `_empty_header_1`, `_empty_header_2`, etc.

## Step-by-step

### 1. Unmapped data appears automatically

No dashboard configuration is needed. If the user uploads extra columns, they appear in `_unmapped_data` automatically.

Example uploaded file:

| Name | Email | Notes | Internal Code |
|------|-------|-------|---------------|
| Alice | alice@example.com | VIP customer | IC-99 |

CSVBox template columns: `name`, `email`

The user maps `Name → name` and `Email → email`, but leaves `Notes` and `Internal Code` unmapped.

Resulting row in the webhook payload:

```json
{
  "name":  "Alice",
  "email": "alice@example.com",
  "_unmapped_data": {
    "Notes":         "VIP customer",
    "Internal Code": "IC-99"
  }
}
```

### 2. Read `_unmapped_data` in your webhook handler (Node.js)

```javascript
app.post('/webhook/csvbox', (req, res) => {
  const { rows = [] } = req.body;

  for (const row of rows) {
    const name  = row.name;
    const email = row.email;

    // _unmapped_data holds all extra columns the user didn't map
    const extras = row._unmapped_data || {};

    console.log(`Contact: ${name} <${email}>`);
    console.log('Extra fields:', extras);

    // Store extras as JSON in a flexible metadata column
    // await db.query(
    //   'INSERT INTO contacts (name, email, metadata) VALUES ($1, $2, $3)',
    //   [name, email, JSON.stringify(extras)]
    // );
  }

  res.status(200).json({ received: true });
});
```

### 3. Read `_unmapped_data` in a callback (browser)

If you're using "Send data in callback" mode instead of a webhook:

```javascript
const importer = new CSVBoxImporter("YOUR_CSVBOX_LICENSE_KEY", {}, function(result, data) {
  if (result) {
    data.rows.forEach(function(row) {
      var extras = row._unmapped_data || {};
      console.log('Row:', row.name, row.email);
      console.log('Extras:', extras);
    });
  }
});
```

### 4. Handle empty-header columns

If the user's file has columns with no header, CSVBox names them sequentially:

```json
{
  "name": "Alice",
  "_unmapped_data": {
    "_empty_header_1": "some value",
    "_empty_header_2": "another value"
  }
}
```

Filter these out if you don't want them:

```javascript
function cleanUnmapped(unmapped) {
  return Object.fromEntries(
    Object.entries(unmapped).filter(([key]) => !key.startsWith('_empty_header_'))
  );
}
```

## Full example

```javascript
import express from 'express';
const app = express();
app.use(express.json());

app.post('/webhook/csvbox', async (req, res) => {
  const { import_id, rows = [], custom_fields = {} } = req.body;
  const userId = custom_fields.user_id;

  for (const row of rows) {
    // Separate mapped template fields from unmapped extras
    const { _unmapped_data: unmapped = {}, _dynamic_data: dynamic = {}, ...templateFields } = row;

    // Remove empty-header columns from unmapped data
    const cleanedExtras = Object.fromEntries(
      Object.entries(unmapped).filter(([key]) => !key.startsWith('_empty_header_'))
    );

    // Determine if the row had any useful extra fields
    const hasExtras = Object.keys(cleanedExtras).length > 0;

    console.log(`[import ${import_id}] user=${userId}`);
    console.log('  template fields:', templateFields);
    if (hasExtras) {
      console.log('  extra fields:', cleanedExtras);
    }

    // Save to database
    // await db.query(
    //   `INSERT INTO contacts (name, email, metadata, user_id)
    //    VALUES ($1, $2, $3, $4)`,
    //   [
    //     templateFields.name,
    //     templateFields.email,
    //     hasExtras ? JSON.stringify(cleanedExtras) : null,
    //     userId,
    //   ]
    // );
  }

  return res.status(200).json({ received: true });
});

app.listen(3000);
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `_unmapped_data` is missing from rows | User mapped all columns during the mapping step | `_unmapped_data` is only present when there are unmapped columns; use `row._unmapped_data || {}` to safely default |
| Extra columns appear as `_empty_header_N` | User's file has columns without header text | Filter with `!key.startsWith('_empty_header_')` |
| `_unmapped_data` key names have unexpected capitalisation | CSVBox preserves the exact header text from the user's file | Normalise keys if needed: `Object.fromEntries(Object.entries(u).map(([k,v]) => [k.toLowerCase(), v]))` |

## Related docs

- [Inject Dynamic Columns at Runtime](csvbox-dynamic-columns.md)
- [Webhook Payload Reference](../../research/csvbox-docs-summary.md#5-webhook-payload)
- [Unmapped Columns — official docs](https://help.csvbox.io/advanced-installation/unmapped-columns)
