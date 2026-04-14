---
title: "Handle CSVBox Webhooks in Python (Flask / FastAPI)"
description: "Create a Python webhook handler using Flask or FastAPI that processes incoming CSVBox import payloads and saves rows to a database."
csvbox_features: ["webhook destination", "JSON payload", "import_status", "row_count"]
frameworks: ["Python", "Flask", "FastAPI"]
tags: [csvbox, csv-import, webhook, python, flask, fastapi, backend]
---

# Handle CSVBox Webhooks in Python (Flask / FastAPI)

> Build a Python endpoint that receives CSVBox import data via webhook and processes rows into your database.

## What you'll build

A Python web server (Flask **or** FastAPI) with a `POST /webhook/csvbox` route. When CSVBox completes an import it POSTs the JSON payload to this endpoint; the handler parses the payload and saves each imported row.

## Prerequisites

- csvbox.io account with a sheet and **Webhook** destination configured
- Python 3.9+
- `flask` or `fastapi` + `uvicorn` installed

## Step-by-step

---

### Flask implementation

#### 1. Install Flask

```bash
pip install flask
```

#### 2. Create the webhook handler

`app.py`:

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/webhook/csvbox", methods=["POST"])
def csvbox_webhook():
    payload = request.get_json(force=True)

    if not payload or "import_id" not in payload:
        return jsonify({"error": "Invalid payload"}), 400

    import_id     = payload["import_id"]
    sheet_name    = payload.get("sheet_name", "")
    import_status = payload.get("import_status", "")
    row_success   = payload.get("row_success", 0)
    row_fail      = payload.get("row_fail", 0)
    rows          = payload.get("rows", [])
    custom_fields = payload.get("custom_fields", {})

    print(
        f"[csvbox] import_id={import_id} sheet={sheet_name!r} "
        f"status={import_status} success={row_success} fail={row_fail} "
        f"user={custom_fields.get('user_id')}"
    )

    for row in rows:
        process_row(row, user_id=custom_fields.get("user_id"))

    # Always return 200 to confirm receipt
    return jsonify({"received": True}), 200


def process_row(row: dict, user_id: str | None) -> None:
    """Insert a single row into the database. Replace with your logic."""
    # row keys match your CSVBox column names
    print(f"  → row for user {user_id}: {row}")
    # Example DB insert:
    # db.execute(
    #     "INSERT INTO contacts (name, email, user_id) VALUES (%s, %s, %s)",
    #     (row.get("name"), row.get("email"), user_id)
    # )


if __name__ == "__main__":
    app.run(port=3000, debug=True)
```

#### 3. Run the Flask server

```bash
python app.py
# Server starts on http://localhost:3000
```

---

### FastAPI implementation

#### 1. Install FastAPI and Uvicorn

```bash
pip install fastapi uvicorn
```

#### 2. Define the payload models

`models.py`:

```python
from typing import Any
from pydantic import BaseModel


class CSVBoxRow(BaseModel):
    model_config = {"extra": "allow"}  # allow any column key


class CSVBoxPayload(BaseModel):
    import_id: int
    sheet_id: int | None = None
    sheet_name: str | None = None
    import_status: str | None = None
    row_count: int | None = None
    row_success: int | None = None
    row_fail: int | None = None
    original_filename: str | None = None
    custom_fields: dict[str, Any] | None = None
    column_mappings: list[dict[str, str]] | None = None
    rows: list[dict[str, Any]] = []
```

#### 3. Create the FastAPI webhook handler

`main.py`:

```python
import uvicorn
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import JSONResponse

from models import CSVBoxPayload

app = FastAPI()


@app.post("/webhook/csvbox")
async def csvbox_webhook(payload: CSVBoxPayload):
    custom_fields = payload.custom_fields or {}
    user_id = custom_fields.get("user_id")

    print(
        f"[csvbox] import_id={payload.import_id} "
        f"sheet={payload.sheet_name!r} "
        f"status={payload.import_status} "
        f"success={payload.row_success} fail={payload.row_fail} "
        f"user={user_id}"
    )

    for row in payload.rows:
        await process_row(row, user_id=user_id)

    return {"received": True, "processed": len(payload.rows)}


