# csvbox.io Developer Docs & Code Examples

Community guides, code snippets, and help docs for adding CSV/Excel import
to your web app using [csvbox.io](https://csvbox.io).

## Guides

| Title | Framework | Description |
|-------|-----------|-------------|
| [Add CSV Import to a React App](docs/guides/react-csv-import-csvbox.md) | React | Embed the CSVBox importer in React using @csvbox/react |
| [CSV Import in Next.js with Webhook Handling](docs/guides/nextjs-csv-import-csvbox.md) | Next.js | Client-side importer + server-side API route for webhook data |
| [CSV Import in Vue 3](docs/guides/vue-csv-import-csvbox.md) | Vue 3 | Integrate CSVBox into a Vue 3 app using @csvbox/vuejs3 |
| [CSV Import with Vanilla JavaScript](docs/guides/vanilla-js-csv-import.md) | Vanilla JS | Embed the importer via CDN script tag — no bundler required |
| [Add CSV Import to an Angular App](docs/guides/angular-csv-import-csvbox.md) | Angular | Use @csvbox/angular in Angular 14+ with a service handler |
| [Receive CSVBox Data in Express.js](docs/guides/csvbox-webhook-nodejs.md) | Node.js / Express | Build an Express.js webhook to receive and process import data |
| [Handle CSVBox Webhooks in Python](docs/guides/csvbox-webhook-python.md) | Python / Flask / FastAPI | Flask and FastAPI webhook handlers for CSVBox payloads |
| [Inject Dynamic Columns at Runtime](docs/guides/csvbox-dynamic-columns.md) | Any | Use setDynamicColumns() to add context-specific columns |
| [Server-Side Validation](docs/guides/csvbox-server-side-validation.md) | Any | Validate rows against your database; return errors to the user |
| [Data Transforms](docs/guides/csvbox-data-transforms.md) | Any | Clean and normalize data with dashboard JavaScript snippets |
| [Push Data to Google Sheets](docs/guides/csvbox-google-sheets-destination.md) | Any | Route imports directly to a Google Sheets spreadsheet |
| [Import CSV to Airtable](docs/guides/csvbox-airtable-destination.md) | Any | Push imported rows to an Airtable base |
| [Stream CSV Imports into Supabase](docs/guides/csvbox-supabase-destination.md) | Node.js / Supabase | Insert rows into Supabase via webhook or Edge Function |
| [Add Computed Fields with Virtual Columns](docs/guides/csvbox-virtual-columns.md) | Any | Derive new fields from uploaded data using JavaScript snippets |
| [Capture Unmapped Columns](docs/guides/csvbox-unmapped-columns.md) | Any | Read _unmapped_data from the webhook payload |
| [Auth API Authentication](docs/guides/csvbox-auth-api.md) | Node.js / Python | Authenticate server-to-server CSVBox API requests |
| [Bulk Product Upload for E-Commerce](docs/guides/csvbox-bulk-product-upload.md) | React / Express | End-to-end product import: template, validation, DB upsert |
| [CRM Contact Import](docs/guides/csvbox-crm-contact-import.md) | React / Express | Bulk contact import with duplicate detection and DB insertion |

## Code Snippets

| Title | Language | What it does |
|-------|----------|--------------|
| [Minimal Importer Init](docs/snippets/csvbox-init-snippet.md) | JS / React / Vue | Smallest working CSVBox setup — copy-paste ready |
| [TypeScript Types for Callbacks](docs/snippets/csvbox-callback-types.md) | TypeScript | Complete interfaces for data objects, webhook payload, validation errors |
| [Passing User Context via setUser()](docs/snippets/csvbox-user-attributes.md) | JS / React / Vue / Angular | Tag imports with user ID and custom metadata |
| [Handling Import Failures Gracefully](docs/snippets/csvbox-error-handling.md) | React / Vue | Three-state handler: success, partial, error |
| [Custom Validation Functions](docs/snippets/csvbox-custom-validation-function.md) | JavaScript | Row-level cross-field checks and column-level duplicate detection |
| [Custom React Hook for CSVBox](docs/snippets/csvbox-react-hook.md) | React / TypeScript | Reusable useCSVBox hook for shared import state |

## Help & Troubleshooting

| Title | Topic | Description |
|-------|-------|-------------|
| [Why Columns Don't Auto-Map](docs/help/csvbox-column-matching-faq.md) | Column Mapping | Causes and fixes for failed auto-mapping |
| [Common Errors Reference](docs/help/csvbox-common-errors.md) | Debugging | Full error reference table for frontend, webhook, and validation errors |
| [File Size Limits](docs/help/csvbox-file-size-limits.md) | Performance | Limits overview and strategies for large datasets |
| [How to Test CSVBox Locally](docs/help/csvbox-testing-imports.md) | Development | Test API, callback mode, ngrok, and sample CSV strategies |

## Contributing

Open a PR. Match the document format in [AGENTS.md](AGENTS.md).

## Official docs

https://help.csvbox.io
