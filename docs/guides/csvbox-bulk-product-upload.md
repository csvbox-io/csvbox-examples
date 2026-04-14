---
title: "Bulk Product Upload for E-Commerce with CSVBox"
description: "Build a product import workflow for an e-commerce app — template design, validation rules, webhook handling, and database insertion."
csvbox_features: ["sheet template", "column types", "required columns", "webhook destination", "server-side validation"]
frameworks: ["Node.js", "Express", "React"]
tags: [csvbox, csv-import, ecommerce, bulk-upload, product-import, webhook]
---

# Bulk Product Upload for E-Commerce with CSVBox

> Give merchants a guided CSV importer for bulk product uploads — with column validation, SKU duplicate detection, and automatic database insertion.

## What you'll build

An end-to-end product import feature:
1. A CSVBox sheet template with product-specific columns and validation rules
2. A React import button on the merchant dashboard
3. An Express.js webhook that receives products and upserts them to a database

## Prerequisites

- csvbox.io account
- React front-end (merchant dashboard)
- Node.js / Express back-end
- Database (the examples use PostgreSQL-style pseudo-queries; adapt to your DB)

## Step-by-step

### 1. Design the sheet template in the dashboard

In CSVBox, create a new sheet called "Product Import" with these columns:

| Column Name | Type | Required | Notes |
|-------------|------|----------|-------|
| `sku` | text | Yes | Unique product identifier |
| `name` | text | Yes | Product display name |
| `description` | text | No | Long description |
| `price` | number | Yes | Sale price |
| `compare_at_price` | number | No | Original price (for sale badge) |
| `quantity` | number | Yes | Inventory count |
| `category` | list | Yes | Values: Electronics, Clothing, Home, Sports |
| `image_url` | text | No | Public URL for product image |
| `weight_kg` | number | No | Shipping weight |
| `is_active` | boolean | No | true/false, yes/no, 1/0 |

Set **Matching Keywords** on `sku` to `["product_id", "item_code", "item_sku"]` so common variations auto-map.

### 2. Add the import button to your React dashboard

```tsx
import { useState } from 'react';
import { CSVBoxButton } from '@csvbox/react';

interface ImportData {
  row_success: number;
  row_fail: number;
  import_id: number;
}

interface Props {
  merchantId: string;
  storeId: string;
}

export function ProductImportButton({ merchantId, storeId }: Props) {
  const [result, setResult] = useState<{ success: number; fail: number } | null>(null);

  function handleImport(ok: boolean, data: ImportData) {
    if (ok) {
      setResult({ success: data.row_success, fail: data.row_fail });
    } else {
      alert('Import failed. Please check your file and try again.');
    }
  }

  return (
    <div>
      <CSVBoxButton
        licenseKey="YOUR_CSVBOX_LICENSE_KEY"
        user={{
          user_id: merchantId,  // required
          store_id: storeId,    // custom field — arrives in webhook custom_fields
        }}
        onImport={handleImport}
      >
        Bulk Upload Products
      </CSVBoxButton>

      {result && (
        <p>
          {result.success} products imported.
          {result.fail > 0 && ` ${result.fail} rows had errors.`}
        </p>
      )}
    </div>
  );
}
```

### 3. Set up server-side validation (optional but recommended)

Configure a validation endpoint in the CSVBox dashboard to catch business-rule violations before data reaches the database.

```javascript
// Express route: POST /validate/products
app.post('/validate/products', async (req, res) => {
  const { rows = [], custom_fields = {} } = req.body;
  const storeId = custom_fields.store_id;
  const errors = [];

  const skus = rows.map(r => r.sku);

  // Check for duplicate SKUs within the upload
  const duplicateSKUs = skus.filter((sku, i) => skus.indexOf(sku) !== i);
  if (duplicateSKUs.length > 0) {
    errors.push({
      type: 'table',
      message: `Duplicate SKUs in file: ${[...new Set(duplicateSKUs)].join(', ')}`,
    });
  }

  // Check for SKU conflicts in the database
  for (let i = 0; i < rows.length; i++) {
    const row = rows[i];
    const exists = await productExistsInStore(row.sku, storeId);
    if (exists) {
      errors.push({
        type: 'row',
        row: i + 1,
        message: `SKU "${row.sku}" already exists. It will be updated, not duplicated.`,
      });
    }

    // Validate price range
    const price = parseFloat(row.price);
    if (!isNaN(price) && price <= 0) {
      errors.push({
        type: 'cell',
        row: i + 1,
        column: 'price',
        message: 'Price must be greater than 0',
      });
    }
  }

  if (errors.length > 0) {
    return res.status(211).json(errors);
  }
  return res.status(200).json({ valid: true });
});

async function productExistsInStore(sku, storeId) {
  // Replace with real DB query
  return false;
}
```

