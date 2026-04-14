---
title: "CSV Import in Next.js with CSVBox and Webhook Handling"
description: "How to add CSVBox to a Next.js app with a client-side importer and a server-side API route that receives webhook data."
csvbox_features: ["CSVBoxButton component", "onImport callback", "webhook destination", "API route handler"]
frameworks: ["Next.js", "React"]
tags: [csvbox, csv-import, excel-import, nextjs, next-js, webhook, api-route]
---

# CSV Import in Next.js with CSVBox and Webhook Handling

> Add a fully functional CSV/Excel importer to your Next.js app — client-side widget plus a server API route that processes the incoming data.

## What you'll build

A Next.js page with a CSVBox import button (rendered client-side), and a `/api/csvbox-webhook` route that receives POST requests from CSVBox after each successful import. The webhook handler validates the payload signature and saves rows to your database or downstream service.

## Prerequisites

- csvbox.io account with a sheet configured
- License Key from the sheet's "Code" tab
- CSVBox sheet destination set to **Webhook** pointing at `https://yourdomain.com/api/csvbox-webhook`
- Next.js 13+ project (App Router or Pages Router both work)

## Step-by-step

### 1. Install the React adapter

```bash
npm install @csvbox/react
```

### 2. Create the client-side import component

Because CSVBox uses browser APIs, the component must be a Client Component. Create `components/CSVImporter.tsx`:

```tsx
'use client';

import { useState } from 'react';
import { CSVBoxButton } from '@csvbox/react';

interface ImportData {
  row_success: number;
  row_fail: number;
  import_id: number;
}

interface Props {
  userId: string;
}

export function CSVImporter({ userId }: Props) {
  const [message, setMessage] = useState('');

  function handleImport(result: boolean, data: ImportData) {
    if (result) {
      setMessage(`Import queued: ${data.row_success} rows. Processing in background.`);
    } else {
      setMessage('Import failed. Please try again.');
    }
  }

  return (
    <div>
      <CSVBoxButton
        licenseKey={process.env.NEXT_PUBLIC_CSVBOX_LICENSE_KEY!}
        user={{ user_id: userId }}
        onImport={handleImport}
      >
        Import CSV
      </CSVBoxButton>
      {message && <p>{message}</p>}
    </div>
  );
}
```

### 3. Add the license key to environment variables

In `.env.local`:

```bash
# Client-side key — safe to expose (it's a public key tied to your sheet template)
NEXT_PUBLIC_CSVBOX_LICENSE_KEY=YOUR_CSVBOX_LICENSE_KEY
```

### 4. Use the importer on a page

**App Router** (`app/import/page.tsx`):

```tsx
import { CSVImporter } from '@/components/CSVImporter';

// In production: get userId from your session/auth
export default function ImportPage() {
  return (
    <main>
      <h1>Import Data</h1>
      <CSVImporter userId="user_demo_123" />
    </main>
  );
}
```

**Pages Router** (`pages/import.tsx`):

```tsx
import type { NextPage } from 'next';
import dynamic from 'next/dynamic';

// Prevent SSR — CSVBox requires browser environment
const CSVImporter = dynamic(
  () => import('../components/CSVImporter').then(m => m.CSVImporter),
  { ssr: false }
);

const ImportPage: NextPage = () => (
  <main>
    <h1>Import Data</h1>
    <CSVImporter userId="user_demo_123" />
  </main>
);

export default ImportPage;
```

### 5. Create the webhook API route

**App Router** (`app/api/csvbox-webhook/route.ts`):

```ts
import { NextRequest, NextResponse } from 'next/server';

// Shape of a single imported row (customize to your sheet template)
interface ImportedRow {
  [key: string]: string;
  _unmapped_data?: Record<string, string>;
}

// Shape of the CSVBox webhook payload
interface CSVBoxPayload {
  import_id: number;
  sheet_id: number;
  sheet_name: string;
  row_count: number;
  row_success: number;
  row_fail: number;
  import_status: 'Success' | 'Partial' | 'Fail';
  custom_fields: Record<string, string>;
  rows: ImportedRow[];
}

export async function POST(request: NextRequest) {
  let payload: CSVBoxPayload;

  try {
    payload = await request.json();
  } catch {
    return NextResponse.json({ error: 'Invalid JSON' }, { status: 400 });
  }

  const { import_id, import_status, rows, custom_fields } = payload;

  // Log or process each row
  console.log(`[csvbox] import ${import_id} — status: ${import_status}`);
  console.log(`[csvbox] rows received: ${rows.length}`);
  console.log(`[csvbox] user: ${custom_fields?.user_id}`);

  for (const row of rows) {
    // TODO: insert row into your database
    // await db.insert('your_table', row);
    console.log(row);
  }

  // CSVBox expects a 200 response to confirm delivery
  return NextResponse.json({ received: true });
}
```

**Pages Router** (`pages/api/csvbox-webhook.ts`):

