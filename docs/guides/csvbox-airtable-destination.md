---
title: "Import CSV Data Directly to Airtable with CSVBox"
description: "Configure CSVBox to push imported rows to an Airtable base — connect your account, map columns, and test the end-to-end flow."
csvbox_features: ["Airtable destination", "column mapping", "sheet configuration"]
frameworks: []
tags: [csvbox, csv-import, airtable, no-code, destination]
---

# Import CSV Data Directly to Airtable with CSVBox

> Send user-uploaded CSV rows straight into an Airtable base — no server required.

## What you'll build

A CSVBox sheet whose destination is an Airtable base. When users upload a CSV through your importer, CSVBox automatically appends or updates rows in the specified Airtable table.

## Prerequisites

- csvbox.io account with a sheet configured
- Airtable account with a base and table set up
- Airtable table field names that match (or can be mapped to) your CSVBox template column names

## Step-by-step

### 1. Prepare your Airtable table

Before connecting CSVBox, make sure your Airtable table has fields that correspond to the columns in your CSVBox sheet template.

Example Airtable table **"Contacts"** fields:
- `Name` (Single line text)
- `Email` (Email)
- `Phone` (Phone number)
- `Company` (Single line text)

### 2. Open the CSVBox destination settings

1. Log in to [app.csvbox.io](https://app.csvbox.io)
2. Open your sheet
3. Go to the **Destinations** tab
4. Click **Add Destination** → select **Airtable**

### 3. Connect your Airtable account

1. Click **Connect Airtable**
2. Authorise CSVBox to access your Airtable bases via the OAuth flow
3. Select the **Base** and **Table** where rows should be written

### 4. Map CSVBox columns to Airtable fields

CSVBox shows a column mapping UI:
- Left side: your CSVBox template column names
- Right side: Airtable field names in the selected table

Map each CSVBox column to the corresponding Airtable field. Exact name matches are auto-suggested.

### 5. Save and add the importer to your app

```html
<!-- Vanilla JS example -->
<script src="https://js.csvbox.io/script.js"></script>
<button id="import-btn">Import to Airtable</button>

<script>
  var importer = new CSVBoxImporter("YOUR_CSVBOX_LICENSE_KEY", {}, function(result, data) {
    if (result) {
      alert(data.row_success + " rows added to Airtable.");
    } else {
      alert("Import failed.");
    }
  });
  importer.setUser({ user_id: "user_demo" });
  document.getElementById("import-btn").onclick = function() { importer.openModal(); };
</script>
```

```tsx
// React example
import { CSVBoxButton } from '@csvbox/react';

function AirtableImportButton({ userId }: { userId: string }) {
  return (
    <CSVBoxButton
      licenseKey="YOUR_CSVBOX_LICENSE_KEY"
      user={{ user_id: userId }}
      onImport={(result, data) => {
        if (result) {
          console.log(`${data.row_success} rows written to Airtable`);
        }
      }}
    >
      Import Contacts to Airtable
    </CSVBoxButton>
  );
}
```

### 6. Test the integration

1. Open your front-end and click the import button
2. Upload a test CSV with a few rows
3. Map columns in the CSVBox modal
4. Submit the import
5. Open Airtable and verify the rows appeared in your table

## Full example — end-to-end summary

```
CSVBox Sheet:
  Template columns: name, email, phone, company
  Destination: Airtable
    Base:  "CRM"
    Table: "Contacts"
    Column mapping:
      name    → Name
      email   → Email
      phone   → Phone
      company → Company

Airtable "CRM > Contacts":
  Name | Email | Phone | Company
  (rows appended on each import)
```

Front-end (Vue 3):

```vue
<template>
  <CSVBoxButton
    :licenseKey="licenseKey"
    :user="user"
    @onImport="handleImport"
  >
    Import to Airtable
  </CSVBoxButton>
</template>

<script setup lang="ts">
import { CSVBoxButton } from '@csvbox/vuejs3';

const licenseKey = 'YOUR_CSVBOX_LICENSE_KEY';
const user = { user_id: 'user_demo' };

function handleImport(result: boolean, data: any) {
  if (result) {
    alert(`${data.row_success} rows added to Airtable.`);
  }
}
</script>
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| "Not connected" in Destinations | Airtable OAuth not completed | Click **Connect Airtable** and complete the authorization flow |
| Rows don't appear in Airtable | Wrong table selected | Re-check the Base/Table selection in CSVBox Destinations |
| Field type mismatch error | Airtable field type doesn't accept the uploaded value | Check Airtable field types — e.g. a Number field will reject text values |
| Column mapping shows "No match" | CSVBox column names don't match Airtable field names | Manually map each column in the CSVBox destination column mapping UI |

## Related docs

- [Push CSV Data to Google Sheets](csvbox-google-sheets-destination.md)
- [Stream CSV Imports into Supabase](csvbox-supabase-destination.md)
- [Add CSV Import to a React App](react-csv-import-csvbox.md)
