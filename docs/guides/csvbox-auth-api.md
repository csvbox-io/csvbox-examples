---
title: "Authenticate CSVBox API Requests with the Auth API"
description: "How to generate and use CSVBox API keys to authenticate server-to-server API requests using the x-csvbox-api-key and x-csvbox-secret-api-key headers."
csvbox_features: ["auth API", "x-csvbox-api-key header", "x-csvbox-secret-api-key header", "REST File API"]
frameworks: ["Node.js", "Python"]
tags: [csvbox, auth-api, api-key, authentication, rest-api, server-to-server]
---

# Authenticate CSVBox API Requests with the Auth API

> Generate CSVBox API keys and use them to authenticate server-side REST API calls using the `x-csvbox-api-key` and `x-csvbox-secret-api-key` headers.

## What you'll build

Server-side code that calls the CSVBox REST File API with the required authentication headers. Examples are provided in JavaScript (`fetch`) and Python (`requests`).

## Prerequisites

- csvbox.io account
- API Key and Secret API Key from the CSVBox dashboard

## Step-by-step

### 1. Retrieve your API keys from the dashboard

1. Log in to [app.csvbox.io](https://app.csvbox.io)
2. Go to **Settings** → **API Keys** (or **Account Settings**)
3. Copy both:
   - **API Key** (`x-csvbox-api-key`)
   - **Secret API Key** (`x-csvbox-secret-api-key`)

> Store both keys in environment variables. Never commit them to source control.

### 2. Store keys in environment variables

`.env`:

```bash
CSVBOX_API_KEY=your_api_key_here
CSVBOX_SECRET_API_KEY=your_secret_api_key_here
```

### 3. Make an authenticated API request (JavaScript)

```javascript
const response = await fetch('https://api.csvbox.io/files', {
  method: 'GET',
  headers: {
    'Accept': 'application/json',
    'x-csvbox-api-key':        process.env.CSVBOX_API_KEY,
    'x-csvbox-secret-api-key': process.env.CSVBOX_SECRET_API_KEY,
  },
});

if (!response.ok) {
  throw new Error(`CSVBox API error: ${response.status}`);
}

const data = await response.json();
console.log(data);
```

### 4. Make an authenticated API request (Python)

```python
import os
import requests

headers = {
    "Accept": "application/json",
    "x-csvbox-api-key":        os.environ["CSVBOX_API_KEY"],
    "x-csvbox-secret-api-key": os.environ["CSVBOX_SECRET_API_KEY"],
}

response = requests.get("https://api.csvbox.io/files", headers=headers)
response.raise_for_status()

data = response.json()
print(data)
```

### 5. Make an authenticated API request (cURL)

```bash
curl -X GET "https://api.csvbox.io/files" \
  -H "Accept: application/json" \
  -H "x-csvbox-api-key: ${CSVBOX_API_KEY}" \
  -H "x-csvbox-secret-api-key: ${CSVBOX_SECRET_API_KEY}"
```

### 6. Create a reusable API client (Node.js)

```javascript
// csvbox-client.js

const BASE_URL = 'https://api.csvbox.io';

function getHeaders() {
  const apiKey    = process.env.CSVBOX_API_KEY;
  const secretKey = process.env.CSVBOX_SECRET_API_KEY;

  if (!apiKey || !secretKey) {
    throw new Error('CSVBOX_API_KEY and CSVBOX_SECRET_API_KEY must be set');
  }

  return {
    'Accept':                   'application/json',
    'Content-Type':             'application/json',
    'x-csvbox-api-key':         apiKey,
    'x-csvbox-secret-api-key':  secretKey,
  };
}

export async function csvboxGet(path) {
  const response = await fetch(`${BASE_URL}${path}`, {
    method: 'GET',
    headers: getHeaders(),
  });

  if (!response.ok) {
    const body = await response.text();
    throw new Error(`CSVBox API ${response.status}: ${body}`);
  }

  return response.json();
}

export async function csvboxPost(path, body) {
  const response = await fetch(`${BASE_URL}${path}`, {
    method: 'POST',
    headers: getHeaders(),
    body: JSON.stringify(body),
  });

  if (!response.ok) {
    const text = await response.text();
    throw new Error(`CSVBox API ${response.status}: ${text}`);
  }

  return response.json();
}
```

Usage:

```javascript
import { csvboxGet } from './csvbox-client.js';

const files = await csvboxGet('/files');
console.log(files);
```

## Full example

Complete Node.js script that authenticates and lists available files:

```javascript
import 'dotenv/config';

const CSVBOX_API_BASE = 'https://api.csvbox.io';

async function listFiles() {
  const apiKey    = process.env.CSVBOX_API_KEY;
  const secretKey = process.env.CSVBOX_SECRET_API_KEY;

  if (!apiKey || !secretKey) {
    throw new Error(
      'Set CSVBOX_API_KEY and CSVBOX_SECRET_API_KEY environment variables'
    );
  }

  const response = await fetch(`${CSVBOX_API_BASE}/files`, {
    method: 'GET',
    headers: {
      'Accept':                  'application/json',
      'x-csvbox-api-key':        apiKey,
      'x-csvbox-secret-api-key': secretKey,
    },
  });

  if (response.status === 401) {
    throw new Error('Authentication failed — check your API keys');
  }

  if (!response.ok) {
    throw new Error(`API error: HTTP ${response.status}`);
  }

  const data = await response.json();
  return data;
}

// Run
listFiles()
  .then(data => console.log('Files:', JSON.stringify(data, null, 2)))
  .catch(err => {
    console.error(err.message);
    process.exit(1);
  });
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| HTTP 401 Unauthorized | API key or secret key is wrong | Re-copy both keys from the CSVBox dashboard; they are different values |
| HTTP 403 Forbidden | Query-based auth attempted | CSVBox requires header-based auth; never pass keys as query parameters |
| Keys work in dev, fail in production | Env variables not set in prod environment | Set `CSVBOX_API_KEY` and `CSVBOX_SECRET_API_KEY` in your production environment or secrets manager |
| `fetch` is not defined (Node.js < 18) | Built-in `fetch` requires Node 18+ | Upgrade to Node 18, or install `node-fetch` as a dependency |

## Related docs

- [CSVBox Auth API — official docs](https://help.csvbox.io/advanced-installation/auth-api)
- [Receive CSVBox Data in Express.js](csvbox-webhook-nodejs.md)
