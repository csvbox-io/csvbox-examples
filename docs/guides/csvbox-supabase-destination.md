---
title: "Stream CSV Imports into Supabase with CSVBox"
description: "Use CSVBox to let users upload CSV files that are automatically inserted into a Supabase PostgreSQL table via webhook."
csvbox_features: ["webhook destination", "PostgreSQL destination", "server-side validation", "setUser"]
frameworks: ["Node.js", "React", "Supabase"]
tags: [csvbox, csv-import, supabase, postgresql, webhook, backend]
---

# Stream CSV Imports into Supabase with CSVBox

> Accept user CSV uploads with CSVBox and automatically insert rows into a Supabase PostgreSQL table via webhook.

## What you'll build

A CSVBox integration for Supabase-backed apps:
1. CSVBox import button on the front-end
2. An Express.js webhook (or a Supabase Edge Function) that receives the rows and inserts them into Supabase
3. Optional: use the CSVBox native PostgreSQL destination for zero-code setup

## Prerequisites

- csvbox.io account with a sheet configured
- Supabase project with a table matching your import template
- Node.js for the webhook option, or a Supabase project for the native destination option

## Option A — Use the native PostgreSQL destination (no code)

CSVBox supports PostgreSQL as a native destination. This routes rows directly from CSVBox to your Supabase database without writing a webhook.

### 1. Get your Supabase connection string

In your Supabase dashboard:
1. **Settings** → **Database** → scroll to **Connection string**
2. Copy the **URI** format: `postgresql://postgres:[password]@[host]:5432/[db]`

### 2. Configure in CSVBox

1. Open your sheet → **Destinations**
2. Select **PostgreSQL**
3. Paste the connection string
4. Select the target table
5. Map CSVBox columns to table columns
6. Save

> Supabase requires direct DB access. Make sure "Direct connection" is enabled (not pooler) and that your Supabase project allows connections from CSVBox's IP range.

---

## Option B — Webhook to Supabase JS client (recommended for production)

Use a webhook endpoint that calls the Supabase JS client — this gives you validation, error handling, and RLS (Row Level Security) support.

### 1. Install dependencies

```bash
npm install express @supabase/supabase-js
```

### 2. Create the webhook handler

`webhook.js`:

```javascript
import express from 'express';
import { createClient } from '@supabase/supabase-js';

const app = express();
app.use(express.json());

// Initialize Supabase client with the service role key (server-side only)
const supabase = createClient(
  process.env.SUPABASE_URL,
  process.env.SUPABASE_SERVICE_ROLE_KEY  // never expose this key client-side
);

app.post('/webhook/csvbox', async (req, res) => {
  const { import_id, rows = [], custom_fields = {} } = req.body;

  if (!import_id) {
    return res.status(400).json({ error: 'Invalid payload' });
  }

  const userId = custom_fields.user_id;
  console.log(`[csvbox] import=${import_id} user=${userId} rows=${rows.length}`);

  // Map CSVBox rows to your Supabase table schema
  const records = rows.map(row => ({
    name:        row.name,
    email:       row.email,
    phone:       row.phone   || null,
    company:     row.company || null,
    imported_by: userId,
  }));

  // Batch insert using Supabase JS client
  const { error } = await supabase
    .from('contacts')
    .insert(records);

  if (error) {
    console.error('[csvbox] Supabase insert error:', error.message);
    // Return 500 — CSVBox will retry the webhook
    return res.status(500).json({ error: error.message });
  }

  return res.status(200).json({ received: true, inserted: records.length });
});

app.listen(3000, () => console.log('Webhook on :3000'));
```

### 3. Set environment variables

`.env`:

```bash
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

### 4. Add the import button (React)

```tsx
'use client';
import { CSVBoxButton } from '@csvbox/react';

export function SupabaseImportButton({ userId }: { userId: string }) {
  return (
    <CSVBoxButton
      licenseKey={process.env.NEXT_PUBLIC_CSVBOX_LICENSE_KEY!}
      user={{ user_id: userId }}
      onImport={(result, data) => {
        if (result) {
          console.log(`${data.row_success} rows queued for Supabase`);
        }
      }}
    >
      Import CSV
    </CSVBoxButton>
  );
}
```

### 5. Set up the webhook in CSVBox dashboard

1. Sheet → **Destinations** → **Webhook**
2. URL: `https://yourdomain.com/webhook/csvbox`
3. Format: **JSON**
4. Save

## Option C — Supabase Edge Function

Deploy the webhook as a Supabase Edge Function to keep everything in one platform.

`supabase/functions/csvbox-webhook/index.ts`:

```typescript
import { serve } from 'https://deno.land/std@0.177.0/http/server.ts';
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';

serve(async (req: Request) => {
  if (req.method !== 'POST') {
    return new Response('Method not allowed', { status: 405 });
  }

  const payload = await req.json();
  const { import_id, rows = [], custom_fields = {} } = payload;

  if (!import_id) {
    return new Response('Bad request', { status: 400 });
  }

  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  );

  const userId = custom_fields.user_id;
  const records = rows.map((row: Record<string, string>) => ({
    name:        row.name,
    email:       row.email,
    phone:       row.phone   || null,
    company:     row.company || null,
    imported_by: userId,
  }));

  const { error } = await supabase.from('contacts').insert(records);

  if (error) {
    console.error('Supabase insert error:', error.message);
    return new Response(JSON.stringify({ error: error.message }), { status: 500 });
  }

  return new Response(JSON.stringify({ received: true, inserted: records.length }), {
    headers: { 'Content-Type': 'application/json' },
  });
});
```

Deploy:

```bash
supabase functions deploy csvbox-webhook
# Webhook URL: https://your-project.supabase.co/functions/v1/csvbox-webhook
```

## Full example

```
CSVBox Sheet:
  Template columns: name, email, phone, company
  Destination: Webhook
  URL: https://yourdomain.com/webhook/csvbox

Supabase "contacts" table:
  id          uuid  DEFAULT gen_random_uuid()
  name        text  NOT NULL
  email       text  NOT NULL
  phone       text
  company     text
  imported_by text
  created_at  timestamptz DEFAULT now()
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `permission denied for table contacts` | Using anon key instead of service role key | Use `SUPABASE_SERVICE_ROLE_KEY` server-side; never expose it to the browser |
| RLS blocks inserts | Row Level Security enabled with no matching policy | Either add an insert policy for the service role or bypass RLS with the service role key |
| Duplicate email constraint error | Unique constraint on `email` column | Handle with `.upsert()` instead of `.insert()`, or add server-side validation to catch duplicates first |
| Supabase direct connection refused | Connection pooler doesn't support direct schema management | Use the non-pooler connection string from Supabase Settings → Database |

## Related docs

- [Receive CSVBox Data in Express.js](csvbox-webhook-nodejs.md)
- [Server-Side Validation](csvbox-server-side-validation.md)
- [Push CSV Data to Google Sheets](csvbox-google-sheets-destination.md)
