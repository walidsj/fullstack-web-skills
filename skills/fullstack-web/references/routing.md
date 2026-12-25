# Frontend: setup, routing dan state

## Setup

`main.tsx` hanya merender `App`. Semua provider dan import CSS global ada di `App.tsx`, dan setup seperti client oRPC dan `queryClient` ada di `src/lib/`.

```tsx
// src/main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";

import { App } from "@/App";

const root = document.getElementById("root")!;

createRoot(root).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

```tsx
// src/App.tsx
import { QueryClientProvider } from "@tanstack/react-query";
import { RouterProvider } from "@tanstack/react-router";

import { ThemeProvider } from "@/components/ThemeProvider";
import { queryClient } from "@/lib/query-client";
import { router } from "@/lib/router";
import "@/styles/globals.css";

export function App() {
  return (
    <ThemeProvider>
      <QueryClientProvider client={queryClient}>
        <RouterProvider router={router} />
      </QueryClientProvider>
    </ThemeProvider>
  );
}
```

```ts
// src/lib/query-client.ts
import { QueryClient } from "@tanstack/react-query";

export const queryClient = new QueryClient();
```

```ts
// src/lib/orpc.ts
import type { RouterClient } from "@orpc/server";

import { createORPCClient } from "@orpc/client";
import { RPCLink } from "@orpc/client/fetch";
import { createTanstackQueryUtils } from "@orpc/tanstack-query";

import type { router } from "#server/router";

// Cookie login dikirim browser sendiri, jadi tidak perlu header authorization
const link = new RPCLink({
  url: "/rpc",
  origin: location.origin,
});

const client: RouterClient<typeof router> = createORPCClient(link);

export const orpc = createTanstackQueryUtils(client);
```

Data dibaca dengan `orpc.x.queryOptions()` dan diubah dengan `orpc.x.mutationOptions()`, lalu disegarkan dengan `orpc.x.key()`. Router diimpor dengan `import type`, jadi kode server tidak ikut masuk ke bundle frontend.

**Hindari:**

- Provider di `main.tsx`.
- Query key buatan sendiri atau custom hook pembungkus seperti `useTodos()` untuk satu pemakaian. Pakai `queryOptions()`, `mutationOptions()` dan `.key()` dari oRPC langsung.
- Import router tanpa `import type` di client.
- Membaca token dari `localStorage` lalu mengirimnya lewat header. Token dibawa cookie `httpOnly` dari server ([auth.md](auth.md)).
- `enabled: false` untuk query bersyarat. Pakai `skipToken` dari TanStack Query sebagai `input`, misalnya `orpc.todo.find.queryOptions({ input: id ? { id } : skipToken })`.

## Routing dengan TanStack Router

Pakai TanStack Router dengan file-based routing. Kalau halaman butuh SSR, pakai TanStack Start, yang dibangun di atas TanStack Router, jadi pola route di bawah tetap sama. Setup Start tidak dibahas di skill ini.

Halaman ditulis langsung di file route-nya di `src/routes/`. Loader mengisi cache dengan `queryClient.query({ ...options, staleTime: "static" })` (pengganti `ensureQueryData` yang sudah deprecated: langsung memakai cache kalau sudah ada, dan hanya fetch kalau cache masih kosong), lalu halaman membaca data yang sama dengan `useSuspenseQuery`, jadi `data` selalu ada dan tidak perlu cek `isPending` atau `error`. Loading dan error ditangani router lewat `DefaultPending` dan `DefaultError`.

```ts
// src/lib/router.ts
import { createRouter } from "@tanstack/react-router";

import { DefaultError } from "@/components/DefaultError";
import { DefaultPending } from "@/components/DefaultPending";
import { queryClient } from "@/lib/query-client";
import { routeTree } from "@/routeTree.gen";

export const router = createRouter({
  routeTree,
  context: { queryClient },
  defaultPreload: "intent",
  defaultPendingComponent: DefaultPending,
  defaultErrorComponent: DefaultError,
  scrollRestoration: true,
});

declare module "@tanstack/react-router" {
  interface Register {
    router: typeof router;
  }
}
```

```tsx
// src/routes/__root.tsx
import type { QueryClient } from "@tanstack/react-query";

import { createRootRouteWithContext, Outlet } from "@tanstack/react-router";

import { Toaster } from "@/components/ui/Toast";

interface RouterContext {
  queryClient: QueryClient;
}

export const Route = createRootRouteWithContext<RouterContext>()({ component: RootLayout });

