---
title: "Why Columns Don't Auto-Map in CSVBox (and How to Fix It)"
description: "Explains why CSVBox column auto-mapping fails and how to fix it using display labels, matching keywords, and file header conventions."
csvbox_features: ["column mapping", "matching_keywords", "display_label", "info_hint"]
frameworks: []
tags: [csvbox, csv-import, column-mapping, auto-map, faq, troubleshooting]
---

# Why Columns Don't Auto-Map in CSVBox (and How to Fix It)

> CSVBox auto-maps columns by comparing CSV headers to your template column names. Here's why it fails and how to fix it.

## What you'll build

An understanding of how CSVBox column auto-mapping works, and configuration strategies to improve match rates for your users.

## Prerequisites

- csvbox.io account with a sheet configured

## How auto-mapping works

When a user uploads a file, CSVBox compares each column header in the uploaded file against:

1. The **column name** defined in the CSVBox template
2. The **display label** of the column (if set)
3. The **matching keywords** list for the column (if set)

Matching is case-insensitive and strips extra whitespace. If a header matches any of these, it is auto-mapped.

## Why auto-mapping fails

### 1. Header text doesn't match column name or label

| Template column | CSV header | Auto-maps? |
|----------------|------------|-----------|
| `email` | `Email Address` | No |
| `email` | `email` | Yes |
| `first_name` | `First Name` | No (space vs underscore) |
| `phone` | `Mobile Number` | No |

**Fix:** Add matching keywords.

### 2. Users export from different tools with different headers

A contact exported from Salesforce might use `Email`, HubSpot uses `Email Address`, Google Contacts uses `E-mail Address`.

**Fix:** Add all common variants as matching keywords.

### 3. Column name uses underscores; CSV header uses spaces

Template column: `first_name`
User's CSV header: `First Name`

These don't match because CSVBox matches exact text (case-insensitive, but not underscore-to-space conversion).

**Fix:** Set `display_label` to `"First Name"` and add `"First Name"` as a matching keyword.

## How to fix it

### Option 1: Add matching keywords in the dashboard

1. Open your sheet → **Columns**
2. Click the column to edit
3. Find the **Matching Keywords** field
4. Add all common header variations (comma-separated or one per line)
5. Save

**Example for an `email` column:**

```
Matching Keywords:
email, Email, EMAIL, e-mail, Email Address, Email_Address,
contact_email, ContactEmail, user_email
```

### Option 2: Set a readable display label

The `display_label` is shown to users during mapping AND used for auto-matching.

1. Open your sheet → **Columns** → edit column
2. Set **Display Label** to the most common header name your users would use
3. Save

### Option 3: Add matching keywords via `setDynamicColumns()` (runtime)

If you're injecting dynamic columns, set `matching_keywords` in the column definition:

```javascript
importer.setDynamicColumns([
  {
    column_name: "employee_id",
    display_label: "Employee ID",
    matching_keywords: [
      "employee id", "emp id", "staff id", "employee_id", "empid", "staff_no"
    ],
  }
]);
```

### Option 4: Tell users what headers to use

Add an **info hint** to each column so users see the expected header name during mapping:

1. Edit the column → set **Info Hint** to e.g. `"Expected header: 'Email Address'"`

Or provide a downloadable sample CSV template:

```html
<a href="/sample-import-template.csv" download>Download template CSV</a>
```

The template has the exact column headers your CSVBox sheet expects, so auto-mapping works perfectly.

## Best practices for reliable auto-mapping

| Practice | Why it helps |
|----------|-------------|
| Add 5–10 matching keywords per column | Covers exports from Salesforce, HubSpot, Excel, Google Sheets, etc. |
| Include both `snake_case` and `Title Case` variants | Different tools format headers differently |
| Include common abbreviations | `dept` for `department`, `qty` for `quantity`, `addr` for `address` |
| Provide a sample CSV download | Users who use your template get 100% auto-mapping |
| Set `display_label` to the most human-readable form | Shown in the mapping UI; helps users understand which column to map |

## Common questions

**Q: Is column matching case-sensitive?**
A: No. CSVBox matches case-insensitively. `EMAIL`, `Email`, and `email` all match a column named `email`.

**Q: Does whitespace matter?**
A: Leading and trailing whitespace is stripped. `" email "` matches `"email"`.

**Q: What if two CSV headers match the same template column?**
A: CSVBox maps the first match. The user can adjust in the mapping UI.

**Q: Can I require a column to be mapped?**
A: Yes. Set the column as **Required** in the dashboard. The user cannot submit the import until all required columns are mapped.

## Related docs

- [Inject Dynamic Columns at Runtime](../guides/csvbox-dynamic-columns.md)
- [CSVBox Common Errors Reference](csvbox-common-errors.md)
