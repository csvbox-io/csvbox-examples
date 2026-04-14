---
title: "CSVBox Common Errors Reference"
description: "A reference table of common CSVBox errors — import failures, validation rejections, webhook delivery issues — with causes and fixes."
csvbox_features: ["import_status", "row_fail", "server-side validation", "webhook destination"]
frameworks: []
tags: [csvbox, csv-import, errors, troubleshooting, reference, debugging]
---

# CSVBox Common Errors Reference

> Quick reference for CSVBox integration errors — what causes them and how to fix them.

## Prerequisites

- Basic CSVBox integration in place

---

## Frontend / Widget errors

| Error / Symptom | Cause | Fix |
|----------------|-------|-----|
| `CSVBoxImporter is not defined` | CDN script not loaded before initialization | Move `<script src="https://js.csvbox.io/script.js">` above your init script |
| `CSVBoxButton` not rendered (React) | `@csvbox/react` not installed | Run `npm install @csvbox/react` |
| `app-csvbox-button` not recognized (Angular) | `CsvboxAngularModule` not imported | Add `CsvboxAngularModule` to the module's `imports` array |
| Modal opens but is blank/loading forever | Invalid or wrong environment license key | Re-copy the key from the "Code" tab of your sheet in the CSVBox dashboard |
| Modal opens then closes immediately | Browser blocking third-party content | Check browser console for Content Security Policy (CSP) errors; add `*.csvbox.io` to your CSP |
| Button click does nothing in Next.js | Component rendering server-side | Wrap with `dynamic(..., { ssr: false })` in Pages Router, or add `'use client'` in App Router |
| `user_id` warning in browser console | `setUser()` not called before `openModal()` | Always call `importer.setUser({ user_id: '...' })` before opening the modal |

---

## Import outcome errors

| Error / Symptom | Cause | Fix |
|----------------|-------|-----|
| `result = false` in callback | Import failed or user clicked Cancel | Show a neutral "cancelled or failed" message with a retry option |
| `import_status = "Partial"` | Some rows passed validation, some failed | Check `row_fail` count; instruct user to fix errors in the importer before re-submitting |
| `import_status = "Fail"` | All rows failed validation | Check the CSVBox dashboard import logs for detailed row errors |
| `row_success = 0` but no error shown | All rows were skipped due to validation | The importer shows inline errors to the user; check the sheet's validation rules |
| Rows missing from webhook payload | "Send data in callback" is enabled instead of webhook | Disable "Send data in callback" on the sheet's Destination page and configure a Webhook URL |

---

## Webhook delivery errors

| Error / Symptom | Cause | Fix |
|----------------|-------|-----|
| Webhook never received | Destination URL not configured | Open sheet → Destinations → Webhook, set the URL, and save |
| Webhook URL returns 404 | Route file missing or wrong path | Check your server routes; for Next.js App Router use `app/api/route/route.ts` |
| CSVBox keeps retrying the webhook | Endpoint returned non-200 on first call | Always return HTTP 200 when the payload is received, even if processing is async |
| `req.body` is undefined (Express) | `express.json()` middleware missing | Add `app.use(express.json())` before your route handler |
| Webhook times out | Processing is too slow (DB writes) | Return 200 immediately, then process rows asynchronously in a background job |
| Rows arrive out of order | Parallel delivery mode (default) | Use `row_number` attribute to reorder; or switch to Sequential delivery in the dashboard |
| Same payload delivered twice | Retry from a previous timeout | Implement idempotency using `import_id` as a deduplication key |

---

## Server-side validation errors

| Error / Symptom | Cause | Fix |
|----------------|-------|-----|
| Validation endpoint not called | URL not set in the dashboard | Open sheet → Advanced → Server-Side Validation URL, set it, and save |
| Errors not shown to user | Endpoint returned 200 instead of 211 | Return HTTP `211` (not 422 or 400) when there are errors to display |
| Cell error doesn't highlight | `column` value doesn't match template column name | Use the exact CSVBox template column name, case-sensitive; NOT the original CSV header |
| Validation passes but data is wrong | Validation endpoint returned 500 | On 5xx, CSVBox skips validation and proceeds to destination — fix your endpoint to return 200 or 211 |

---

## Column mapping errors

| Error / Symptom | Cause | Fix |
|----------------|-------|-----|
| Columns don't auto-map | CSV headers don't match template column names or keywords | Add matching keywords to each column in the dashboard |
| Required column shows as "not mapped" | Column marked required but user skipped it | The importer blocks submission until required columns are mapped — expected behaviour |
| Column values are empty in webhook | User mapped the column to an empty CSV column | Add a `default_value` to the column in the dashboard, or handle null/empty in your webhook |

---

## Data and type errors

| Error / Symptom | Cause | Fix |
|----------------|-------|-----|
| `parseFloat(row.price)` returns `NaN` | Price column contains currency symbols (`$9.99`) | Add a Column Transform to strip non-numeric characters: `return csvbox.row["price"].replace(/[^0-9.]/g, '')` |
| Boolean column arrives as string | All CSV values are strings — `"true"`, `"1"`, `"yes"` | Normalise: `['true','1','yes','y'].includes(String(val).toLowerCase())` |
| Date column arrives in wrong format | User's locale uses a different date format | Set the expected date format on the column in the dashboard; use a Transform to normalise if needed |
| `_unmapped_data` is undefined | No unmapped columns in the row | Always use `row._unmapped_data || {}` to safely default |

---

## API authentication errors

| Error / Symptom | Cause | Fix |
|----------------|-------|-----|
| HTTP 401 from CSVBox API | Wrong API key or secret key | Re-copy both keys from CSVBox dashboard → Settings → API Keys |
| HTTP 403 from CSVBox API | Query-based auth attempted | Use headers only: `x-csvbox-api-key` and `x-csvbox-secret-api-key` |

---

## Related docs

- [Why Columns Don't Auto-Map](csvbox-column-matching-faq.md)
- [How to Test CSVBox Imports Locally](csvbox-testing-imports.md)
- [Handling Import Failures Gracefully](../snippets/csvbox-error-handling.md)
- [Server-Side Validation](../guides/csvbox-server-side-validation.md)
