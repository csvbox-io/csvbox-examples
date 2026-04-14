---
title: "Inject Dynamic Columns into CSVBox at Runtime"
description: "Use setDynamicColumns() to add user-specific or context-specific columns to the CSVBox template on the fly, without modifying the dashboard."
csvbox_features: ["setDynamicColumns", "column_name", "display_label", "type", "validators", "required"]
frameworks: []
tags: [csvbox, csv-import, dynamic-columns, multi-tenant, runtime-columns]
---

# Inject Dynamic Columns into CSVBox at Runtime

> Add custom columns to the CSVBox importer programmatically — without touching the dashboard — using `setDynamicColumns()`.

## What you'll build

An importer that injects extra columns at runtime based on the current user's context (e.g., department names from an API, custom product attributes per tenant). The extra columns appear in the column mapping step alongside your base template columns.

## Prerequisites

- csvbox.io account with a base sheet configured
- CSVBox SDK installed (`@csvbox/csvboxjs`, `@csvbox/react`, or CDN)
- An API or data source that provides the dynamic column definitions

## Step-by-step

### 1. Call `setDynamicColumns()` before `openModal()`

Dynamic columns must be set **before** you open the modal. Pass an array of column definition objects:

```javascript
import CSVBoxImporter from '@csvbox/csvboxjs';

const importer = new CSVBoxImporter("YOUR_CSVBOX_LICENSE_KEY", {}, callback);
importer.setUser({ user_id: "user_123" });

// Inject columns before opening
importer.setDynamicColumns([
  { column_name: "department" },
  { column_name: "cost_center" },
]);

importer.openModal();
```

### 2. Configure each column

Each column definition supports these properties:

```javascript
importer.setDynamicColumns([
  {
    column_name: "department",          // required — internal key used in webhook rows
    display_label: "Department",        // label shown in the importer UI (defaults to column_name)
    info_hint: "e.g. Engineering",      // tooltip for the user during column mapping
    matching_keywords: ["dept", "team"], // alternate header names for auto-mapping
    type: "list",                        // text | number | list
    validators: {
      values: ["Engineering", "Sales", "HR", "Finance"]  // required when type is "list"
    },
    default_value: "Engineering",       // pre-fills blank cells
    position: 3,                         // display order in the mapping UI
    required: true                       // user must map this column
  }
]);
```

### 3. Load column definitions from an API

Fetch the columns from your backend before opening the modal:

```javascript
async function openImporter(userId, tenantId) {
  // Fetch this tenant's custom attribute columns
  const response = await fetch(`/api/tenants/${tenantId}/import-columns`);
  const { columns } = await response.json();

  const importer = new CSVBoxImporter("YOUR_CSVBOX_LICENSE_KEY", {}, handleImport);
  importer.setUser({ user_id: userId, tenant_id: tenantId });

  // Map API response to CSVBox column format
  const dynamicColumns = columns.map(col => ({
    column_name: col.key,
    display_label: col.label,
    type: col.type,
    required: col.required,
    ...(col.options ? { validators: { values: col.options } } : {}),
  }));

  importer.setDynamicColumns(dynamicColumns);
  importer.openModal();
}
```

### 4. Access dynamic column values in the webhook

Dynamic column data arrives in the webhook `rows` array alongside static template columns:

```json
{
  "rows": [
    {
      "name": "Alice",
      "email": "alice@example.com",
      "department": "Engineering",
      "cost_center": "CC-101",
      "_unmapped_data": {}
    }
  ]
}
```

## Full example

```javascript
import CSVBoxImporter from '@csvbox/csvboxjs';

/**
 * Opens the CSVBox importer with columns specific to a tenant.
 *
 * @param {string} userId    - ID of the logged-in user
 * @param {string} tenantId  - Tenant ID for multi-tenant apps
 */
async function openTenantImporter(userId, tenantId) {
  function handleImport(result, data) {
    if (result) {
      console.log(`Import complete: ${data.row_success} rows`);
      data.rows?.forEach(row => {
        // row.department and row.cost_center are the dynamic column values
        console.log(row.name, row.email, row.department, row.cost_center);
      });
    } else {
      console.error("Import failed");
    }
  }

  const importer = new CSVBoxImporter(
    "YOUR_CSVBOX_LICENSE_KEY",
    {},
    handleImport
  );

  importer.setUser({
    user_id: userId,
    tenant_id: tenantId,
  });

  // Define columns based on tenant configuration
  // In production: fetch these from your API
  const tenantColumns = [
    {
      column_name: "department",
      display_label: "Department",
      info_hint: "Select the employee's department",
      type: "list",
      validators: {
        values: ["Engineering", "Sales", "HR", "Finance", "Operations"],
      },
      required: true,
      position: 3,
    },
    {
      column_name: "cost_center",
      display_label: "Cost Center",
      info_hint: "e.g. CC-101",
      type: "text",
      matching_keywords: ["cc", "cost center", "cost_centre"],
      required: false,
      position: 4,
    },
    {
      column_name: "employee_level",
      display_label: "Level",
      type: "list",
      validators: {
        values: ["L1", "L2", "L3", "L4", "L5"],
      },
      default_value: "L1",
      required: false,
      position: 5,
    },
  ];

  importer.setDynamicColumns(tenantColumns);
  importer.openModal();
}

// Usage
document.getElementById("import-btn").addEventListener("click", () => {
  openTenantImporter("user_abc123", "tenant_xyz");
});
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| Dynamic columns don't appear in the mapping step | `setDynamicColumns()` called after `openModal()` | Always call `setDynamicColumns()` before `openModal()` |
| Column `type: "list"` shows no options | `validators.values` array not set | For `type: "list"`, always include `validators: { values: [...] }` |
| `column_name` with spaces causes issues | Column names with spaces can be awkward in JSON keys | Use `snake_case` for `column_name` and set a readable `display_label` |
| Dynamic column values missing from webhook | Column was marked `required: false` and user left it unmapped | Handle missing keys gracefully in your webhook handler |

## Related docs

- [Add Computed Fields with Virtual Columns](csvbox-virtual-columns.md)
- [Capture Unmapped Columns](csvbox-unmapped-columns.md)
- [Inject Dynamic Columns — official docs](https://help.csvbox.io/advanced-installation/dynamic-columns)
