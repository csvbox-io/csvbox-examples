---
title: "Push CSV Import Data Directly to Google Sheets with CSVBox"
description: "Configure CSVBox to send imported rows directly to a Google Sheets spreadsheet without writing any backend code."
csvbox_features: ["Google Sheets destination", "column mapping", "sheet configuration"]
frameworks: []
tags: [csvbox, csv-import, google-sheets, no-code, destination]
---

# Push CSV Import Data Directly to Google Sheets with CSVBox

> Route uploaded CSV rows straight into a Google Sheets spreadsheet — no server, no code, no API keys to manage.

## What you'll build

A CSVBox sheet whose destination is a Google Sheets spreadsheet. When users upload a CSV through your importer, the rows are automatically appended to the specified sheet. You'll connect the accounts via OAuth in the dashboard and map columns to Sheets columns.

## Prerequisites

- csvbox.io account with a sheet configured
- Google account with access to a target Google Sheets spreadsheet
- The spreadsheet must have a header row matching your CSVBox template column names

## Step-by-step

### 1. Open your sheet in the CSVBox dashboard

1. Log in to [app.csvbox.io](https://app.csvbox.io)
2. Open the sheet you want to configure
3. Click the **Destinations** tab

### 2. Select Google Sheets as the destination

1. Click **Add Destination**
2. Choose **Google Sheets** from the list
3. Click **Connect Google Account** and complete the OAuth flow to authorise CSVBox to write to your spreadsheets

### 3. Select the target spreadsheet and sheet tab

1. After connecting, use the **Spreadsheet** dropdown to find your spreadsheet
2. Use the **Sheet** dropdown to select the specific tab (worksheet) where rows should be appended
3. If the target sheet doesn't have a header row yet, create one manually in Google Sheets that matches your CSVBox column names

### 4. Map CSVBox columns to Sheets columns

CSVBox will auto-map columns whose names exactly match the header row in your Sheets tab. Review and adjust any mismatches in the column mapping UI.

### 5. Save and test

1. Click **Save** in the CSVBox dashboard
2. Open your front-end and trigger a test import with a sample CSV
3. Verify rows appear in your Google Sheet

### 6. Add the importer to your app (example: React)

The Google Sheets destination is configured entirely in the dashboard — your front-end code is identical to any other CSVBox integration:

```tsx
import { CSVBoxButton } from '@csvbox/react';

function ImportButton({ userId }: { userId: string }) {
  return (
    <CSVBoxButton
      licenseKey="YOUR_CSVBOX_LICENSE_KEY"
      user={{ user_id: userId }}
      onImport={(result, data) => {
        if (result) {
          console.log(`${data.row_success} rows sent to Google Sheets`);
        } else {
          console.error('Import failed');
        }
      }}
    >
      Import to Sheets
    </CSVBoxButton>
  );
}
```

### 7. Add the importer (example: Vanilla JS)

```html
<script src="https://js.csvbox.io/script.js"></script>
<button id="import-btn">Import to Google Sheets</button>

<script>
  var importer = new CSVBoxImporter("YOUR_CSVBOX_LICENSE_KEY", {}, function(result, data) {
    if (result) {
      alert(data.row_success + " rows added to your spreadsheet.");
    }
  });
  importer.setUser({ user_id: "default123" });
  document.getElementById("import-btn").onclick = function() {
    importer.openModal();
  };
</script>
```

## Full example

End-to-end configuration summary:

```
CSVBox Sheet (dashboard):
  ├── Template columns: name, email, phone, company
  ├── Destination: Google Sheets
  │   ├── Spreadsheet: "CRM Contacts"
  │   └── Sheet tab: "Imports"
  └── Column mapping:
        name    → A (Name)
        email   → B (Email)
        phone   → C (Phone)
        company → D (Company)

Google Sheets "CRM Contacts > Imports":
  Row 1 (header): Name | Email | Phone | Company
  Row 2+: appended on each import
```

Matching front-end code (Next.js):

```tsx
'use client';
import { CSVBoxButton } from '@csvbox/react';

export function SheetsImporter({ userId }: { userId: string }) {
  return (
    <CSVBoxButton
      licenseKey={process.env.NEXT_PUBLIC_CSVBOX_LICENSE_KEY!}
      user={{ user_id: userId }}
      onImport={(result, data) => {
        if (result) {
          // Rows are now in Google Sheets — no further action needed here
          alert(`${data.row_success} contacts added to your spreadsheet.`);
        }
      }}
    >
      Import Contacts
    </CSVBoxButton>
  );
}
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| "Not connected" in Destinations | Google account not linked | Click **Connect Google Account** in Destinations and complete the OAuth flow |
| Rows appended to wrong tab | Incorrect Sheet tab selected | Open Destinations, re-select the correct worksheet tab |
| Columns land in wrong Sheets columns | Header row in Google Sheets doesn't match CSVBox column names | Update the Sheets header row to exactly match your CSVBox template column names |
| "Insufficient permissions" error | CSVBox OAuth token lacks write access | Re-connect Google account and make sure you allow the write/edit permission during OAuth |
| New rows append but overwrite existing rows | Spreadsheet range is fixed | Use the "Append" mode setting in the CSVBox destination config (default behaviour) |

## Related docs

- [Import CSV Data to Airtable](csvbox-airtable-destination.md)
- [Stream CSV Imports into Supabase](csvbox-supabase-destination.md)
- [Add CSV Import to a React App](react-csv-import-csvbox.md)
