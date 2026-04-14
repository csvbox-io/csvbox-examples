---
title: "Transform CSV Data Before Import with CSVBox Data Transforms"
description: "Write row and column JavaScript transform snippets in the CSVBox dashboard to clean, normalize, or enrich data before it reaches your destination."
csvbox_features: ["data transforms", "row transform", "column transform", "csvbox.row"]
frameworks: []
tags: [csvbox, csv-import, data-transforms, data-cleaning, normalization]
---

# Transform CSV Data Before Import with CSVBox Data Transforms

> Clean, normalize, and enrich CSV data inside CSVBox before rows reach your destination — no extra preprocessing step on your server.

## What you'll build

Row and Column Transform snippets configured in the CSVBox dashboard that run against each imported row. Examples cover name merging, email normalization, date formatting, and numeric sanitization.

## Prerequisites

- csvbox.io account with a sheet configured
- Access to the CSVBox dashboard (Sheet → Data Transforms)

## How it works

Transforms are JavaScript snippets you write in the dashboard under **Sheet → Data Transforms → Add Transforms**.

- **Row Transform** — runs once per row; can read any column in the row; the returned value is written to the target column.
- **Column Transform** — runs once per cell in a specific column; `csvbox.row["col_name"]` holds the current cell value.

Both types use the `csvbox.row` object to access column values.

## Step-by-step

### 1. Navigate to Data Transforms in the dashboard

1. Open your sheet in the CSVBox dashboard
2. Click **Data Transforms** tab
3. Click **Add Transform**
4. Choose **Row Transform** or **Column Transform**
5. Select the target column (the column whose value will be overwritten with the return value)
6. Write your JavaScript snippet
7. Save

### 2. Row Transform — merge first and last name

Reads `first_name` and `last_name` columns; writes the merged value to `full_name`.

```javascript
// Combine first_name + last_name into full_name
try {
  return csvbox.row["first_name"] + ' ' + csvbox.row["last_name"];
} catch (err) {
  return 'error: ' + err.name + ' | ' + err.message;
}
```

### 3. Column Transform — normalize email to lowercase

Target column: `email`

```javascript
// Lowercase and trim the email address
return csvbox.row["email"].toLowerCase().trim();
```

### 4. Column Transform — sanitize a price field

Target column: `price`

```javascript
// Strip currency symbols and commas, keep two decimal places
var raw = csvbox.row["price"];
var numeric = parseFloat(raw.replace(/[^0-9.]/g, ''));
if (isNaN(numeric)) {
  return '0.00';
}
return numeric.toFixed(2);
```

### 5. Row Transform — normalize a date to ISO format

Target column: `order_date`

```javascript
// Parse various date formats and return ISO 8601 date string
try {
  var date = new Date(csvbox.row["order_date"]);
  if (isNaN(date.getTime())) {
    return '';
  }
  return date.toISOString().split('T')[0]; // YYYY-MM-DD
} catch (err) {
  return '';
}
```

### 6. Column Transform — uppercase a status field

Target column: `status`

```javascript
// Normalize status values to uppercase
return csvbox.row["status"].toUpperCase().trim();
```

## Full example — all transforms for a contacts sheet

Assume a sheet with columns: `first_name`, `last_name`, `full_name`, `email`, `phone`, `signup_date`, `status`.

**Transform 1: Merge name** (Row Transform → target: `full_name`)

```javascript
try {
  var first = (csvbox.row["first_name"] || '').trim();
  var last  = (csvbox.row["last_name"]  || '').trim();
  return [first, last].filter(Boolean).join(' ');
} catch (err) {
  return '';
}
```

**Transform 2: Normalize email** (Column Transform → target: `email`)

```javascript
try {
  return csvbox.row["email"].toLowerCase().trim();
} catch (err) {
  return csvbox.row["email"];
}
```

**Transform 3: Format phone** (Column Transform → target: `phone`)

```javascript
// Strip everything except digits and leading +
try {
  return csvbox.row["phone"].replace(/[^\d+]/g, '');
} catch (err) {
  return csvbox.row["phone"];
}
```

**Transform 4: Parse signup date** (Column Transform → target: `signup_date`)

```javascript
try {
  var d = new Date(csvbox.row["signup_date"]);
  return isNaN(d.getTime()) ? '' : d.toISOString().split('T')[0];
} catch (err) {
  return '';
}
```

**Transform 5: Normalize status** (Column Transform → target: `status`)

```javascript
var valid = ['active', 'inactive', 'pending', 'suspended'];
var normalized = (csvbox.row["status"] || '').toLowerCase().trim();
return valid.includes(normalized) ? normalized : 'pending';
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| Transform doesn't run | Transform not saved, or target column name typo | Check the dashboard; column name is case-sensitive and must match the template column name |
| `csvbox.row["col"]` returns `undefined` | Column name has a typo or the column doesn't exist in the template | Verify column names in the sheet's Columns tab |
| Transform overwrites the wrong column | Target column set incorrectly in the dashboard | Double-check which column is set as the output target in the transform configuration |
| `try/catch` swallows errors silently | Error returned as empty string instead of logging | Add `console.log(err)` inside `catch` during development to see errors in the CSVBox transform debugger |

## Related docs

- [Data Transforms — official docs](https://help.csvbox.io/advanced-installation/data-transforms)
- [Add Computed Fields with Virtual Columns](csvbox-virtual-columns.md)
- [Custom Row and Column Validation Functions](../snippets/csvbox-custom-validation-function.md)