function RootLayout() {
  return (
    <>
      <main className="mx-auto max-w-3xl p-4">
        <Outlet />
      </main>
      <Toaster />
    </>
  );
}
```

Contoh halaman daftar (`index.tsx`) dan halaman dengan parameter (`todos.$id.tsx`) ada di [crud.md](crud.md).

Fallback dibuat satu file per komponen, mirip `loading.tsx` dan `error.tsx` di Next.js:

```tsx
// src/components/DefaultPending.tsx
import { Spinner } from "@/components/ui/Spinner";

export function DefaultPending() {
  return (
    <div className="flex items-center gap-2 p-4 text-sm text-muted-foreground">
      <Spinner />
      Memuat...
    </div>
  );
}
```

```tsx
// src/components/DefaultError.tsx
import type { ErrorComponentProps } from "@tanstack/react-router";

import { useQueryErrorResetBoundary } from "@tanstack/react-query";
import { useRouter } from "@tanstack/react-router";
import { useEffect } from "react";

import { Alert, AlertDescription, AlertTitle } from "@/components/ui/Alert";
import { Button } from "@/components/ui/Button";

export function DefaultError({ error }: ErrorComponentProps) {
  const router = useRouter();
  const queryErrorResetBoundary = useQueryErrorResetBoundary();
  const message = error instanceof Error ? error.message : "Gagal memuat halaman";

  useEffect(() => {
    queryErrorResetBoundary.reset();
  }, [queryErrorResetBoundary]);

  return (
    <div className="flex flex-col items-start gap-3 p-4">
      <Alert className="w-full" variant="danger">
        <AlertTitle>Terjadi kesalahan</AlertTitle>
        <AlertDescription>{message}</AlertDescription>
      </Alert>
      <Button
        onClick={() => {
          void router.invalidate();
        }}
        size="sm"
        variant="outline"
      >
        Coba lagi
      </Button>
    </div>
  );
}
```

Cara kerjanya:

- `queryClient` masuk lewat `context` router, sedangkan `orpc` di-import langsung di route.
- `DefaultPending` tampil selama loader berjalan, setelah sekitar 1 detik secara default (`defaultPendingMs`).
- `DefaultError` tampil kalau loader atau query gagal. Tombol “Coba lagi” memanggil `router.invalidate()`, yang menjalankan ulang loader dan mereset error boundary.
- Route yang butuh tampilan sendiri cukup mengisi `pendingComponent` atau `errorComponent` di `createFileRoute`. Beda dengan Next.js, TanStack Router tidak membaca nama file.
- `defaultPreload: "intent"` memuat data saat link di-hover.
- Halaman dengan parameter cukup satu file, misalnya `src/routes/todos.$id.tsx`, lalu dibaca dengan `Route.useParams()`.

**Hindari:**

- Halaman yang ditulis di `src/components/` lalu diimpor ke route. `components/` dan features/ hanya untuk potongan seperti form, sidebar dan layout.
- `useQuery` dengan cek `isPending` dan `error` manual di halaman. Pakai `useSuspenseQuery`.
- `queryClient.ensureQueryData(...)` atau `fetchQuery(...)` yang sudah deprecated di TanStack Query. Pakai `queryClient.query({ ...options, staleTime: "static" })`.
- Mencampur route manual (code-based) dengan file-based di satu proyek.
- Layout route bersarang untuk satu halaman saja.
- Mengedit `routeTree.gen.ts` dengan tangan.

## State React

Data dari server dibaca lewat TanStack Query. State lokal cukup `useState`, nilai turunan dihitung langsung saat render, dan aksi user ditangani di event handler.

```tsx
// src/features/todo/TodoSearch.tsx
import { useState } from "react";

import { Input } from "@/components/ui/Input";

export function TodoSearch({ titles }: { titles: string[] }) {
  const [query, setQuery] = useState("");
  const results = titles.filter((title) => title.includes(query)); // dihitung, bukan disimpan di state

  return (
    <div>
      <Input onValueChange={setQuery} value={query} />
      <p>{results.length} hasil</p>
    </div>
  );
}
```

**Hindari:**

- State yang isinya bisa dihitung dari state lain, plus `useEffect` untuk menyinkronkannya.
- `useEffect` untuk fetch data dari API sendiri. Pakai loader dan `useSuspenseQuery`.
- `useMemo` dan `useCallback` di mana-mana. Pakai hanya untuk hitungan yang terbukti berat.
- Menyalin data dari query ke `useState` sendiri. Pakai `data` langsung.
- Store global (Redux, Zustand) atau Context untuk data yang cuma dipakai satu atau dua level komponen.
