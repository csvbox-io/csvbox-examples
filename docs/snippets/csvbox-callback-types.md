---
title: "TypeScript Types for All CSVBox Callbacks and Data Objects"
description: "Complete TypeScript interface definitions for the CSVBox callback result, data object, rows array, and webhook payload."
csvbox_features: ["callback function", "data object", "rows", "column_mappings", "custom_fields"]
frameworks: ["TypeScript"]
tags: [csvbox, csv-import, typescript, types, interfaces, type-safety]
---

# TypeScript Types for All CSVBox Callbacks and Data Objects

> Copy-paste TypeScript interfaces for the CSVBox callback `data` object, webhook payload, and row types.

## What you'll build

A `csvbox.types.ts` file you can import across your project for full type safety when working with CSVBox callbacks and webhook payloads.

## Prerequisites

- TypeScript project with CSVBox integrated

## Full example

`types/csvbox.types.ts`:

```typescript
// ============================================================
// CSVBox TypeScript Types
// Source: research/csvbox-docs-summary.md
// ============================================================

/**
 * A single column mapping entry — maps a template column name
 * to the header the user chose from their CSV file.
 */
export interface CSVBoxColumnMapping {
  [templateColumnName: string]: string;
}

/**
 * User attributes passed to setUser() / the user prop.
 * user_id is required; all other fields are custom.
 */
export interface CSVBoxUser {
  user_id: string;
  [key: string]: string;
}

/**
 * A single imported row.
 * Keys are your CSVBox template column names.
 * _unmapped_data holds extra columns the user didn't map.
 * _dynamic_data holds values from dynamic columns.
 */
export interface CSVBoxRow {
  [columnName: string]: string;
  _unmapped_data?: Record<string, string>;
  _dynamic_data?: Record<string, string>;
}

/**
 * The `data` object passed to the onImport / callback function.
 * rows is only populated when "Send data in callback" is enabled on the sheet.
 */
export interface CSVBoxData {
  /** Number of rows successfully imported */
  row_success: number;
  /** Number of rows that failed validation */
  row_fail: number;
  /** Unique identifier for this import session */
  import_id: number;
  /** Internal ID of the sheet */
  sheet_id: number;
  /** Display name of the sheet */
  sheet_name: string;
  /** User attributes passed via setUser() */
  custom_fields: Record<string, string>;
  /** Row data — only present when "Send data in callback" is enabled */
  rows?: CSVBoxRow[];
  /** The user's column mapping decisions */
  column_mappings?: CSVBoxColumnMapping[];
}

/**
 * The CSVBox import callback signature.
 * result = true on success, false on failure or cancellation.
 */
export type CSVBoxCallback = (result: boolean, data: CSVBoxData) => void;

/**
 * Full webhook payload shape — POSTed to your server after each import.
 */
export interface CSVBoxWebhookPayload {
  import_id: number;
  sheet_id: number;
  sheet_name: string;
  /** e.g. "default", "staging", "production" */
  env_name: string;
  original_filename: string;
  /** e.g. "webhook", "google_sheets" */
  destination_type: string;
  row_count: number;
  row_success: number;
  row_fail: number;
  /** "Success" | "Partial" | "Fail" */
  import_status: 'Success' | 'Partial' | 'Fail';
  /** Unix timestamp (ms) */
  import_starttime: number;
  /** Unix timestamp (ms) */
  import_endtime: number;
  /** Download URL for the original uploaded file */
  raw_file: string;
  custom_fields: Record<string, string>;
  raw_columns: string[];
  column_mappings: CSVBoxColumnMapping[];
  rows: CSVBoxRow[];
}

/**
 * Server-side validation error — returned in the body of an HTTP 211 response.
 */
export type CSVBoxValidationError =
  | {
      type: 'table';
      message: string;
    }
  | {
      type: 'row';
      row: number;
      message: string;
    }
  | {
      type: 'cell';
      row: number;
      /** Must match the CSVBox template column name exactly (case-sensitive) */
      column: string;
      message: string;
    };
```

## Usage examples

### In a React component

```tsx
import { CSVBoxButton } from '@csvbox/react';
import type { CSVBoxData } from '../types/csvbox.types';

function ImportButton({ userId }: { userId: string }) {
  function handleImport(result: boolean, data: CSVBoxData) {
    if (result) {
      const { row_success, row_fail, import_id } = data;
      console.log(`Import ${import_id}: ${row_success} ok, ${row_fail} failed`);
    }
  }

  return (
    <CSVBoxButton
      licenseKey="YOUR_CSVBOX_LICENSE_KEY"
      user={{ user_id: userId }}
      onImport={handleImport}
    >
      Import CSV
    </CSVBoxButton>
  );
}
```

### In an Express.js webhook handler

```typescript
import type { Request, Response } from 'express';
import type { CSVBoxWebhookPayload, CSVBoxRow } from '../types/csvbox.types';

export async function handleCSVBoxWebhook(req: Request, res: Response) {
  const payload = req.body as CSVBoxWebhookPayload;

  const { import_id, rows, custom_fields } = payload;
  const userId = custom_fields.user_id;

  for (const row of rows) {
    await processRow(row, userId);
  }

  res.status(200).json({ received: true });
}

async function processRow(row: CSVBoxRow, userId: string) {
  // row keys are typed as string (column values are always strings from CSV)
  const email = row['email'];
  const name  = row['name'];
  console.log(name, email, userId);
}
```

### In a server-side validation endpoint

```typescript
import type { Request, Response } from 'express';
import type { CSVBoxWebhookPayload, CSVBoxValidationError } from '../types/csvbox.types';

export function validateCSVBox(req: Request, res: Response) {
  const { rows } = req.body as CSVBoxWebhookPayload;
  const errors: CSVBoxValidationError[] = [];

  rows.forEach((row, i) => {
    if (!row['email']?.includes('@')) {
      errors.push({
        type: 'cell',
        row: i + 1,
        column: 'email',
        message: 'Invalid email address',
      });
    }
  });

  if (errors.length > 0) {
    return res.status(211).json(errors);
  }
  return res.status(200).json({ valid: true });
}
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `data.rows` is typed as `undefined` | `rows` is optional (only present with "Send data in callback") | Use `data.rows ?? []` to safely default to empty array |
| Row value typed as `string` but you need `number` | All CSV values arrive as strings | Parse with `parseFloat(row['price'])` or `parseInt(row['quantity'], 10)` |
| `CSVBoxData` from `@csvbox/react` conflicts with your interface | Package may export its own types | Rename your local type: `import type { CSVBoxData as MyCSVBoxData }` |

## Related docs

- [CSVBox Minimal Init Snippet](csvbox-init-snippet.md)
- [Add CSV Import to a React App](../guides/react-csv-import-csvbox.md)
- [Server-Side Validation](../guides/csvbox-server-side-validation.md)
