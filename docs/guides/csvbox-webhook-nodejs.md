---
title: "Receive CSVBox Import Data in an Express.js Webhook"
description: "Build an Express.js endpoint that receives, validates, and processes CSVBox webhook payloads after a successful import."
csvbox_features: ["webhook destination", "JSON payload", "import_id", "row_success", "column_mappings"]
frameworks: ["Node.js", "Express"]
tags: [csvbox, csv-import, webhook, nodejs, express, backend]
---

# Receive CSVBox Import Data in an Express.js Webhook

> Build an Express.js endpoint that receives CSVBox webhook POSTs and processes rows into your database or downstream service.

## What you'll build

An Express.js API with a `/webhook/csvbox` route. When CSVBox completes an import, it POSTs the payload — including all imported rows — to this endpoint. The handler deserializes the JSON payload, logs metadata, and persists each row.

## Prerequisites

- csvbox.io account with a sheet configured
- CSVBox sheet destination set to **Webhook**
- Node.js ≥ 16
- `express` package installed

## Step-by-step

### 1. Create the Express app

```bash
npm init -y
npm install express
```

`server.js`:

```javascript
import express from 'express';

const app = express();

// Parse JSON bodies — required to read CSVBox payloads
app.use(express.json());

app.listen(3000, () => {
  console.log('Server listening on port 3000');
});
```

### 2. Add the webhook route

```javascript
app.post('/webhook/csvbox', async (req, res) => {
  const payload = req.body;

  const {
    import_id,
    sheet_name,
    import_status,
    row_success,
    row_fail,
    rows,
    custom_fields,
  } = payload;

  console.log(`[csvbox] import_id=${import_id} sheet=${sheet_name}`);
  console.log(`[csvbox] status=${import_status} success=${row_success} fail=${row_fail}`);
  console.log(`[csvbox] user=${custom_fields?.user_id}`);

  // Process each row
  for (const row of rows) {
    await processRow(row, custom_fields?.user_id);
  }

  // Always respond 200 so CSVBox marks delivery as successful
  res.status(200).json({ received: true });
});
```

### 3. Process rows

Implement `processRow` to write data to your database or call downstream services:

```javascript
async function processRow(row, userId) {
  // Row keys match your CSVBox template column names
  const { name, email, phone } = row;

  // Example: insert into a database
  // await db.query(
  //   'INSERT INTO contacts (name, email, phone, imported_by) VALUES ($1, $2, $3, $4)',
  //   [name, email, phone, userId]
  // );

  console.log(`Saving contact: ${name} <${email}> for user ${userId}`);
}
```

### 4. Handle chunked delivery

CSVBox sends large imports in multiple chunks (configurable rows per request). Each chunk is a separate POST with the same `import_id`. Use `import_id` to group chunks together.

```javascript
app.post('/webhook/csvbox', async (req, res) => {
  const { import_id, rows, import_status } = req.body;

  // Idempotency: track processed chunks to avoid double-processing
  const alreadyProcessed = await isChunkProcessed(import_id, rows);
  if (alreadyProcessed) {
    return res.status(200).json({ skipped: true });
  }

  for (const row of rows) {
    await processRow(row);
  }

  await markChunkProcessed(import_id);
  res.status(200).json({ received: true });
});
```

### 5. Configure the webhook in CSVBox dashboard

1. Open your sheet → **Destinations**
2. Select **Webhook**
3. Set URL to `https://yourdomain.com/webhook/csvbox`
4. Format: **JSON**
5. Save

For local development, use [ngrok](https://ngrok.com):

```bash
ngrok http 3000
# Paste the https://xxxx.ngrok.io URL into the CSVBox destination settings
```

## Full example

`server.js` — complete production-ready webhook handler:

```javascript
import express from 'express';

const app = express();
app.use(express.json());

/**
 * CSVBox webhook payload shape.
 * See: research/csvbox-docs-summary.md §5
 */

app.post('/webhook/csvbox', async (req, res) => {
  const payload = req.body;

  // Basic validation — reject malformed payloads
  if (!payload || typeof payload.import_id !== 'number') {
    console.warn('[csvbox] Rejected malformed payload');
    return res.status(400).json({ error: 'Invalid payload' });
  }

  const {
    import_id,
    sheet_id,
    sheet_name,
    env_name,
    import_status,
    row_count,
    row_success,
    row_fail,
    original_filename,
    custom_fields = {},
    column_mappings = [],
    rows = [],
  } = payload;

  console.log(
    `[csvbox] import_id=${import_id} sheet="${sheet_name}" env=${env_name} ` +
    `file="${original_filename}" status=${import_status} ` +
    `rows=${row_count} success=${row_success} fail=${row_fail} ` +
    `user=${custom_fields.user_id}`
  );

  // Log column mappings (user's header-to-template mapping decisions)
  if (column_mappings.length) {
    console.log('[csvbox] column_mappings:', column_mappings);
  }

  try {
    // Process each row
    const results = await Promise.allSettled(
      rows.map(row => processRow(row, import_id, custom_fields.user_id))
    );

    const failed = results.filter(r => r.status === 'rejected');
    if (failed.length) {
      console.error(`[csvbox] ${failed.length} rows failed processing`);
    }

    return res.status(200).json({
      received: true,
      processed: rows.length - failed.length,
      failed: failed.length,
    });
  } catch (err) {
    console.error('[csvbox] Unhandled error during processing:', err);
    // Return 500 — CSVBox will retry the webhook delivery
    return res.status(500).json({ error: 'Internal server error' });
  }
});

async function processRow(row, importId, userId) {
  // row keys = your CSVBox column names (not original CSV headers)
  // row._unmapped_data contains any extra columns the user uploaded
  console.log(`[import ${importId}] user=${userId} row=`, row);
  // TODO: replace with actual DB write
}

app.listen(3000, () => console.log('Webhook server on :3000'));
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `req.body` is `undefined` | `express.json()` middleware not added | Add `app.use(express.json())` before your route |
| CSVBox retries the same payload repeatedly | Your endpoint returned a non-200 status on the first call | Always return `200` when you've received the payload, even if processing is async |
| Rows arrive out of order | CSVBox uses parallel delivery by default | Use `import_id` + `row_number` attribute to reorder, or switch to sequential delivery in the dashboard |
| `custom_fields` is undefined | No user was set on the importer | Call `importer.setUser({ user_id: '...' })` before opening the modal |
| Double-processing the same rows | Same chunk delivered twice due to retry | Implement idempotency using `import_id` as a deduplication key |

## Related docs

- [Handle CSVBox Webhooks in Python](csvbox-webhook-python.md)
- [Server-Side Validation](csvbox-server-side-validation.md)
- [Next.js CSV Import with Webhook Handling](nextjs-csv-import-csvbox.md)
- [Webhook payload reference — research summary](../../research/csvbox-docs-summary.md#5-webhook-payload)
