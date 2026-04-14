---
title: "Server-Side Validation for CSV Imports with CSVBox"
description: "Set up a validation endpoint that CSVBox calls after upload; return row-, cell-, or table-level errors that are shown back to the user for correction."
csvbox_features: ["server-side validation", "HTTP 211 response", "table error", "row error", "cell error"]
frameworks: ["Node.js", "Express", "Python", "FastAPI"]
tags: [csvbox, csv-import, server-side-validation, validation, webhook, backend]
---

# Server-Side Validation for CSV Imports with CSVBox

> Validate CSV rows against your live database before accepting the import — return detailed row- and cell-level errors that the user can fix inside the importer modal.

## What you'll build

A validation endpoint that CSVBox calls after the user uploads and maps their file. Your server checks rows against business rules (e.g., duplicate SKUs, unknown user IDs), then responds with an HTTP `211` and a list of errors. CSVBox displays these errors to the user for in-place correction before data is sent to the destination.

## Prerequisites

- csvbox.io account with a sheet and the **Server-Side Validation** URL configured
- Backend server reachable by CSVBox (use ngrok for local development)

## How it works

```
User uploads file
      ↓
CSVBox parses + maps columns
      ↓
CSVBox POSTs rows to YOUR validation endpoint
      ↓
   ┌──────────────────────────────────────────┐
   │ Your server validates rows               │
   │                                          │
   │  No errors?  → return HTTP 200           │
   │  Errors?     → return HTTP 211 + errors  │
   └──────────────────────────────────────────┘
      ↓                           ↓
CSVBox pushes data          CSVBox shows errors
to destination              to user for correction
```

## Step-by-step

### 1. Configure the validation URL in CSVBox dashboard

1. Open your sheet → **Advanced** (or **Validations** tab)
2. Enter your validation endpoint URL, e.g. `https://yourdomain.com/validate/csvbox`
3. Save

### 2. Understand the request payload

CSVBox POSTs the same JSON payload as a webhook. The `rows` array contains the mapped row data.

```json
{
  "import_id": 79418895,
  "sheet_id": 575,
  "sheet_name": "Products Import",
  "rows": [
    { "sku": "WGT-001", "name": "Widget A", "price": "9.99", "quantity": "50" },
    { "sku": "WGT-999", "name": "Widget B", "price": "abc",  "quantity": "10" }
  ],
  "custom_fields": { "user_id": "user_123" }
}
```

### 3. Build the validation endpoint (Node.js / Express)

```javascript
import express from 'express';
const app = express();
app.use(express.json());

app.post('/validate/csvbox', async (req, res) => {
  const { rows = [], custom_fields = {} } = req.body;
  const errors = [];

  for (let i = 0; i < rows.length; i++) {
    const row = rows[i];
    const rowNumber = i + 1; // CSVBox uses 1-based row numbers

    // Cell-level: validate that price is a number
    if (isNaN(parseFloat(row.price))) {
      errors.push({
        type: 'cell',
        row: rowNumber,
        column: 'price',          // must match CSVBox template column name (case-sensitive)
        message: `"${row.price}" is not a valid price`,
      });
    }

    // Row-level: check if SKU exists in your catalog
    const skuExists = await checkSKU(row.sku, custom_fields.user_id);
    if (!skuExists) {
      errors.push({
        type: 'row',
        row: rowNumber,
        message: `SKU "${row.sku}" does not exist in your catalog`,
      });
    }
  }

  // Check for duplicate SKUs within the upload (table-level check)
  const skus = rows.map(r => r.sku);
  const duplicates = skus.filter((sku, idx) => skus.indexOf(sku) !== idx);
  if (duplicates.length > 0) {
    errors.push({
      type: 'table',
      message: `Duplicate SKUs found: ${[...new Set(duplicates)].join(', ')}`,
    });
  }

  if (errors.length > 0) {
    // HTTP 211 tells CSVBox to show errors to the user
    return res.status(211).json(errors);
  }

  // HTTP 200 tells CSVBox to proceed to destination
  return res.status(200).json({ valid: true });
});

async function checkSKU(sku, userId) {
  // Replace with real DB lookup
  const validSKUs = ['WGT-001', 'WGT-002', 'WGT-003'];
  return validSKUs.includes(sku);
}

app.listen(3000);
```

### 4. Build the validation endpoint (Python / FastAPI)

```python
from fastapi import FastAPI
from fastapi.responses import JSONResponse
from pydantic import BaseModel
from typing import Any

app = FastAPI()


class CSVBoxValidationPayload(BaseModel):
    model_config = {"extra": "allow"}
    import_id: int
    rows: list[dict[str, Any]] = []
    custom_fields: dict[str, Any] = {}


@app.post("/validate/csvbox")
async def validate(payload: CSVBoxValidationPayload):
    errors = []
    user_id = payload.custom_fields.get("user_id")

    for i, row in enumerate(payload.rows):
        row_number = i + 1  # 1-based

        # Cell-level: price must be numeric
        price = row.get("price", "")
        try:
            float(price)
        except ValueError:
            errors.append({
                "type": "cell",
                "row": row_number,
                "column": "price",   # must match CSVBox column name, case-sensitive
                "message": f'"{price}" is not a valid price',
            })

        # Row-level: SKU must exist in catalog
        sku = row.get("sku", "")
        if not await sku_exists(sku, user_id):
            errors.append({
                "type": "row",
                "row": row_number,
                "message": f'SKU "{sku}" does not exist in your catalog',
            })

    if errors:
        # HTTP 211 → CSVBox shows errors in the importer UI
        return JSONResponse(status_code=211, content=errors)

    # HTTP 200 → CSVBox proceeds to destination
    return {"valid": True}


async def sku_exists(sku: str, user_id: str | None) -> bool:
    # Replace with real DB query
    return sku in {"WGT-001", "WGT-002", "WGT-003"}
```

### 5. Error types and display

| `type` | `row` required | `column` required | Display in importer |
|--------|---------------|-------------------|---------------------|
| `table` | No | No | Dismissible banner above the data grid |
| `row` | Yes (1-based) | No | Red badge on the row number; click to see message |
| `cell` | Yes (1-based) | Yes | Inline cell highlight with tooltip message |

> **Important:** The `column` value must exactly match the CSVBox template column name — not the original CSV header. It is case-sensitive.

## Full example — error response body

```json
[
  {
    "type": "table",
    "message": "File contains products from a discontinued category"
  },
  {
    "type": "row",
    "row": 3,
    "message": "SKU WGT-999 does not exist in your catalog"
  },
  {
    "type": "cell",
    "row": 5,
    "column": "email",
    "message": "Email address is already registered"
  }
]
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| CSVBox doesn't call the validation endpoint | Validation URL not saved in the dashboard | Check Sheet → Advanced → Server-Side Validation URL |
| Validation errors don't appear in the importer | Endpoint returned 200 instead of 211 | Return HTTP `211` (not 422 or 400) when you have errors to display |
| Cell error doesn't highlight | `column` value doesn't match template column name | Use the exact column name from the CSVBox template definition, case-sensitive |
| Endpoint times out | Database queries are too slow for large uploads | Add indexes to queried columns; or batch-check all SKUs in one query |
| Validation runs but rows are still accepted | No errors returned but endpoint returned 500 | Fix your endpoint to return 200 on success; 5xx causes CSVBox to skip validation and proceed |

## Related docs

- [Custom Row and Column Validation Functions](../snippets/csvbox-custom-validation-function.md)
- [Server-Side Validation — official docs](https://help.csvbox.io/advanced-installation/server-side-validation)
- [Receive CSVBox Data in Express.js](csvbox-webhook-nodejs.md)
