---
title: "How to Test CSVBox Imports Locally"
description: "Strategies for testing CSVBox integrations in local development — using the Test API destination, ngrok for webhooks, and sample CSV files."
csvbox_features: ["Test API destination", "webhook destination", "callback mode"]
frameworks: []
tags: [csvbox, csv-import, testing, local-development, ngrok, debugging]
---

# How to Test CSVBox Imports Locally

> Test your CSVBox integration end-to-end in local development — without deploying to a public server.

## What you'll build

A local testing setup that lets you trigger real imports, receive webhook payloads on your local machine, and verify your integration against the CSVBox widget.

## Prerequisites

- CSVBox integration in place (any framework)
- Local development server running (e.g. `localhost:3000`)
- [ngrok](https://ngrok.com) for exposing local webhook endpoints (free tier works)

---

## Strategy 1: Use the CSVBox Test API destination

The easiest way to test without setting up a webhook is to use the **Test API** destination built into CSVBox. This sends import data to a CSVBox-hosted test endpoint that logs the payload — no server required.

### Setup

1. Open your sheet in the CSVBox dashboard
2. Go to **Destinations**
3. Select **Test API**
4. Save

After an import, view the received payload in the CSVBox dashboard under the import logs.

**Limitation:** You can't run custom server code against the Test API destination. Use this for validating the import flow and checking payload shape.

---

## Strategy 2: Use callback mode ("Send data in callback")

Enable "Send data in callback" on the sheet's Destination page to receive all row data directly in the frontend callback — no server or network needed.

### Setup

1. Open your sheet → **Destinations**
2. Enable **Send data in callback**
3. Save

### Usage

```javascript
const importer = new CSVBoxImporter("YOUR_CSVBOX_LICENSE_KEY", {}, function(result, data) {
  if (result) {
    // data.rows is populated with all imported rows
    console.log("Rows received in callback:");
    console.table(data.rows);
    console.log("Row count:", data.row_success);
  }
});

importer.setUser({ user_id: "test_user" });
```

```tsx
// React
<CSVBoxButton
  licenseKey="YOUR_CSVBOX_LICENSE_KEY"
  user={{ user_id: "test_user" }}
  onImport={(result, data) => {
    if (result) {
      console.log('Rows:', data.rows);
    }
  }}
>
  Test Import
</CSVBoxButton>
```

**When to use this:** Useful for verifying row shape and column values without setting up a webhook server.

---

## Strategy 3: Expose your local server with ngrok

Use [ngrok](https://ngrok.com) to create a public HTTPS tunnel to your local development server. Paste the ngrok URL into the CSVBox webhook destination.

### Setup

```bash
# Install ngrok
npm install -g ngrok  # or download from ngrok.com

# Start your local server
node server.js  # or npm run dev

# In a separate terminal, start ngrok
ngrok http 3000
```

ngrok outputs something like:

```
Forwarding  https://abc123.ngrok.io -> http://localhost:3000
```

### Configure in CSVBox

1. Open your sheet → **Destinations** → **Webhook**
2. Set URL to `https://abc123.ngrok.io/webhook/csvbox`
3. Save

Every import now delivers the webhook to your local server.

### Inspect webhook traffic

ngrok provides a local web inspector at `http://localhost:4040`:
- View all incoming requests
- See the full request body (CSVBox payload)
- Replay requests to test your handler repeatedly without re-importing

---

## Strategy 4: Create a test CSV file

Create a sample CSV that matches your sheet template for repeatable testing.

```csv
name,email,phone,company
Alice Smith,alice@example.com,+1 555 0101,Acme Corp
Bob Jones,bob@example.com,+1 555 0102,
Charlie Brown,not-an-email,+1 555 0103,Test Co
```

Tips:
- Include at least one valid row, one row with a validation error, and one row with missing optional fields
- Save as UTF-8 encoded CSV (most tools default to this)
- Test with `.xlsx` format too if your users export from Excel

---

## Strategy 5: Use environment-specific license keys

In the CSVBox dashboard, you can create multiple **Environments** per sheet (e.g. `default`, `staging`, `production`). Each environment can have different destinations and validation URLs.

Use your `staging` or `development` environment during local testing so webhook calls go to ngrok/localhost, while your `production` environment points to your real server.

Reference the correct key via environment variables:

```bash
# .env.local
NEXT_PUBLIC_CSVBOX_LICENSE_KEY=dev_license_key_here
```

```bash
# .env.production
NEXT_PUBLIC_CSVBOX_LICENSE_KEY=prod_license_key_here
```

---

## Testing checklist

Before shipping your CSVBox integration:

- [ ] Import a valid CSV — verify all rows appear in your database/destination
- [ ] Import a CSV with one invalid row — verify the importer shows the error
- [ ] Import a CSV with all invalid rows — verify `import_status = "Fail"` and your UI shows an appropriate error
- [ ] Test user cancellation — verify `result = false` in callback, UI recovers gracefully
- [ ] Test with both `.csv` and `.xlsx` files
- [ ] Test column auto-mapping with realistic headers (export from Excel, Google Sheets, Salesforce)
- [ ] Verify `custom_fields` appears in the webhook payload with the correct user ID
- [ ] Test server-side validation endpoint returns correct errors (if configured)
- [ ] Confirm webhook returns 200 and rows are saved to your database

---

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| Webhook not received locally | ngrok not running or URL not updated in dashboard | Restart ngrok, copy the new URL, and update the CSVBox destination URL |
| ngrok URL expires | Free ngrok tunnels have a time limit | Restart ngrok and update the CSVBox dashboard URL; use a paid ngrok plan for persistent URLs |
| `data.rows` is undefined in callback | "Send data in callback" not enabled | Enable it on the sheet's Destination page |
| Import succeeds but rows not in DB | Webhook handler has an uncaught exception | Check server logs; wrap your handler in try/catch and log errors |

## Related docs

- [Receive CSVBox Data in Express.js](../guides/csvbox-webhook-nodejs.md)
- [CSVBox Common Errors Reference](csvbox-common-errors.md)
- [Server-Side Validation](../guides/csvbox-server-side-validation.md)
