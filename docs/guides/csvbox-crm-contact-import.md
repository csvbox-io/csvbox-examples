---
title: "CRM Contact Import with CSVBox"
description: "Add a contact import feature to a SaaS CRM app — configure a contacts sheet, validate emails and phone numbers, and save data to your database."
csvbox_features: ["email column type", "phone column type", "required columns", "setUser", "webhook destination", "server-side validation"]
frameworks: ["React", "Node.js", "Express"]
tags: [csvbox, csv-import, crm, contacts, bulk-import, saas]
---

# CRM Contact Import with CSVBox

> Give CRM users a guided CSV importer for bulk contact uploads — with built-in email and phone validation, duplicate detection, and automatic database insertion.

## What you'll build

An end-to-end contact import feature for a SaaS CRM:
1. A CSVBox sheet template for contacts with email/phone validation
2. A React import button in the CRM UI
3. Server-side duplicate email detection
4. An Express.js webhook that saves contacts to the database

## Prerequisites

- csvbox.io account
- React front-end (CRM dashboard)
- Node.js / Express back-end
- Database with a `contacts` table

## Step-by-step

### 1. Design the contacts sheet template

In the CSVBox dashboard, create a sheet called "Contact Import" with these columns:

| Column Name | Type | Required | Notes |
|-------------|------|----------|-------|
| `first_name` | text | Yes | — |
| `last_name` | text | No | — |
| `email` | email | Yes | Built-in email format validation |
| `phone` | phone | No | Validates using libphonenumber.js |
| `company` | text | No | — |
| `job_title` | text | No | — |
| `tags` | text | No | Comma-separated tag string |
| `notes` | text | No | — |

Set **Matching Keywords** on `email` to `["e-mail", "email address", "contact_email"]` for auto-mapping.
Set **Matching Keywords** on `phone` to `["mobile", "cell", "telephone", "contact_phone"]`.

### 2. Add the import button to your React CRM

```tsx
import { useState } from 'react';
import { CSVBoxButton } from '@csvbox/react';

interface ImportResult {
  row_success: number;
  row_fail: number;
  import_id: number;
}

interface Props {
  userId: string;
  workspaceId: string;
}

export function ContactImportButton({ userId, workspaceId }: Props) {
  const [status, setStatus] = useState<'idle' | 'success' | 'partial' | 'error'>('idle');
  const [counts, setCounts] = useState({ success: 0, fail: 0 });

  function handleImport(result: boolean, data: ImportResult) {
    if (result) {
      setCounts({ success: data.row_success, fail: data.row_fail });
      setStatus(data.row_fail > 0 ? 'partial' : 'success');
    } else {
      setStatus('error');
    }
  }

  return (
    <div>
      <CSVBoxButton
        licenseKey="YOUR_CSVBOX_LICENSE_KEY"
        user={{
          user_id: userId,          // required
          workspace_id: workspaceId, // custom field — arrives in webhook custom_fields
        }}
        onImport={handleImport}
      >
        Import Contacts
      </CSVBoxButton>

      {status === 'success' && (
        <p className="text-green-700">{counts.success} contacts imported successfully.</p>
      )}
      {status === 'partial' && (
        <p className="text-yellow-700">
          {counts.success} contacts imported. {counts.fail} rows had errors.
        </p>
      )}
      {status === 'error' && (
        <p className="text-red-700">Import failed. Please check your file format.</p>
      )}
    </div>
  );
}
```

### 3. Server-side validation — detect duplicate emails

```javascript
// Express route: POST /validate/contacts
app.post('/validate/contacts', async (req, res) => {
  const { rows = [], custom_fields = {} } = req.body;
  const workspaceId = custom_fields.workspace_id;
  const errors = [];

  // Collect all emails in this upload
  const emails = rows.map(r => (r.email || '').toLowerCase().trim());

  // Check for duplicates within the file
  const duplicatesInFile = emails.filter((e, i) => e && emails.indexOf(e) !== i);
  if (duplicatesInFile.length > 0) {
    errors.push({
      type: 'table',
      message: `File contains duplicate emails: ${[...new Set(duplicatesInFile)].join(', ')}`,
    });
  }

  // Check against existing contacts in the database
  for (let i = 0; i < rows.length; i++) {
    const email = emails[i];
    if (!email) continue;

    const alreadyExists = await contactEmailExists(email, workspaceId);
    if (alreadyExists) {
      errors.push({
        type: 'cell',
        row: i + 1,
        column: 'email',
        message: `${email} is already in your contacts`,
      });
    }
  }

  if (errors.length > 0) {
    return res.status(211).json(errors);
  }
  return res.status(200).json({ valid: true });
});

async function contactEmailExists(email, workspaceId) {
  // Replace with real DB query:
  // const result = await db.query(
  //   'SELECT 1 FROM contacts WHERE lower(email) = $1 AND workspace_id = $2',
  //   [email, workspaceId]
  // );
  // return result.rows.length > 0;
  return false;
}
```

