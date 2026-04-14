---
title: "Custom React Hook for CSVBox Importer"
description: "A reusable useCSVBox React hook that encapsulates importer initialization, user setup, and import state management."
csvbox_features: ["CSVBoxImporter constructor", "setUser", "openModal", "callback"]
frameworks: ["React"]
tags: [csvbox, csv-import, react, react-hook, custom-hook, typescript]
---

# Custom React Hook for CSVBox Importer

> Encapsulate CSVBox initialization and import state into a reusable `useCSVBox` hook — share it across multiple components.

## What you'll build

A `useCSVBox` hook that:
- Initializes the CSVBoxImporter on mount
- Calls `setUser()` whenever the user object changes
- Exposes `openModal()` to trigger the importer
- Tracks import state (`idle`, `success`, `partial`, `error`)

## Prerequisites

- React 16.8+ project
- `@csvbox/csvboxjs` installed (`npm install @csvbox/csvboxjs`)

## Full example

`hooks/useCSVBox.ts`:

```typescript
import { useEffect, useRef, useState, useCallback } from 'react';
import CSVBoxImporter from '@csvbox/csvboxjs';

export type ImportStatus = 'idle' | 'success' | 'partial' | 'error';

export interface CSVBoxUser {
  user_id: string;
  [key: string]: string;
}

export interface CSVBoxImportResult {
  row_success: number;
  row_fail: number;
  import_id: number;
  sheet_id: number;
  sheet_name: string;
  custom_fields: Record<string, string>;
  rows?: Record<string, string>[];
}

export interface UseCSVBoxOptions {
  licenseKey: string;
  user: CSVBoxUser;
  onImport?: (result: boolean, data: CSVBoxImportResult) => void;
}

export interface UseCSVBoxReturn {
  openModal: () => void;
  status: ImportStatus;
  lastResult: CSVBoxImportResult | null;
  reset: () => void;
}

export function useCSVBox({
  licenseKey,
  user,
  onImport,
}: UseCSVBoxOptions): UseCSVBoxReturn {
  const importerRef = useRef<InstanceType<typeof CSVBoxImporter> | null>(null);
  const [status, setStatus] = useState<ImportStatus>('idle');
  const [lastResult, setLastResult] = useState<CSVBoxImportResult | null>(null);

  // Stable callback ref — avoids re-creating the importer when onImport changes
  const onImportRef = useRef(onImport);
  useEffect(() => {
    onImportRef.current = onImport;
  }, [onImport]);

  // Initialize the importer once on mount
  useEffect(() => {
    const callback = (result: boolean, data: CSVBoxImportResult) => {
      if (result) {
        setLastResult(data);
        setStatus(data.row_fail > 0 ? 'partial' : 'success');
      } else {
        setStatus('error');
        setLastResult(null);
      }
      onImportRef.current?.(result, data);
    };

    importerRef.current = new CSVBoxImporter(licenseKey, {}, callback);

    return () => {
      // Clean up on unmount
      importerRef.current = null;
    };
  }, [licenseKey]); // re-create if licenseKey changes

  // Update setUser() whenever user changes
  useEffect(() => {
    if (importerRef.current) {
      importerRef.current.setUser(user);
    }
  }, [user]);

  const openModal = useCallback(() => {
    if (importerRef.current) {
      importerRef.current.openModal();
    }
  }, []);

  const reset = useCallback(() => {
    setStatus('idle');
    setLastResult(null);
  }, []);

  return { openModal, status, lastResult, reset };
}
```

## Usage

### Basic usage

```tsx
import { useCSVBox } from '@/hooks/useCSVBox';

function ImportPage({ userId }: { userId: string }) {
  const { openModal, status, lastResult } = useCSVBox({
    licenseKey: 'YOUR_CSVBOX_LICENSE_KEY',
    user: { user_id: userId },
  });

  return (
    <div>
      <button onClick={openModal}>Import CSV</button>

      {status === 'success' && lastResult && (
        <p>{lastResult.row_success} rows imported successfully.</p>
      )}
      {status === 'partial' && lastResult && (
        <p>
          {lastResult.row_success} rows imported.{' '}
          {lastResult.row_fail} rows had errors.
        </p>
      )}
      {status === 'error' && <p>Import failed. Please try again.</p>}
    </div>
  );
}
```

### With onImport side effect

```tsx
import { useCSVBox } from '@/hooks/useCSVBox';
import { useQueryClient } from '@tanstack/react-query';

function ImportButton({ userId }: { userId: string }) {
  const queryClient = useQueryClient();

  const { openModal, status } = useCSVBox({
    licenseKey: 'YOUR_CSVBOX_LICENSE_KEY',
    user: { user_id: userId },
    onImport: (result, data) => {
      if (result) {
        // Invalidate the contacts query so the table refreshes
        queryClient.invalidateQueries({ queryKey: ['contacts'] });
        console.log(`Import ${data.import_id}: ${data.row_success} rows`);
      }
    },
  });

  return (
    <button onClick={openModal} disabled={status === 'idle' ? false : true}>
      {status === 'success' ? 'Imported!' : 'Import CSV'}
    </button>
  );
}
```

### Shared across multiple components

```tsx
// context/CSVBoxContext.tsx
import { createContext, useContext, ReactNode } from 'react';
import { useCSVBox, UseCSVBoxReturn } from '@/hooks/useCSVBox';

const CSVBoxContext = createContext<UseCSVBoxReturn | null>(null);

export function CSVBoxProvider({
  children,
  userId,
}: {
  children: ReactNode;
  userId: string;
}) {
  const csvbox = useCSVBox({
    licenseKey: process.env.NEXT_PUBLIC_CSVBOX_LICENSE_KEY!,
    user: { user_id: userId },
  });

  return (
    <CSVBoxContext.Provider value={csvbox}>
      {children}
    </CSVBoxContext.Provider>
  );
}

export function useCSVBoxContext() {
  const ctx = useContext(CSVBoxContext);
  if (!ctx) throw new Error('useCSVBoxContext must be used inside CSVBoxProvider');
  return ctx;
}
```

```tsx
// Any component that needs the importer
import { useCSVBoxContext } from '@/context/CSVBoxContext';

function Toolbar() {
  const { openModal } = useCSVBoxContext();
  return <button onClick={openModal}>Import</button>;
}
```

## Common errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| Importer re-initializes on every render | `licenseKey` or `user` object created inline (new ref each render) | Memoize the `user` object with `useMemo` or define it outside the component |
| `openModal` does nothing | `importerRef.current` is null because component unmounted | Ensure the hook is used in a mounted component; check that `licenseKey` is truthy |
| `setUser` not called before `openModal` | `useEffect` for `setUser` runs after `openModal` is called | The hook handles this; ensure `user.user_id` is populated before calling `openModal()` |
| Hook works in dev, fails in Next.js | SSR tries to run browser-only CSVBox code | Ensure the component using `useCSVBox` is a Client Component (`'use client'`) |

## Related docs

- [Add CSV Import to a React App](../guides/react-csv-import-csvbox.md)
- [TypeScript Types for Callbacks](csvbox-callback-types.md)
- [Handling Import Failures Gracefully](csvbox-error-handling.md)
