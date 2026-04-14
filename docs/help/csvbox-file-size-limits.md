---
title: "CSVBox File Size Limits and How to Work Around Them"
description: "Documents CSVBox file size and row count limits, and suggests strategies like chunked uploads or pre-filtering for large datasets."
csvbox_features: ["sheet configuration", "row count", "import_status"]
frameworks: []
tags: [csvbox, csv-import, file-size, row-limit, large-files, performance]
---

# CSVBox File Size Limits and How to Work Around Them

> What to do when your users try to import large CSV files — understanding limits and strategies to handle them gracefully.

## What you'll learn

The practical file size and row limits for CSVBox imports, and techniques to handle large datasets: pre-filtering, splitting, and chunked webhook processing.

## Prerequisites

- CSVBox integration in place
- Users importing CSV files with many rows

---

## CSVBox limits overview

> **Note:** Specific numeric limits (MB, row counts) are not published in the official CSVBox documentation. The information below is based on commonly observed behaviour and community feedback. Check the CSVBox dashboard and your plan's settings for the limits that apply to your account.

| Factor | Notes |
|--------|-------|
| File types | CSV, XLS, XLSX |
| Encoding | UTF-8 recommended; ISO-8859-1 (Latin-1) also supported |
| Column mapping step | Renders a preview of the first ~100 rows |
| Webhook chunking | Large imports are split into chunks and POSTed separately; chunk size is configurable in the dashboard |
| Processing | Very large files may take longer to process; the importer shows a progress indicator |

To see the limits for your account, log in to the CSVBox dashboard and check your plan details.

---

## Strategies for large imports

### 1. Enable chunked webhook delivery

CSVBox delivers large imports in multiple webhook requests (chunks). Configure the chunk size in:

**Dashboard → Sheet → Destinations → Webhook → Rows per chunk**

Smaller chunks (e.g. 100 rows) mean each webhook call is fast and lightweight:

```javascript
app.post('/webhook/csvbox', async (req, res) => {
  // Respond immediately — process asynchronously
  res.status(200).json({ received: true });

  // Process in background
  const { import_id, rows } = req.body;
  await processRowsAsync(import_id, rows);
});
```

Larger chunks (e.g. 1000 rows) reduce the number of webhook calls but require faster processing.

### 2. Ask users to pre-filter before uploading

Guide users to reduce file size before uploading:

- Export only the columns you need (not the full CRM export)
- Filter to only new or updated records
- Remove blank rows and hidden sheets before saving as CSV

Provide a sample template:

```html
<!-- Direct download link for a pre-configured template -->
<a href="/assets/import-template.csv" download>
  Download the import template (opens in Excel)
</a>
```

### 3. Validate file size on the client before opening the modal

Check file size before the user starts the import flow. Note: CSVBox handles the file selection internally in the modal, so this is a general UX hint rather than a programmatic gate.

To offer guidance, display a message alongside the import button:

```tsx
function ImportButton() {
  return (
    <div>
      <CSVBoxButton licenseKey="..." user={{ user_id: "..." }} onImport={handleImport}>
        Import CSV
      </CSVBoxButton>
      <small className="hint">
        For best performance, keep files under 10,000 rows.
        For larger datasets, split into multiple files.
      </small>
    </div>
  );
}
```

### 4. Split large files before importing

If your users regularly import tens of thousands of rows, consider providing a file-splitting utility:

```javascript
// Server-side: split a large CSV into chunks of N rows
import { parse } from 'csv-parse/sync';
import { stringify } from 'csv-stringify/sync';

function splitCSV(csvContent, chunkSize = 5000) {
  const records = parse(csvContent, { columns: true, skip_empty_lines: true });
  const chunks = [];

  for (let i = 0; i < records.length; i += chunkSize) {
    const chunkRecords = records.slice(i, i + chunkSize);
    chunks.push(stringify(chunkRecords, { header: true }));
  }

  return chunks;
}
```

### 5. Use sequential webhook delivery for ordered processing

For large imports that must be processed in order (e.g. time-series data), switch to **Sequential** delivery in the dashboard:

**Dashboard → Sheet → Destinations → Webhook → Delivery mode → Sequential**

This sends chunks one at a time and waits for a 200 response before sending the next chunk. Your server must respond within the timeout window.

### 6. Handle long-running processing asynchronously

For very large imports, return HTTP 200 immediately and process rows in a queue:

```javascript
import { Queue } from 'bullmq';
const importQueue = new Queue('csvbox-imports');

app.post('/webhook/csvbox', async (req, res) => {
  const { import_id, rows, custom_fields } = req.body;

  // Enqueue for background processing — don't block the HTTP response
  await importQueue.add('process-chunk', {
    import_id,
    rows,
    user_id: custom_fields?.user_id,
  });

  // Immediately return 200 so CSVBox marks delivery successful
  return res.status(200).json({ received: true, queued: rows.length });
});
```

---

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| Import hangs on "processing" | File is very large; CSVBox is still parsing | This is normal for large files — the progress indicator shows status; advise users to wait |
| Webhook times out on large chunks | Processing each row takes too long | Return 200 immediately; process rows asynchronously |
| `import_status = "Partial"` on large imports | Some rows failed validation during processing | Check the CSVBox dashboard import logs for which rows failed and why |
| Memory errors in your webhook handler | Loading all rows into memory at once | Stream-process rows in chunks: `for (const row of rows) { ... }` instead of `await Promise.all(rows.map(...))` |

## Related docs

- [Receive CSVBox Data in Express.js](../guides/csvbox-webhook-nodejs.md)
- [How to Test CSVBox Imports Locally](csvbox-testing-imports.md)
- [CSVBox Common Errors Reference](csvbox-common-errors.md)
