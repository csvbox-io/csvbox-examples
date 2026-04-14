---
title: "Add Computed Fields to CSV Imports with CSVBox Virtual Columns"
description: "Use CSVBox virtual columns to compute new fields from uploaded data using JavaScript — merge names, normalize dates, convert currencies."
csvbox_features: ["virtual columns", "csvbox.row", "JavaScript snippet"]
frameworks: []
tags: [csvbox, csv-import, virtual-columns, computed-fields, data-transformation]
---

# Add Computed Fields to CSV Imports with CSVBox Virtual Columns

> Compute new fields from uploaded CSV data inside CSVBox — without any extra server processing.

## What you'll build

Virtual column snippets configured in the CSVBox dashboard that derive new field values from existing columns for each imported row. Examples cover name merging, date normalization, and field concatenation.

## Prerequisites

- csvbox.io account with a sheet configured
- Access to the CSVBox dashboard (Sheet → Columns → Add Virtual Column)

## How virtual columns work

A **Virtual Column** is a column you add to your CSVBox sheet that is **not** expected in the user's uploaded file. Instead, its value is computed by a JavaScript snippet that runs against each row after the user submits the file.

The snippet has access to `csvbox.row["column_name"]` to read any mapped column value. The return value of the snippet becomes the virtual column's value for that row.

Virtual columns appear in the webhook payload and callback data alongside regular columns.

## Step-by-step

### 1. Add a virtual column in the dashboard

1. Open your sheet in the CSVBox dashboard
2. Go to the **Columns** tab
3. Click **Add Virtual Column**
4. Give the virtual column a name (e.g. `full_name`)
5. Write your JavaScript snippet in the code editor
6. Save

### 2. Merge first and last name

Virtual column name: `full_name`

Reads `first_name` and `last_name` from the uploaded row:

```javascript
return csvbox.row["first_name"] + ' ' + csvbox.row["last_name"];
```

The resulting `full_name` field appears in every row in the webhook payload:

```json
{
  "first_name": "Alice",
  "last_name": "Smith",
  "full_name": "Alice Smith"
}
```

### 3. Normalize a date to UTC

Virtual column name: `order_date_utc`

```javascript
var date = new Date(csvbox.row["order_date"]);
return date.toUTCString();
```

### 4. Build a composite ID

Virtual column name: `composite_id`

```javascript
return csvbox.row["country_code"] + '-' + csvbox.row["customer_id"];
```

### 5. Classify a value

Virtual column name: `price_tier`

```javascript
var price = parseFloat(csvbox.row["price"]);
if (price < 10)  return 'budget';
if (price < 100) return 'mid';
return 'premium';
```

### 6. Currency conversion (with a loaded library)

Virtual column name: `price_gbp`

If you've loaded a currency conversion library in the dashboard's script settings:

```javascript
return fx.convert(csvbox.row["price_usd"], { from: "USD", to: "GBP" });
```

## Full example

Sheet template: employee import with `first_name`, `last_name`, `hire_date`, `salary_usd` columns plus three virtual columns.

**Virtual column 1: `full_name`**

```javascript
// Combine first and last name, handle missing values gracefully
var first = (csvbox.row["first_name"] || '').trim();
var last  = (csvbox.row["last_name"]  || '').trim();
if (!first && !last) return '';
return [first, last].filter(Boolean).join(' ');
```

**Virtual column 2: `hire_date_iso`**

```javascript
// Parse the hire date and return ISO 8601 format (YYYY-MM-DD)
try {
  var d = new Date(csvbox.row["hire_date"]);
  if (isNaN(d.getTime())) return '';
  // getUTCFullYear/Month/Date to avoid timezone shifts
  var yyyy = d.getUTCFullYear();
  var mm   = String(d.getUTCMonth() + 1).padStart(2, '0');
  var dd   = String(d.getUTCDate()).padStart(2, '0');
  return yyyy + '-' + mm + '-' + dd;
} catch (e) {
  return '';
}
```

**Virtual column 3: `salary_tier`**

```javascript
// Classify salary into bands
var salary = parseFloat(csvbox.row["salary_usd"]);
if (isNaN(salary))   return 'unknown';
if (salary < 50000)  return 'band_1';
if (salary < 100000) return 'band_2';
if (salary < 200000) return 'band_3';
return 'band_4';
```

Resulting webhook row:

```json
{
  "first_name":    "Alice",
  "last_name":     "Smith",
  "hire_date":     "2024-03-15",
  "salary_usd":    "85000",
  "full_name":     "Alice Smith",
  "hire_date_iso": "2024-03-15",
  "salary_tier":   "band_2"
}
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| Virtual column value is empty for all rows | Column name in snippet has a typo | Check the exact column names in the sheet's Columns tab; `csvbox.row` keys are case-sensitive |
| `new Date()` returns `Invalid Date` | Date format in the uploaded file doesn't match what JS can parse | Add input format handling or normalise the date column with a Data Transform first |
| Virtual column not in webhook payload | Virtual column not saved, or sheet not republished | Re-save the sheet in the dashboard after adding virtual columns |
| Snippet causes an error for some rows | Missing column value causes a `TypeError` | Guard with `|| ''` or null checks: `var val = csvbox.row["col"] || '';` |

## Related docs

- [Transform CSV Data with Data Transforms](csvbox-data-transforms.md)
- [Inject Dynamic Columns at Runtime](csvbox-dynamic-columns.md)
- [Virtual Columns — official docs](https://help.csvbox.io/advanced-installation/virtual-columns)
