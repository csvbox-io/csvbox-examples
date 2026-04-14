---
title: "Handling Import Failures Gracefully with CSVBox"
description: "Patterns for handling failed imports — detecting result=false in the callback, showing user-friendly error messages, and logging failures."
csvbox_features: ["callback result boolean", "row_fail", "import_status", "onImport"]
frameworks: ["React", "Vue 3"]
tags: [csvbox, csv-import, error-handling, ux, partial-import]
---

# Handling Import Failures Gracefully with CSVBox

> Patterns for detecting and communicating import failures to your users — covering cancellation, partial imports, and complete failures.

## What you'll build

Callback handlers that distinguish between three import outcomes and show appropriate UI feedback in each case.

## Prerequisites

- Any CSVBox integration (React, Vue, Vanilla JS, Angular)

## Import outcomes

| Outcome | `result` | `data.row_fail` | Meaning |
|---------|----------|-----------------|---------|
| Full success | `true` | `0` | All rows imported |
| Partial success | `true` | `> 0` | Some rows imported, some failed validation |
| Failure | `false` | N/A | Import failed or user cancelled |

## Full example

### Vanilla JS — three-state handling

```javascript
const importer = new CSVBoxImporter("YOUR_CSVBOX_LICENSE_KEY", {}, function(result, data) {
  var statusEl = document.getElementById("status");

  if (!result) {
    // Import failed or was cancelled by the user
    statusEl.textContent = "Import cancelled or failed. Please try again.";
    statusEl.className = "status-error";
    return;
  }

  if (data.row_fail > 0) {
    // Partial success — some rows had validation errors
    statusEl.textContent =
      data.row_success + " rows imported. " +
      data.row_fail + " rows had errors and were skipped.";
    statusEl.className = "status-warning";
  } else {
    // Full success
    statusEl.textContent = "All " + data.row_success + " rows imported successfully.";
    statusEl.className = "status-success";
  }
});

importer.setUser({ user_id: "user_123" });
document.getElementById("import-btn").onclick = function() { importer.openModal(); };
```

### React — typed error handling hook

```tsx
import { useState, useCallback } from 'react';
import { CSVBoxButton } from '@csvbox/react';

type ImportStatus = 'idle' | 'success' | 'partial' | 'error';

interface ImportState {
  status: ImportStatus;
  successCount: number;
  failCount: number;
  importId: number | null;
}

function useImportState() {
  const [state, setState] = useState<ImportState>({
    status: 'idle',
    successCount: 0,
    failCount: 0,
    importId: null,
  });

  const handleImport = useCallback((result: boolean, data: any) => {
    if (!result) {
      setState(s => ({ ...s, status: 'error', successCount: 0, failCount: 0 }));
      return;
    }

    setState({
      status: data.row_fail > 0 ? 'partial' : 'success',
      successCount: data.row_success,
      failCount: data.row_fail,
      importId: data.import_id,
    });
  }, []);

  return { ...state, handleImport };
}

function ImportWidget({ userId }: { userId: string }) {
  const { status, successCount, failCount, importId, handleImport } = useImportState();

  return (
    <div>
      <CSVBoxButton
        licenseKey="YOUR_CSVBOX_LICENSE_KEY"
        user={{ user_id: userId }}
        onImport={handleImport}
      >
        Import CSV
      </CSVBoxButton>

      {status === 'success' && (
        <div className="alert success">
          All {successCount} rows imported successfully.
          {importId && <small> (Import #{importId})</small>}
        </div>
      )}

      {status === 'partial' && (
        <div className="alert warning">
          {successCount} rows imported.{' '}
          <strong>{failCount} rows had errors</strong> and were skipped.
          Check the importer for details.
        </div>
      )}

      {status === 'error' && (
        <div className="alert error">
          Import failed or was cancelled. Please try again.
        </div>
      )}
    </div>
  );
}
```

### Vue 3 — composable

```typescript
// composables/useCSVBoxImport.ts
import { ref } from 'vue';

export type ImportStatus = 'idle' | 'success' | 'partial' | 'error';

export function useCSVBoxImport() {
  const status = ref<ImportStatus>('idle');
  const successCount = ref(0);
  const failCount = ref(0);
  const importId = ref<number | null>(null);

  function handleImport(result: boolean, data: any) {
    if (!result) {
      status.value = 'error';
      successCount.value = 0;
      failCount.value = 0;
      return;
    }

    successCount.value = data.row_success;
    failCount.value    = data.row_fail;
    importId.value     = data.import_id;
    status.value       = data.row_fail > 0 ? 'partial' : 'success';
  }

  function reset() {
    status.value = 'idle';
  }

  return { status, successCount, failCount, importId, handleImport, reset };
}
```

```vue
<!-- components/CSVImporter.vue -->
<template>
  <div>
    <CSVBoxButton :licenseKey="licenseKey" :user="user" @onImport="handleImport">
      Import CSV
    </CSVBoxButton>

    <div v-if="status === 'success'" class="success">
      All {{ successCount }} rows imported.
    </div>
    <div v-else-if="status === 'partial'" class="warning">
      {{ successCount }} rows imported, {{ failCount }} rows had errors.
    </div>
    <div v-else-if="status === 'error'" class="error">
      Import failed. Please try again.
    </div>
  </div>
</template>

<script setup lang="ts">
import { CSVBoxButton } from '@csvbox/vuejs3';
import { useCSVBoxImport } from '@/composables/useCSVBoxImport';

const { status, successCount, failCount, handleImport } = useCSVBoxImport();
const licenseKey = 'YOUR_CSVBOX_LICENSE_KEY';
const user = { user_id: 'user_123' };
</script>
```

## Logging failures server-side

Log the `import_status` field from the webhook payload for monitoring:

```javascript
app.post('/webhook/csvbox', (req, res) => {
  const { import_id, import_status, row_success, row_fail } = req.body;

  if (import_status === 'Fail') {
    // All rows failed — alert your team
    console.error(`[csvbox] Import ${import_id} completely failed`);
    // alerting.send(`CSVBox import ${import_id} failed`);
  } else if (import_status === 'Partial') {
    // Some rows failed — log for review
    console.warn(
      `[csvbox] Import ${import_id} partial: ` +
      `${row_success} ok, ${row_fail} failed`
    );
  } else {
    console.log(`[csvbox] Import ${import_id} succeeded: ${row_success} rows`);
  }

  res.status(200).json({ received: true });
});
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| Can't tell if user cancelled vs. error | `result = false` covers both cancellation and errors | Show a neutral "cancelled or failed" message; add a retry button |
| `data.row_fail` is 0 but some rows are missing | Rows failed silently in the destination | Check the CSVBox dashboard import logs for row-level errors |
| `import_status` is `Partial` but callback says success | "Partial" means some rows succeeded — `result` is still `true` | Check `data.row_fail > 0` for partial state, not just `result` |

## Related docs

- [TypeScript Types for CSVBox Callbacks](csvbox-callback-types.md)
- [CSVBox Common Errors Reference](../help/csvbox-common-errors.md)
- [Add CSV Import to a React App](../guides/react-csv-import-csvbox.md)
