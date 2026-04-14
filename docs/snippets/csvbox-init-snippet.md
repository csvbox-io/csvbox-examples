---
title: "CSVBox Minimal Importer Init Snippet"
description: "The smallest possible working CSVBox setup — copy-paste ready for any JavaScript project."
csvbox_features: ["CSVBoxImporter constructor", "setUser", "openModal", "callback"]
frameworks: []
tags: [csvbox, csv-import, snippet, quickstart, minimal]
---

# CSVBox Minimal Importer Init Snippet

> The smallest working CSVBox setup — copy this, replace the license key, and you have a functioning CSV importer.

## What you'll build

A minimal CSVBox initialization that you can drop into any JavaScript project.

## Prerequisites

- csvbox.io account with a **License Key**

## Full example

### npm / ES Module

```javascript
import CSVBoxImporter from '@csvbox/csvboxjs';

const importer = new CSVBoxImporter(
  "YOUR_CSVBOX_LICENSE_KEY",
  {},
  function(result, data) {
    if (result) {
      console.log("Import succeeded:", data.row_success, "rows");
    } else {
      console.log("Import failed");
    }
  }
);

importer.setUser({ user_id: "user_123" });

// Call openModal() on a user action (click, etc.)
document.getElementById("import-btn").addEventListener("click", () => {
  importer.openModal();
});
```

Install:

```bash
npm install @csvbox/csvboxjs
```

### CDN / Script tag (no bundler)

```html
<script src="https://js.csvbox.io/script.js"></script>
<button id="import-btn">Import CSV</button>
<script>
  var importer = new CSVBoxImporter("YOUR_CSVBOX_LICENSE_KEY", {}, function(result, data) {
    if (result) {
      console.log(data.row_success + " rows imported");
    }
  });
  importer.setUser({ user_id: "user_123" });
  document.getElementById("import-btn").onclick = function() { importer.openModal(); };
</script>
```

### React

```tsx
import { CSVBoxButton } from '@csvbox/react';

function ImportButton() {
  return (
    <CSVBoxButton
      licenseKey="YOUR_CSVBOX_LICENSE_KEY"
      user={{ user_id: "user_123" }}
      onImport={(result, data) => {
        if (result) console.log(data.row_success + " rows imported");
      }}
    >
      Import CSV
    </CSVBoxButton>
  );
}
```

Install:

```bash
npm install @csvbox/react
```

### Vue 3

```vue
<template>
  <CSVBoxButton :licenseKey="licenseKey" :user="user" @onImport="onImport">
    Import CSV
  </CSVBoxButton>
</template>

<script setup>
import { CSVBoxButton } from '@csvbox/vuejs3';
const licenseKey = "YOUR_CSVBOX_LICENSE_KEY";
const user = { user_id: "user_123" };
function onImport(result, data) {
  if (result) console.log(data.row_success + " rows imported");
}
</script>
```

Install:

```bash
npm install @csvbox/vuejs3
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `CSVBoxImporter is not defined` | CDN script not loaded yet | Place `<script src="...">` before your init script |
| Modal opens but is blank | License key is invalid | Re-copy the key from the "Code" tab in your CSVBox sheet |
| `setUser` not called | `user_id` warning in console | Always call `importer.setUser({ user_id: "..." })` before `openModal()` |

## Related docs

- [Passing User Context via setUser()](csvbox-user-attributes.md)
- [TypeScript Types for Callbacks](csvbox-callback-types.md)
- [Add CSV Import to a React App](../guides/react-csv-import-csvbox.md)