```ts
import type { NextApiRequest, NextApiResponse } from 'next';

interface ImportedRow {
  [key: string]: string;
}

interface CSVBoxPayload {
  import_id: number;
  sheet_name: string;
  import_status: string;
  row_success: number;
  row_fail: number;
  rows: ImportedRow[];
  custom_fields: Record<string, string>;
}

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method not allowed' });
  }

  const payload = req.body as CSVBoxPayload;
  const { import_id, import_status, rows } = payload;

  console.log(`Import ${import_id} — ${import_status} — ${rows.length} rows`);

  for (const row of rows) {
    // TODO: persist to your DB
    console.log(row);
  }

  return res.status(200).json({ received: true });
}
```

### 6. Configure the webhook in CSVBox dashboard

1. Open your sheet in the CSVBox dashboard
2. Go to **Destinations**
3. Select **Webhook**
4. Set the URL to `https://yourdomain.com/api/csvbox-webhook`
5. Set format to **JSON**
6. Save

For local development, use [ngrok](https://ngrok.com) to expose your local port:

```bash
ngrok http 3000
# Use the https://xxxx.ngrok.io URL as your webhook endpoint
```

## Full example

```
project/
├── app/
│   ├── import/
│   │   └── page.tsx          ← import page
│   └── api/
│       └── csvbox-webhook/
│           └── route.ts      ← webhook handler
├── components/
│   └── CSVImporter.tsx       ← client component
└── .env.local                ← NEXT_PUBLIC_CSVBOX_LICENSE_KEY
```

`components/CSVImporter.tsx` — complete:

```tsx
'use client';

import { useState } from 'react';
import { CSVBoxButton } from '@csvbox/react';

type Status = 'idle' | 'success' | 'partial' | 'error';

export function CSVImporter({ userId }: { userId: string }) {
  const [status, setStatus] = useState<Status>('idle');
  const [counts, setCounts] = useState({ success: 0, fail: 0 });

  function handleImport(result: boolean, data: any) {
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
        licenseKey={process.env.NEXT_PUBLIC_CSVBOX_LICENSE_KEY!}
        user={{ user_id: userId }}
        onImport={handleImport}
      >
        Import CSV / Excel
      </CSVBoxButton>

      {status === 'success' && (
        <p>{counts.success} rows imported. Data will be processed shortly.</p>
      )}
      {status === 'partial' && (
        <p>{counts.success} rows imported, {counts.fail} rows had errors.</p>
      )}
      {status === 'error' && <p>Import failed. Please try again.</p>}
    </div>
  );
}
```

`app/api/csvbox-webhook/route.ts` — complete with error handling:

```ts
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  let payload: any;
  try {
    payload = await request.json();
  } catch {
    return NextResponse.json({ error: 'Bad request' }, { status: 400 });
  }

  const { import_id, import_status, rows = [], custom_fields = {} } = payload;

  if (!import_id) {
    return NextResponse.json({ error: 'Missing import_id' }, { status: 400 });
  }

  console.log(
    `[csvbox] import_id=${import_id} status=${import_status} ` +
    `rows=${rows.length} user=${custom_fields.user_id}`
  );

  try {
    for (const row of rows) {
      // Replace with your actual DB write logic
      await processRow(row, custom_fields.user_id);
    }
  } catch (err) {
    console.error('[csvbox] row processing failed', err);
    // Return 500 — CSVBox will retry delivery
    return NextResponse.json({ error: 'Processing failed' }, { status: 500 });
  }

  return NextResponse.json({ received: true, processed: rows.length });
}

async function processRow(row: Record<string, string>, userId: string) {
  // Placeholder — implement your DB insert here
  console.log('Processing row for user', userId, row);
}
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| Modal doesn't open in Next.js Pages Router | CSVBox uses browser APIs unavailable during SSR | Wrap `CSVImporter` with `dynamic(..., { ssr: false })` |
| Webhook returns 404 | Route file is misplaced | App Router: `app/api/csvbox-webhook/route.ts`; Pages Router: `pages/api/csvbox-webhook.ts` |
| `req.body` is undefined in Pages Router | Body parser not configured | Next.js auto-parses JSON bodies in API routes; ensure `Content-Type: application/json` is set in CSVBox dashboard |
| CSVBox retries the webhook repeatedly | Your endpoint returned a non-200 status | Always return HTTP 200 when the payload is received, even if processing is async |
| `process.env.NEXT_PUBLIC_CSVBOX_LICENSE_KEY` is undefined | Variable not prefixed with `NEXT_PUBLIC_` | Client-side env vars in Next.js must be prefixed `NEXT_PUBLIC_` |

## Related docs

- [Add CSV Import to a React App](react-csv-import-csvbox.md)
- [Receive CSVBox Data in Express.js](csvbox-webhook-nodejs.md)
- [Server-Side Validation](csvbox-server-side-validation.md)
- [Official CSVBox React adapter](https://github.com/csvbox-io/react)
