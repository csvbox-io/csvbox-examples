---
title: "Custom Row and Column Validation Functions in CSVBox"
description: "JavaScript examples for row-level cross-field validation and column-level duplicate detection using CSVBox validation functions."
csvbox_features: ["validation functions", "row function", "column function", "csvbox.row", "csvbox.column"]
frameworks: []
tags: [csvbox, csv-import, validation, row-function, column-function, custom-validation]
---

# Custom Row and Column Validation Functions in CSVBox

> Write JavaScript validation logic in the CSVBox dashboard — validate cross-field dependencies and detect duplicates before data reaches your destination.

## What you'll build

Row Function and Column Function snippets configured in the CSVBox dashboard that run during the user's review step and block invalid rows before submission.

## Prerequisites

- csvbox.io account with a sheet configured
- Access to the CSVBox dashboard (Sheet → Columns → Add Functions)

## How validation functions work

Two types:

1. **Row Function** — runs once per row; has access to `csvbox.row["column_name"]`; must return an array of error objects (empty array = valid)
2. **Column Function** — runs once per column against all values; `csvbox.column` is an array of all cell values in that column; must return an array of `{ row, message }` objects

Validation functions run client-side in the importer, before server-side validation and before data is sent to the destination.

## Full example

### Row Function — cross-field validation

**Use case:** `end_date` must be after `start_date`; `quantity` must be set if `is_recurring` is `true`.

```javascript
// Row Function: cross-field validation
// Available: csvbox.row["column_name"]
// Must return: array of error objects, or [] if valid

var errors = [];

// Rule 1: end_date must be after start_date (if both are provided)
var start = csvbox.row["start_date"];
var end   = csvbox.row["end_date"];

if (start && end) {
  var startTs = new Date(start).getTime();
  var endTs   = new Date(end).getTime();

  if (!isNaN(startTs) && !isNaN(endTs) && endTs <= startTs) {
    errors.push({
      column: "end_date",
      message: "End date must be after start date"
    });
  }
}

// Rule 2: quantity is required when is_recurring is true
var isRecurring = ["true", "1", "yes"].includes(
  (csvbox.row["is_recurring"] || "").toLowerCase()
);
var quantity = csvbox.row["quantity"];

if (isRecurring && (!quantity || quantity.trim() === "")) {
  errors.push({
    column: "quantity",
    message: "Quantity is required for recurring items"
  });
}

return errors;
```

### Row Function — required-if dependency

**Use case:** `manager_email` is required when `role` is `Manager` or `Director`.

```javascript
var role = (csvbox.row["role"] || "").trim();
var managerRoles = ["Manager", "Director", "VP", "C-Suite"];

if (managerRoles.includes(role)) {
  var managerEmail = (csvbox.row["manager_email"] || "").trim();
  if (!managerEmail) {
    return [{
      column: "manager_email",
      message: "Manager email is required for roles: " + managerRoles.join(", ")
    }];
  }
}

return [];
```

### Column Function — detect duplicate values

**Use case:** `sku` column must contain unique values across the entire upload.

```javascript
// Column Function: detect duplicates
// Available: csvbox.column — array of all cell values for this column
// Must return: array of { row, message } objects

function findDuplicates(arr) {
  var seen = {};
  var dupes = [];

  arr.forEach(function(val, idx) {
    var normalised = (val || "").trim().toLowerCase();
    if (!normalised) return; // skip blank cells

    if (seen[normalised] !== undefined) {
      // This row is a duplicate
      dupes.push(idx);
    } else {
      seen[normalised] = idx;
    }
  });

  return dupes;
}

var dupeIndices = findDuplicates(csvbox.column);

return dupeIndices.map(function(idx) {
  return {
    row: idx + 1,  // CSVBox uses 1-based row numbers
    message: "Duplicate SKU: " + csvbox.column[idx]
  };
});
```

### Column Function — validate against an allowed list

**Use case:** `country_code` must be a valid ISO 2-letter code.

```javascript
var allowedCodes = [
  "US", "GB", "DE", "FR", "CA", "AU", "JP", "IN", "BR", "MX",
  "IT", "ES", "NL", "SE", "NO", "DK", "FI", "CH", "AT", "PL"
  // add more as needed
];

var errors = [];

csvbox.column.forEach(function(val, idx) {
  var code = (val || "").trim().toUpperCase();
  if (code && !allowedCodes.includes(code)) {
    errors.push({
      row: idx + 1,
      message: '"' + val + '" is not a recognised country code'
    });
  }
});

return errors;
```

### Row Function — validate email domain

**Use case:** Only accept work emails (block free providers like gmail.com, yahoo.com).

```javascript
var freeProviders = ["gmail.com", "yahoo.com", "hotmail.com", "outlook.com"];
var email = (csvbox.row["email"] || "").trim().toLowerCase();

if (email) {
  var domain = email.split("@")[1] || "";
  if (freeProviders.includes(domain)) {
    return [{
      column: "email",
      message: "Please use a work email address"
    }];
  }
}

return [];
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| Validation function never runs | Function not saved, or wrong function type selected | Re-save in the dashboard; check Row vs Column selection |
| `csvbox.row["col"]` returns `undefined` | Column name has a typo or doesn't exist in the template | Check the exact column name in the sheet's Columns tab — it is case-sensitive |
| Row function error shows on wrong column | `column` key in the error object doesn't match template column name | Use the exact CSVBox template column name (not the CSV header) |
| Column function `row` numbers are off | `csvbox.column` is 0-indexed; CSVBox displays rows 1-indexed | Use `idx + 1` when building the `row` property |

## Related docs

- [Server-Side Validation](../guides/csvbox-server-side-validation.md)
- [Validation Functions — official docs](https://help.csvbox.io/advanced-installation/validation-functions)
- [Transform CSV Data with Data Transforms](../guides/csvbox-data-transforms.md)
