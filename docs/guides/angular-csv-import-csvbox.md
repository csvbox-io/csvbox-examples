---
title: "Add CSV Import to an Angular App with CSVBox"
description: "Integrate the CSVBox importer into an Angular 14+ application using the @csvbox/angular package and handle import results in a service."
csvbox_features: ["CSVBoxButton component", "onImport callback", "setUser", "licenseKey"]
frameworks: ["Angular"]
tags: [csvbox, csv-import, excel-import, angular, typescript]
---

# Add CSV Import to an Angular App with CSVBox

> Add a guided CSV/Excel importer to your Angular 14+ application using the official `@csvbox/angular` adapter.

## What you'll build

An Angular component that renders the CSVBox import button and handles the import result callback. You'll wire the component into a feature module and use an Angular service to react to successful imports.

## Prerequisites

- csvbox.io account with a sheet configured and a **License Key**
- Angular 14+ project
- Node.js ≥ 16

## Step-by-step

### 1. Install the package

```bash
npm install @csvbox/angular
```

### 2. Import the CSVBox module

In your feature module (e.g. `import.module.ts`) or `AppModule`:

```typescript
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { CsvboxAngularModule } from '@csvbox/angular';

import { ImportPageComponent } from './import-page/import-page.component';

@NgModule({
  declarations: [ImportPageComponent],
  imports: [
    CommonModule,
    CsvboxAngularModule,  // registers the <app-csvbox-button> directive
  ],
})
export class ImportModule {}
```

For standalone components (Angular 17+):

```typescript
import { Component } from '@angular/core';
import { CsvboxAngularModule } from '@csvbox/angular';

@Component({
  selector: 'app-import-page',
  standalone: true,
  imports: [CsvboxAngularModule],
  templateUrl: './import-page.component.html',
})
export class ImportPageComponent {}
```

### 3. Use the component in a template

`import-page.component.html`:

```html
<div class="import-section">
  <app-csvbox-button
    [licenseKey]="licenseKey"
    [user]="user"
    (onImport)="handleImport($event)"
  >
    Import CSV
  </app-csvbox-button>

  <p *ngIf="statusMessage" [class]="statusClass">{{ statusMessage }}</p>
</div>
```

### 4. Write the component class

`import-page.component.ts`:

```typescript
import { Component, OnInit } from '@angular/core';

interface CSVBoxData {
  row_success: number;
  row_fail: number;
  import_id: number;
  sheet_name: string;
  custom_fields: Record<string, string>;
}

@Component({
  selector: 'app-import-page',
  templateUrl: './import-page.component.html',
})
export class ImportPageComponent implements OnInit {
  licenseKey = 'YOUR_CSVBOX_LICENSE_KEY';
  user: Record<string, string> = {};

  statusMessage = '';
  statusClass = '';

  ngOnInit(): void {
    // Replace with your auth service
    this.user = {
      user_id: 'user_demo_123',  // required
      plan: 'pro',               // optional custom fields
    };
  }

  handleImport(event: [boolean, CSVBoxData]): void {
    const [result, data] = event;

    if (result) {
      const partial = data.row_fail > 0;
      this.statusMessage = partial
        ? `${data.row_success} rows imported. ${data.row_fail} rows had errors.`
        : `All ${data.row_success} rows imported successfully.`;
      this.statusClass = partial ? 'text-warning' : 'text-success';
    } else {
      this.statusMessage = 'Import failed. Please check your file.';
      this.statusClass = 'text-danger';
    }
  }
}
```

### 5. Inject the current user from your auth service

```typescript
import { Component, OnInit } from '@angular/core';
import { AuthService } from '../auth/auth.service';

@Component({ ... })
export class ImportPageComponent implements OnInit {
  licenseKey = 'YOUR_CSVBOX_LICENSE_KEY';
  user: Record<string, string> = {};

  constructor(private auth: AuthService) {}

  ngOnInit(): void {
    const currentUser = this.auth.currentUser;
    this.user = {
      user_id:  currentUser.id,      // required by CSVBox
      org_id:   currentUser.orgId,   // custom field
      plan:     currentUser.plan,    // custom field
    };
  }
}
```

## Full example

`import-page.component.ts` — complete:

```typescript
import { Component, OnInit } from '@angular/core';
import { CommonModule } from '@angular/common';
import { CsvboxAngularModule } from '@csvbox/angular';

interface CSVBoxData {
  row_success: number;
  row_fail: number;
  import_id: number;
  sheet_name: string;
  custom_fields: Record<string, string>;
}

type ImportStatus = 'idle' | 'success' | 'partial' | 'error';

@Component({
  selector: 'app-import-page',
  standalone: true,
  imports: [CommonModule, CsvboxAngularModule],
  template: `
    <section class="import-page">
      <h2>Import Data</h2>
      <p>Upload a CSV or Excel file to import records.</p>

      <app-csvbox-button
        [licenseKey]="licenseKey"
        [user]="user"
        (onImport)="handleImport($event)"
      >
        Import CSV / Excel
      </app-csvbox-button>

      <div *ngIf="status !== 'idle'" class="import-status" [ngClass]="statusClass">
        {{ statusMessage }}
      </div>
    </section>
  `,
})
export class ImportPageComponent implements OnInit {
  licenseKey = 'YOUR_CSVBOX_LICENSE_KEY';
  user: Record<string, string> = {};

  status: ImportStatus = 'idle';
  statusMessage = '';

  get statusClass(): Record<string, boolean> {
    return {
      'alert-success':  this.status === 'success',
      'alert-warning':  this.status === 'partial',
      'alert-danger':   this.status === 'error',
    };
  }

  ngOnInit(): void {
    // Replace with your auth service
    this.user = { user_id: 'user_demo_123' };
  }

  handleImport(event: [boolean, CSVBoxData]): void {
    const [result, data] = event;

    if (result) {
      if (data.row_fail > 0) {
        this.status = 'partial';
        this.statusMessage =
          `${data.row_success} rows imported. ${data.row_fail} rows had errors.`;
      } else {
        this.status = 'success';
        this.statusMessage = `All ${data.row_success} rows imported successfully.`;
      }
    } else {
      this.status = 'error';
      this.statusMessage = 'Import failed. Please check your file and try again.';
    }
  }
}
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `app-csvbox-button` not recognized | `CsvboxAngularModule` not imported in the module | Add `CsvboxAngularModule` to the `imports` array in the module or standalone component |
| `(onImport)` event handler type error | Event payload is `[boolean, data]` tuple | Type the handler parameter as `event: [boolean, CSVBoxData]` and destructure |
| License key undefined | Env variable not exposed to Angular | Add to `environment.ts`: `csvboxLicenseKey: 'YOUR_KEY'` and reference via `environment.csvboxLicenseKey` |
| Modal opens but closes immediately | Angular change detection interferes | This is a known issue with some Angular versions; try `ChangeDetectionStrategy.OnPush` or wrap in `NgZone.runOutsideAngular` |

## Related docs

- [Official CSVBox Angular adapter](https://github.com/csvbox-io/angular-adapter)
- [Add CSV Import to a React App](react-csv-import-csvbox.md)
- [TypeScript Types for CSVBox Callbacks](../snippets/csvbox-callback-types.md)
