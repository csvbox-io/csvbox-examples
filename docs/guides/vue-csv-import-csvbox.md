---
title: "CSV Import in Vue 3 with CSVBox"
description: "How to integrate the CSVBox importer into a Vue 3 app using the @csvbox/vuejs3 package."
csvbox_features: ["CSVBoxButton component", "onImport event", "setUser", "licenseKey prop"]
frameworks: ["Vue 3"]
tags: [csvbox, csv-import, excel-import, vue, vue3, vuejs]
---

# CSV Import in Vue 3 with CSVBox

> Add a guided CSV/Excel importer to your Vue 3 application with a single component and zero backend required.

## What you'll build

A Vue 3 component using `CSVBoxButton` from `@csvbox/vuejs3` that opens the CSVBox import modal when clicked. You'll handle the `onImport` event to react to successful and failed imports and display status feedback in the UI.

## Prerequisites

- csvbox.io account with a sheet configured and a **License Key**
- Vue 3 project (Vite, Vue CLI, or Nuxt 3)
- Node.js ≥ 14

## Step-by-step

### 1. Install the package

```bash
npm install @csvbox/vuejs3
```

### 2. Register the component globally (optional)

In `main.ts`:

```ts
import { createApp } from 'vue';
import App from './App.vue';
import { CSVBoxButton } from '@csvbox/vuejs3';

const app = createApp(App);
// Register globally so any component can use it
app.component('CSVBoxButton', CSVBoxButton);
app.mount('#app');
```

Or import it locally in each component (shown below).

### 3. Create an import component

`components/ImportButton.vue`:

```vue
<template>
  <div>
    <CSVBoxButton
      :licenseKey="licenseKey"
      :user="user"
      @onImport="handleImport"
    >
      Import CSV
    </CSVBoxButton>

    <p v-if="status === 'success'" class="text-green-600">
      {{ rowCount }} rows imported successfully.
    </p>
    <p v-else-if="status === 'error'" class="text-red-600">
      Import failed. Please try again.
    </p>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { CSVBoxButton } from '@csvbox/vuejs3';

// Props
const props = defineProps<{
  userId: string;
}>();

const licenseKey = 'YOUR_CSVBOX_LICENSE_KEY';

// Build user object — user_id is required
const user = {
  user_id: props.userId,
};

// Import state
const status = ref<'idle' | 'success' | 'partial' | 'error'>('idle');
const rowCount = ref(0);

function handleImport(result: boolean, data: any) {
  if (result) {
    rowCount.value = data.row_success;
    status.value = data.row_fail > 0 ? 'partial' : 'success';
  } else {
    status.value = 'error';
  }
}
</script>
```

### 4. Use the component in a page

`views/DataImportPage.vue`:

```vue
<template>
  <main>
    <h1>Import Your Data</h1>
    <p>Upload a CSV or Excel file to get started.</p>
    <ImportButton :userId="currentUserId" />
  </main>
</template>

<script setup lang="ts">
import ImportButton from '@/components/ImportButton.vue';

// Replace with your auth composable
const currentUserId = 'user_demo_001';
</script>
```

### 5. Pass custom user metadata

Add any key-value pairs alongside `user_id` — they appear in the webhook payload under `custom_fields`.

```vue
<script setup lang="ts">
import { computed } from 'vue';
import { useAuthStore } from '@/stores/auth';

const auth = useAuthStore();

const user = computed(() => ({
  user_id: auth.userId,        // required
  plan: auth.plan,             // custom field
  org_id: auth.orgId,         // custom field
}));
</script>
```

## Full example

`components/CSVImporter.vue` — complete, self-contained:

```vue
<template>
  <div class="csv-importer">
    <CSVBoxButton
      :licenseKey="licenseKey"
      :user="user"
      @onImport="handleImport"
    >
      <span v-if="loading">Opening importer…</span>
      <span v-else>Import CSV / Excel</span>
    </CSVBoxButton>

    <!-- Success state -->
    <div v-if="importResult === 'success'" class="result success">
      <strong>Import complete.</strong>
      {{ successCount }} rows imported successfully.
      <span v-if="failCount > 0">{{ failCount }} rows had errors and were skipped.</span>
    </div>

    <!-- Error state -->
    <div v-else-if="importResult === 'error'" class="result error">
      <strong>Import failed.</strong>
      Please check your file format and try again.
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { CSVBoxButton } from '@csvbox/vuejs3';

interface CSVBoxData {
  row_success: number;
  row_fail: number;
  import_id: number;
  sheet_name: string;
  custom_fields: Record<string, string>;
}

const props = defineProps<{
  userId: string;
  userPlan?: string;
}>();

const licenseKey = 'YOUR_CSVBOX_LICENSE_KEY';

// user object passed to CSVBox — user_id is mandatory
const user = computed(() => ({
  user_id: props.userId,
  ...(props.userPlan ? { plan: props.userPlan } : {}),
}));

const loading = ref(false);
const importResult = ref<'idle' | 'success' | 'error'>('idle');
const successCount = ref(0);
const failCount = ref(0);

function handleImport(result: boolean, data: CSVBoxData) {
  loading.value = false;
  if (result) {
    successCount.value = data.row_success;
    failCount.value = data.row_fail;
    importResult.value = 'success';
    // Emit up to parent if needed
  } else {
    importResult.value = 'error';
  }
}
</script>

<style scoped>
.csv-importer { display: flex; flex-direction: column; gap: 0.75rem; }
.result { padding: 0.75rem; border-radius: 4px; }
.result.success { background: #d1fae5; color: #065f46; }
.result.error   { background: #fee2e2; color: #991b1b; }
</style>
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `CSVBoxButton is not defined` | Component not imported or registered | Import locally: `import { CSVBoxButton } from '@csvbox/vuejs3'` |
| Event handler never fires | Event name is `onImport`, not `import` | Use `@onImport="handleImport"` — the leading `on` is required |
| Modal opens but user prop not sent | `user` object missing `user_id` key | Always include `user_id`: `{ user_id: "your-user-id" }` |
| Works in dev, fails in production | License key missing in production env | Set `VITE_CSVBOX_LICENSE_KEY` in your production env and reference it via `import.meta.env.VITE_CSVBOX_LICENSE_KEY` |

## Related docs

- [Official CSVBox Vue 3 adapter](https://github.com/csvbox-io/vue3-adapter)
- [Add CSV Import to a React App](react-csv-import-csvbox.md)
- [Receive CSVBox Data in Express.js](csvbox-webhook-nodejs.md)
