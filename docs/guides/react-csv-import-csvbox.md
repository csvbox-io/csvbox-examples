---
title: "Add CSV Import to a React App with CSVBox"
description: "Step-by-step guide to embedding the CSVBox importer widget in a React application using the @csvbox/react package."
csvbox_features: ["CSVBoxButton component", "onImport callback", "setUser", "licenseKey prop"]
frameworks: ["React"]
tags: [csvbox, csv-import, excel-import, react, react-csv-import]
---

# Add CSV Import to a React App with CSVBox

> Embed a production-ready CSV/Excel importer in your React app in under 10 minutes using the `@csvbox/react` package.

## What you'll build

A React component with a button that opens the CSVBox import modal. When the user uploads and maps their CSV file, the `onImport` callback fires with the import result and row metadata. You'll handle success and failure states and display feedback to the user.

## Prerequisites

- csvbox.io account with a sheet configured and a **License Key** copied from the sheet's "Code" tab
- React 16.8+ project (Create React App, Vite, or any React setup)
- Node.js ≥ 14

## Step-by-step

### 1. Install the package

```bash
npm install @csvbox/react
```

### 2. Add the CSVBoxButton component

Import `CSVBoxButton` from `@csvbox/react` and place it anywhere in your component tree.

```tsx
import { CSVBoxButton } from '@csvbox/react';

function ImportButton() {
  return (
    <CSVBoxButton
      licenseKey="YOUR_CSVBOX_LICENSE_KEY"
      user={{ user_id: "default123" }}
      onImport={(result, data) => {
        if (result) {
          console.log("Import succeeded");
          console.log(data.row_success + " rows uploaded");
        } else {
          console.log("Import failed");
        }
      }}
    >
      Import CSV
    </CSVBoxButton>
  );
}
```

### 3. Pass the authenticated user

The `user` prop must include `user_id`. Add any custom fields you want to appear in the webhook payload under `custom_fields`.

```tsx
// In a real app, populate from your auth context
const user = {
  user_id: currentUser.id,       // required
  plan: currentUser.plan,        // optional custom field
  team_id: currentUser.teamId,   // optional custom field
};

<CSVBoxButton licenseKey="YOUR_CSVBOX_LICENSE_KEY" user={user} onImport={handleImport}>
  Import
</CSVBoxButton>
```

### 4. Handle the import result

The `onImport` callback receives:
- `result` — `true` if the import succeeded, `false` if it failed
- `data` — metadata object with row counts, import ID, and optionally the row data

```tsx
function handleImport(result: boolean, data: any) {
  if (result) {
    // data.row_success = number of successfully imported rows
    // data.row_fail   = number of rows that failed validation
    // data.import_id  = unique ID for this import session
    alert(`Successfully imported ${data.row_success} rows!`);
  } else {
    alert("Import failed. Please try again.");
  }
}
```

### 5. Show import status in UI (optional)

Track import state using React hooks to give users feedback.

```tsx
import { useState } from 'react';
import { CSVBoxButton } from '@csvbox/react';

function ImportSection() {
  const [status, setStatus] = useState<'idle' | 'success' | 'error'>('idle');
  const [rowCount, setRowCount] = useState(0);

  function handleImport(result: boolean, data: any) {
    if (result) {
      setRowCount(data.row_success);
      setStatus('success');
    } else {
      setStatus('error');
    }
  }

  return (
    <div>
      <CSVBoxButton
        licenseKey="YOUR_CSVBOX_LICENSE_KEY"
        user={{ user_id: "default123" }}
        onImport={handleImport}
      >
        Import CSV
      </CSVBoxButton>

      {status === 'success' && (
        <p className="text-green-600">{rowCount} rows imported successfully.</p>
      )}
      {status === 'error' && (
        <p className="text-red-600">Import failed. Please check your file and try again.</p>
      )}
    </div>
  );
}
```

## Full example

```tsx
import { useState } from 'react';
import { CSVBoxButton } from '@csvbox/react';

interface ImportData {
  row_success: number;
  row_fail: number;
  import_id: number;
  sheet_id: number;
  sheet_name: string;
  custom_fields: Record<string, string>;
  rows?: Record<string, string>[];
}

type ImportStatus = 'idle' | 'success' | 'partial' | 'error';

function CSVImportWidget({ userId }: { userId: string }) {
  const [status, setStatus] = useState<ImportStatus>('idle');
  const [importData, setImportData] = useState<ImportData | null>(null);

  function handleImport(result: boolean, data: ImportData) {
    if (result) {
      setImportData(data);
      // "Partial" means some rows succeeded, some failed
      setStatus(data.row_fail > 0 ? 'partial' : 'success');
    } else {
      setStatus('error');
    }
  }

  return (
    <div className="import-widget">
      <CSVBoxButton
        licenseKey="YOUR_CSVBOX_LICENSE_KEY"
        user={{ user_id: userId }}
        onImport={handleImport}
      >
        Import CSV / Excel
      </CSVBoxButton>

      {status === 'success' && importData && (
        <div className="alert alert-success">
          All {importData.row_success} rows imported successfully.
        </div>
      )}

      {status === 'partial' && importData && (
        <div className="alert alert-warning">
          {importData.row_success} rows imported.{' '}
          {importData.row_fail} rows had errors and were skipped.
        </div>
      )}

      {status === 'error' && (
        <div className="alert alert-error">
          Import failed. Please ensure your file matches the required format.
        </div>
      )}
    </div>
  );
}

export default CSVImportWidget;
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| Button renders but modal doesn't open | License key is invalid or from the wrong environment | Copy the key directly from the "Code" tab of your sheet in the CSVBox dashboard |
| `user_id` missing warning in console | The `user` prop was passed without a `user_id` field | Always include `user_id` in the user object: `user={{ user_id: "..." }}` |
| `onImport` fires with `result = false` | File validation failed or user cancelled | Check `data.row_fail` count; instruct the user to fix validation errors in the importer modal |
| Component mounts but nothing happens on click | Multiple React roots or SSR pre-render | Ensure `CSVBoxButton` is rendered on the client only; for Next.js use dynamic import with `ssr: false` |

## Related docs

- [Official CSVBox React adapter — GitHub](https://github.com/csvbox-io/react)
- [Next.js CSV Import with Webhook Handling](nextjs-csv-import-csvbox.md)
- [Custom React Hook for CSVBox](../snippets/csvbox-react-hook.md)
- [TypeScript Types for CSVBox Callbacks](../snippets/csvbox-callback-types.md)
