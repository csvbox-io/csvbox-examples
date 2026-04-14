---
title: "Passing User Context to CSVBox via setUser()"
description: "How to pass user ID and custom metadata to CSVBox so imports are tagged per-user in webhook payloads and the dashboard."
csvbox_features: ["setUser", "user_id", "custom_fields", "webhook payload"]
frameworks: []
tags: [csvbox, csv-import, setUser, user-context, multi-user, custom-fields]
---

# Passing User Context to CSVBox via setUser()

> Tag every import with the current user's identity and custom metadata — so your webhook receives `user_id` and any other attributes you need.

## What you'll build

Patterns for calling `setUser()` with the correct structure across different framework integrations. The user object appears in the webhook payload under `custom_fields`.

## Prerequisites

- csvbox.io account with a sheet configured
- Any CSVBox SDK (`@csvbox/csvboxjs`, `@csvbox/react`, `@csvbox/vuejs3`, `@csvbox/angular`)

## Full example

### Vanilla JS / CSVBoxImporter

```javascript
const importer = new CSVBoxImporter("YOUR_CSVBOX_LICENSE_KEY", {}, callback);

// Minimal — user_id is required
importer.setUser({ user_id: "user_abc123" });

// With custom fields — any key-value pairs you want
importer.setUser({
  user_id:    "user_abc123",   // required
  plan:       "pro",
  org_id:     "org_42",
  email:      "user@example.com",
  account_type: "admin",
});

importer.openModal();
```

### React — CSVBoxButton user prop

```tsx
import { CSVBoxButton } from '@csvbox/react';
import { useAuth } from './auth';  // your auth hook

function ImportButton() {
  const { user } = useAuth();

  return (
    <CSVBoxButton
      licenseKey="YOUR_CSVBOX_LICENSE_KEY"
      user={{
        user_id:  user.id,          // required
        email:    user.email,
        plan:     user.plan,
        org_id:   user.organizationId,
      }}
      onImport={(result, data) => {
        // data.custom_fields.user_id === user.id
        // data.custom_fields.org_id  === user.organizationId
        console.log("Imported by:", data.custom_fields.user_id);
      }}
    >
      Import CSV
    </CSVBoxButton>
  );
}
```

### Vue 3

```vue
<script setup lang="ts">
import { computed } from 'vue';
import { CSVBoxButton } from '@csvbox/vuejs3';
import { useCurrentUser } from '@/composables/useCurrentUser';

const { currentUser } = useCurrentUser();

// Compute user object reactively — updates when auth state changes
const csvboxUser = computed(() => ({
  user_id:   currentUser.value.id,       // required
  plan:      currentUser.value.plan,
  workspace: currentUser.value.workspaceId,
}));
</script>

<template>
  <CSVBoxButton
    licenseKey="YOUR_CSVBOX_LICENSE_KEY"
    :user="csvboxUser"
    @onImport="handleImport"
  >
    Import CSV
  </CSVBoxButton>
</template>
```

### Angular

```typescript
import { Component, OnInit } from '@angular/core';
import { AuthService } from '../auth/auth.service';

@Component({ ... })
export class ImportComponent implements OnInit {
  licenseKey = 'YOUR_CSVBOX_LICENSE_KEY';
  csvboxUser: Record<string, string> = {};

  constructor(private auth: AuthService) {}

  ngOnInit() {
    const u = this.auth.currentUser;
    this.csvboxUser = {
      user_id: u.id,       // required
      email:   u.email,
      role:    u.role,
    };
  }
}
```

## What appears in the webhook payload

All fields from `setUser()` / the `user` prop appear in the webhook payload under `custom_fields`:

```json
{
  "import_id": 79418895,
  "sheet_name": "Products Import",
  "row_success": 42,
  "custom_fields": {
    "user_id": "user_abc123",
    "plan": "pro",
    "org_id": "org_42",
    "email": "user@example.com"
  },
  "rows": [...]
}
```

Read them in your webhook handler:

```javascript
app.post('/webhook/csvbox', (req, res) => {
  const { custom_fields } = req.body;
  const userId = custom_fields.user_id;
  const orgId  = custom_fields.org_id;
  const plan   = custom_fields.plan;

  console.log(`Import by user=${userId} org=${orgId} plan=${plan}`);

  res.status(200).json({ received: true });
});
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `user_id` warning in console | `setUser()` not called, or called without `user_id` | Always include `user_id` in the user object before calling `openModal()` |
| `custom_fields` is empty in webhook | `setUser()` called with an empty object | Pass at minimum `{ user_id: "..." }` |
| User attributes not updated between imports | `setUser()` was called once at init, but user changed | Call `setUser()` again (or update the React `user` prop) before opening the modal |
| Custom fields contain sensitive data | PII in webhook payloads can be a compliance issue | Avoid passing passwords, SSNs, or full credit card numbers via `custom_fields` |

## Related docs

- [CSVBox Minimal Init Snippet](csvbox-init-snippet.md)
- [TypeScript Types for CSVBox Callbacks](csvbox-callback-types.md)
- [Receive CSVBox Data in Express.js](../guides/csvbox-webhook-nodejs.md)