async def process_row(row: dict, user_id: str | None) -> None:
    """Persist a single imported row. Replace with your DB logic."""
    print(f"  → row for user {user_id}: {row}")
    # async with db.acquire() as conn:
    #     await conn.execute(
    #         "INSERT INTO contacts (name, email, user_id) VALUES ($1, $2, $3)",
    #         row.get("name"), row.get("email"), user_id
    #     )


if __name__ == "__main__":
    uvicorn.run("main:app", host="0.0.0.0", port=3000, reload=True)
```

#### 4. Run the FastAPI server

```bash
uvicorn main:app --host 0.0.0.0 --port 3000 --reload
```

---

### 5. Configure the webhook in CSVBox dashboard

1. Open your sheet → **Destinations** → **Webhook**
2. Set the URL to `https://yourdomain.com/webhook/csvbox`
3. Format: **JSON**
4. Save

For local development, expose port 3000 with [ngrok](https://ngrok.com):

```bash
ngrok http 3000
```

## Full example — FastAPI with error handling

```python
import uvicorn
from fastapi import FastAPI
from fastapi.responses import JSONResponse
from pydantic import BaseModel
from typing import Any

app = FastAPI()


class CSVBoxPayload(BaseModel):
    model_config = {"extra": "allow"}

    import_id: int
    sheet_name: str | None = None
    import_status: str | None = None
    row_success: int = 0
    row_fail: int = 0
    custom_fields: dict[str, Any] = {}
    rows: list[dict[str, Any]] = []


@app.post("/webhook/csvbox")
async def csvbox_webhook(payload: CSVBoxPayload):
    user_id = payload.custom_fields.get("user_id")

    print(
        f"[csvbox] import {payload.import_id} | "
        f"sheet={payload.sheet_name!r} | "
        f"status={payload.import_status} | "
        f"rows={len(payload.rows)} | user={user_id}"
    )

    errors = []
    for i, row in enumerate(payload.rows):
        try:
            await save_row(row, user_id=user_id)
        except Exception as exc:
            errors.append({"row_index": i, "error": str(exc)})

    if errors:
        print(f"[csvbox] {len(errors)} rows failed to save")

    # Return 200 even if some rows failed — log errors for manual review
    return {
        "received": True,
        "processed": len(payload.rows) - len(errors),
        "errors": len(errors),
    }


async def save_row(row: dict[str, Any], user_id: str | None) -> None:
    """Insert row into the database. Customize column names to match your sheet."""
    name  = row.get("name", "")
    email = row.get("email", "")
    phone = row.get("phone", "")

    # Extra columns the user uploaded but didn't map to template columns
    unmapped = row.get("_unmapped_data", {})

    print(f"  save: name={name!r} email={email!r} phone={phone!r} user={user_id}")
    # await db.execute(
    #     "INSERT INTO contacts (name, email, phone, user_id) VALUES ($1,$2,$3,$4)",
    #     name, email, phone, user_id
    # )


if __name__ == "__main__":
    uvicorn.run("main:app", host="0.0.0.0", port=3000, reload=True)
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `422 Unprocessable Entity` (FastAPI) | Payload shape doesn't match your Pydantic model | Add `model_config = {"extra": "allow"}` to accept any extra fields |
| Flask returns 400 to CSVBox | `request.get_json()` returns `None` | Use `force=True`: `request.get_json(force=True)` to parse even without correct `Content-Type` header |
| CSVBox keeps retrying the webhook | Your server returned a non-200 status | Always return 200 on receipt; handle errors internally and log them |
| `rows` list is empty | Sheet has "Send data in callback" enabled instead of webhook destination | Set the destination to **Webhook** in the CSVBox dashboard |
| `custom_fields` is an empty dict | `setUser()` was not called on the frontend | Call `importer.setUser({ user_id: '...' })` before `openModal()` |

## Related docs

- [Receive CSVBox Data in Express.js](csvbox-webhook-nodejs.md)
- [Server-Side Validation](csvbox-server-side-validation.md)
- [Webhook payload reference](../../research/csvbox-docs-summary.md#5-webhook-payload)