### 4. Webhook handler — save contacts to database

```javascript
// Express route: POST /webhook/contacts
app.post('/webhook/contacts', async (req, res) => {
  const { import_id, rows = [], custom_fields = {} } = req.body;
  const workspaceId = custom_fields.workspace_id;
  const importedBy  = custom_fields.user_id;

  console.log(
    `[contacts] import=${import_id} workspace=${workspaceId} ` +
    `imported_by=${importedBy} rows=${rows.length}`
  );

  const results = await Promise.allSettled(
    rows.map(row => saveContact(row, workspaceId, importedBy))
  );

  const failed = results.filter(r => r.status === 'rejected');
  if (failed.length) {
    console.error(`[contacts] ${failed.length} rows failed`);
  }

  return res.status(200).json({
    received: true,
    saved: rows.length - failed.length,
    failed: failed.length,
  });
});

async function saveContact(row, workspaceId, importedBy) {
  const contact = {
    first_name:   row.first_name || '',
    last_name:    row.last_name  || '',
    email:        (row.email || '').toLowerCase().trim(),
    phone:        row.phone      || null,
    company:      row.company    || null,
    job_title:    row.job_title  || null,
    tags:         row.tags ? row.tags.split(',').map(t => t.trim()) : [],
    notes:        row.notes      || null,
    workspace_id: workspaceId,
    imported_by:  importedBy,
    source:       'csv_import',
    created_at:   new Date().toISOString(),
  };

  // await db.query(
  //   `INSERT INTO contacts (first_name, last_name, email, phone, company,
  //    job_title, tags, notes, workspace_id, imported_by, source, created_at)
  //    VALUES ($1,$2,$3,$4,$5,$6,$7,$8,$9,$10,$11,$12)`,
  //   Object.values(contact)
  // );

  console.log('Saved contact:', contact.email);
}
```

## Full example — complete file layout

```
crm-app/
├── frontend/
│   └── components/
│       └── ContactImportButton.tsx   ← React import button
├── backend/
│   └── routes/
│       ├── validate-contacts.js     ← Duplicate email detection (returns 211)
│       └── webhook-contacts.js      ← Save contacts to DB (returns 200)
```

CSVBox sheet settings:
- **License Key**: `YOUR_CSVBOX_LICENSE_KEY`
- **Destination**: Webhook → `https://yourdomain.com/webhook/contacts`
- **Validation URL**: `https://yourdomain.com/validate/contacts`

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| Email column fails validation for valid addresses | CSVBox email type rejects unusual TLDs | Use `text` column type with a custom validation function if you need to accept all TLDs |
| Phone numbers arrive in unexpected formats | CSVBox normalises phone with libphonenumber.js; output format depends on dashboard setting | Set the Default Country Code on the phone column to ensure correct normalisation |
| Duplicate contacts silently created | Server-side validation not configured | Add `/validate/contacts` endpoint and set it as the Validation URL in the dashboard |
| `tags` array causes DB type error | Tags arrive as a comma-separated string, not an array | Split with `row.tags.split(',').map(t => t.trim())` before inserting |
| `workspace_id` is undefined in webhook | Custom field not passed in `setUser()` | Add `workspace_id` to the `user` object: `user={{ user_id: userId, workspace_id: wsId }}` |

## Related docs

- [Bulk Product Upload](csvbox-bulk-product-upload.md)
- [Server-Side Validation](csvbox-server-side-validation.md)
- [Add CSV Import to a React App](react-csv-import-csvbox.md)
- [Receive CSVBox Data in Express.js](csvbox-webhook-nodejs.md)