### 4. Handle the webhook and upsert products

```javascript
// Express route: POST /webhook/products
app.post('/webhook/products', async (req, res) => {
  const { import_id, rows = [], custom_fields = {}, import_status } = req.body;

  if (!import_id) {
    return res.status(400).json({ error: 'Invalid payload' });
  }

  const storeId = custom_fields.store_id;
  const merchantId = custom_fields.user_id;

  console.log(
    `[products] import=${import_id} store=${storeId} merchant=${merchantId} ` +
    `rows=${rows.length} status=${import_status}`
  );

  const results = await Promise.allSettled(
    rows.map(row => upsertProduct(row, storeId))
  );

  const failed = results.filter(r => r.status === 'rejected');
  if (failed.length) {
    console.error(`[products] ${failed.length} upserts failed`);
  }

  return res.status(200).json({
    received: true,
    upserted: rows.length - failed.length,
    failed: failed.length,
  });
});

async function upsertProduct(row, storeId) {
  // Map CSVBox column names to your DB schema
  const product = {
    sku:              row.sku,
    name:             row.name,
    description:      row.description || null,
    price:            parseFloat(row.price),
    compare_at_price: row.compare_at_price ? parseFloat(row.compare_at_price) : null,
    quantity:         parseInt(row.quantity, 10),
    category:         row.category,
    image_url:        row.image_url || null,
    weight_kg:        row.weight_kg ? parseFloat(row.weight_kg) : null,
    is_active:        ['true', '1', 'yes', 'y', 'on', 'enabled'].includes(
                        String(row.is_active).toLowerCase()
                      ),
    store_id:         storeId,
  };

  // Example: upsert by SKU + store_id
  // await db.query(
  //   `INSERT INTO products (...) VALUES (...)
  //    ON CONFLICT (sku, store_id) DO UPDATE SET ...`,
  //   [product.sku, product.name, ...]
  // );

  console.log('Upsert product:', product.sku, product.name);
}
```

## Full example

```
e-commerce-app/
├── frontend/
│   └── components/
│       └── ProductImportButton.tsx  ← React import button
├── backend/
│   ├── routes/
│   │   ├── validate-products.js    ← CSVBox calls this before accepting
│   │   └── webhook-products.js     ← CSVBox calls this after accepting
│   └── server.js
└── csvbox-sheet-config.md          ← Document your template column names
```

CSVBox sheet settings:
- **License Key**: `YOUR_CSVBOX_LICENSE_KEY`
- **Destination URL** (Webhook): `https://yourdomain.com/webhook/products`
- **Validation URL**: `https://yourdomain.com/validate/products`

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `parseFloat(row.price)` returns `NaN` | User uploaded a price with currency symbol (e.g. `$9.99`) | Add a Data Transform to strip non-numeric characters from `price` before it reaches the webhook |
| `is_active` values not parsed correctly | Booleans arrive as strings (`"true"`, `"1"`, `"yes"`) | Normalise with `['true','1','yes','y','on','enabled'].includes(str.toLowerCase())` |
| Duplicate SKUs silently overwrite data | No duplicate check before upsert | Add server-side validation to warn merchants about overwrites before they confirm |
| Large catalog (10k+ rows) times out | DB inserts are sequential | Use `Promise.allSettled` for parallel inserts or batch-insert with multi-value SQL |

## Related docs

- [CRM Contact Import](csvbox-crm-contact-import.md)
- [Server-Side Validation](csvbox-server-side-validation.md)
- [Receive CSVBox Data in Express.js](csvbox-webhook-nodejs.md)
- [Add CSV Import to a React App](react-csv-import-csvbox.md)
