---
title: "CSV Import with Vanilla JavaScript and CSVBox (No Framework)"
description: "Embed the CSVBox importer in any HTML page using the CDN script tag and plain JavaScript — no bundler required."
csvbox_features: ["CSVBoxImporter constructor", "openModal", "setUser", "callback function"]
frameworks: []
tags: [csvbox, csv-import, excel-import, vanilla-js, javascript, cdn, no-framework]
---

# CSV Import with Vanilla JavaScript and CSVBox (No Framework)

> Add a full-featured CSV importer to any webpage using a single `<script>` tag — no npm, no bundler, no framework.

## What you'll build

An HTML page with an "Import CSV" button. When clicked, it opens the CSVBox importer modal. After the user uploads and maps their file, a JavaScript callback function runs with the result and row metadata.

## Prerequisites

- csvbox.io account with a sheet configured and a **License Key**
- Any web server (static file server, Flask, Rails, PHP, etc.)

## Step-by-step

### 1. Add the CSVBox CDN script

Include the script tag before your closing `</body>` tag (or in `<head>` with `defer`):

```html
<script type="text/javascript" src="https://js.csvbox.io/script.js"></script>
```

### 2. Add the trigger button

```html
<button id="import-btn" type="button">Import CSV</button>
```

### 3. Initialize the importer

```html
<script type="text/javascript">
  // Callback runs when the import completes (success or failure)
  function handleImport(result, data) {
    if (result) {
      console.log("Import succeeded");
      console.log(data.row_success + " rows uploaded");
    } else {
      console.log("Import failed");
    }
  }

  // Create the importer instance with your license key
  var importer = new CSVBoxImporter("YOUR_CSVBOX_LICENSE_KEY", {}, handleImport);

  // Identify the current user — user_id is required
  importer.setUser({ user_id: "default123" });

  // Open the modal when the button is clicked
  document.getElementById("import-btn").addEventListener("click", function () {
    importer.openModal();
  });
</script>
```

### 4. Handle the import result with UI feedback

```html
<button id="import-btn" type="button">Import CSV</button>
<div id="import-status"></div>

<script type="text/javascript">
  function handleImport(result, data) {
    var statusEl = document.getElementById("import-status");

    if (result) {
      statusEl.textContent = data.row_success + " rows imported successfully.";
      statusEl.style.color = "green";
    } else {
      statusEl.textContent = "Import failed. Please try again.";
      statusEl.style.color = "red";
    }
  }

  var importer = new CSVBoxImporter("YOUR_CSVBOX_LICENSE_KEY", {}, handleImport);
  importer.setUser({ user_id: "default123" });

  document.getElementById("import-btn").addEventListener("click", function () {
    importer.openModal();
  });
</script>
```

### 5. Pass custom user metadata

Add any key-value pairs to `setUser()` — they appear in your webhook payload under `custom_fields`.

```javascript
importer.setUser({
  user_id: "user_abc123",    // required
  plan: "pro",               // custom field
  account_id: "acct_42",    // custom field
});
```

## Full example

A complete, self-contained HTML page:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CSV Import</title>
  <style>
    body { font-family: sans-serif; max-width: 600px; margin: 40px auto; padding: 0 20px; }
    button { padding: 10px 20px; font-size: 16px; cursor: pointer; }
    #status { margin-top: 16px; font-size: 14px; }
    .success { color: #15803d; }
    .error   { color: #dc2626; }
    .partial { color: #d97706; }
  </style>
</head>
<body>
  <h1>Import Your Data</h1>
  <p>Upload a CSV or Excel file to import your records.</p>

  <button id="import-btn" type="button">Import CSV / Excel</button>
  <div id="status"></div>

  <!-- CSVBox SDK -->
  <script type="text/javascript" src="https://js.csvbox.io/script.js"></script>

  <script type="text/javascript">
    var statusEl = document.getElementById("status");

    function handleImport(result, data) {
      if (result) {
        var successCount = data.row_success;
        var failCount    = data.row_fail;

        if (failCount > 0) {
          // Some rows succeeded, some failed
          statusEl.textContent =
            successCount + " rows imported. " + failCount + " rows had errors and were skipped.";
          statusEl.className = "partial";
        } else {
          statusEl.textContent = "All " + successCount + " rows imported successfully.";
          statusEl.className = "success";
        }
      } else {
        statusEl.textContent = "Import failed. Please check your file and try again.";
        statusEl.className = "error";
      }
    }

    // Initialize the importer
    var importer = new CSVBoxImporter("YOUR_CSVBOX_LICENSE_KEY", {}, handleImport);

    // Set the current user — replace with your actual user ID
    importer.setUser({
      user_id: "guest_visitor",
    });

    // Wire the button
    document.getElementById("import-btn").addEventListener("click", function () {
      importer.openModal();
    });
  </script>
</body>
</html>
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `CSVBoxImporter is not defined` | Script tag placed before the SDK loads | Move the `<script src="https://js.csvbox.io/script.js">` above your initialization script, or add `defer` to both |
| Modal opens but hangs on load | Browser is blocking mixed content (HTTP page loading HTTPS widget) | Serve your page over HTTPS |
| `setUser` must be called warning | `setUser()` not called before `openModal()` | Always call `importer.setUser(...)` before `importer.openModal()` |
| Callback fires with `result = false` | User cancelled the import or file validation failed | Check `data.row_fail` — no action needed if the user cancelled |

## Related docs

- [CSVBox JS adapter — GitHub](https://github.com/csvbox-io/csvboxjs)
- [CSVBox Minimal Init Snippet](../snippets/csvbox-init-snippet.md)
- [Passing User Context via setUser()](../snippets/csvbox-user-attributes.md)
- [Add CSV Import to a React App](react-csv-import-csvbox.md)
