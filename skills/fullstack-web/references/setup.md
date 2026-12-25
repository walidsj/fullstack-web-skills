# Setup proyek

Satu repo, satu `package.json`, satu server Vite yang melayani React dan API Nitro sekaligus. Nitro jalan sebagai plugin Vite, jadi frontend dan backend jalan di satu `vite dev` dan di-build ke satu folder `.output/`.

**Struktur folder:**

```
my-app/
├── index.html
├── package.json
├── bunfig.toml
├── prisma.config.ts
├── tsconfig.json
├── vite.config.ts
├── ecosystem.config.cjs      (PM2)
├── uploads/                  (file upload, jangan masuk git)
├── src/                      -> @/...
│   ├── main.tsx
│   ├── App.tsx
│   ├── env.ts                (opsional, saat frontend butuh env VITE_*)
│   ├── routeTree.gen.ts      (dibuat plugin router, jangan diedit)
│   ├── components/
│   │   ├── DataTable.tsx     (tabel + pagination, TanStack Table)
│   │   ├── DefaultError.tsx
│   │   ├── DefaultPending.tsx
│   │   ├── ModeToggle.tsx
│   │   ├── ThemeProvider.tsx
│   │   └── ui/               (komponen dasar di atas @ui-sdk dan komponen tambahan)
│   │       ├── Alert.tsx
│   │       ├── Badge.tsx
│   │       ├── Button.tsx
│   │       ├── Card.tsx
│   │       ├── Checkbox.tsx
│   │       ├── Dialog.tsx
│   │       ├── Empty.tsx
│   │       ├── Field.tsx
│   │       ├── FileInput.tsx
│   │       ├── Input.tsx
│   │       ├── Menu.tsx
│   │       ├── PasswordInput.tsx
│   │       ├── Popover.tsx
│   │       ├── Select.tsx
│   │       ├── Spinner.tsx
│   │       ├── Table.tsx
│   │       ├── Toast.tsx
│   │       └── Tooltip.tsx
│   ├── features/             (potongan per fitur)
│   │   ├── attachment/
│   │   │   └── AttachmentPanel.tsx
│   │   ├── auth/
│   │   │   ├── LoginForm.tsx
│   │   │   └── LogoutButton.tsx
│   │   ├── form/
│   │   │   ├── DynamicForm.tsx
│   │   │   └── FormBuilder.tsx
│   │   ├── role/
│   │   │   └── RoleForm.tsx
│   │   └── todo/
│   │       ├── TodoActions.tsx
│   │       ├── TodoForm.tsx
│   │       └── TodoSearch.tsx
│   ├── lib/
│   │   ├── orpc.ts
│   │   ├── query-client.ts
│   │   └── router.ts
│   ├── routes/
│   │   ├── __root.tsx
│   │   ├── _authed.tsx       (layout halaman yang butuh login)
│   │   ├── _authed/
│   │   │   ├── forms.new.tsx
│   │   │   ├── index.tsx
│   │   │   ├── notes.tsx
│   │   │   ├── roles.tsx     (penjaga semua halaman /roles)
│   │   │   ├── roles.index.tsx
│   │   │   ├── roles.$id.tsx
│   │   │   ├── todos.$id.tsx
│   │   │   └── users.tsx
│   │   ├── forms.$id.tsx     (form isian, tanpa login)
│   │   └── login.tsx
│   ├── styles/
│   │   └── globals.css
│   └── utils/
│       ├── date.ts
│       ├── download-file.ts
│       └── form-errors.ts
└── server/                   -> #server/...
    ├── env.ts
    ├── router.ts
    ├── lib/                  (setup library / integrasi)
    │   └── orpc.ts
    ├── modules/
    │   ├── attachment.ts
    │   ├── attachment.schema.ts
    │   ├── auth.ts
    │   ├── auth.schema.ts
    │   ├── form.ts
    │   ├── form.schema.ts
    │   ├── note.ts
    │   ├── note.schema.ts
    │   ├── role.ts
    │   ├── role.schema.ts
    │   ├── todo.ts
    │   ├── todo.schema.ts    (schema zod, dipakai juga di frontend)
    │   ├── todo.test.ts
    │   ├── user.ts
    │   └── user.schema.ts
    ├── prisma/
    │   ├── contract.prisma
    │   ├── contract.json     (hasil db:emit)
    │   ├── contract.d.ts     (hasil db:emit)
    │   ├── db.ts
    │   └── seed.ts           (role Admin pertama)
    ├── routes/
    │   └── rpc/
    │       └── [...].ts
    └── utils/                (helper sistem / domain)
        ├── auth-cookie.ts
        ├── jwt.ts
        └── permissions.ts    (daftar kunci permission, dipakai juga di frontend)
```

Isi tiap folder:

- **`src/components/`:** potongan umum yang dipakai lintas fitur, seperti layout, tema (ThemeProvider, ModeToggle) dan fallback (`DefaultPending`, `DefaultError`). Halaman tidak ditulis di sini.
- **`src/features/<fitur>/`:** potongan yang hanya dipakai satu fitur, misalnya `features/todo/TodoForm.tsx` dan `features/auth/LoginForm.tsx`. Satu folder per fitur, file komponen langsung di dalamnya, tanpa `index.ts`. Kalau sebuah potongan mulai dipakai di beberapa fitur, pindahkan ke `src/components/`.
- **`src/components/ui/`:** satu pintu impor untuk komponen dasar di atas `@ui-sdk/react` dengan tampilan bawaan `@ui-sdk/core/web.css` (Button, Checkbox, Input, PasswordInput, FileInput, Field, Select, Menu, Dialog, AlertDialog, Popover, Toast, Tooltip) dan komponen tambahan ala shadcn (Alert, Badge, Card, Empty, Spinner, Table, dll.; katalog lengkap di [components.md](components.md)). Komponen lain selalu mengimpor dari folder ini, bukan langsung dari `@ui-sdk`.
- **`src/utils/`:** fungsi bantu kecil yang dipakai di beberapa tempat, misalnya `setServerErrors`.
- **`src/lib/`:** khusus setup library: client oRPC, `queryClient` dan router.
- **`src/routes/`:** halaman, satu file per route.
- **`server/modules/`:** procedure oRPC per fitur, digabung di `server/router.ts`.
- **`server/lib/`:** khusus setup library dan integrasi eksternal (seperti `orpc.ts`: context, `base` dengan error, dan middleware; atau nanti `s3.ts`, `mailer.ts`).
- **`server/utils/`:** fungsi bantu yang menyentuh aturan/logika sistem aplikasi, seperti `auth-cookie.ts`, `jwt.ts`, dan `permissions.ts`.

**Paket yang dipasang.** Semua paket yang dipakai di skill ini, dipasang sekaligus. Versi tidak ditulis supaya Bun memasang yang terbaru, dengan tiga pengecualian. Paket oRPC memakai tag `@beta`, karena semua contoh di skill ini mengikuti oRPC v2 (docs resmi sekarang v2, dan tanpa tag Bun akan memasang v1). Paket Prisma dikunci ke 8.0 supaya semuanya tetap satu versi, dan `temporal-polyfill` ikut dipasang untuk tipe `temporal.*` milik Prisma 8 (jika runtime belum punya `Temporal` bawaan, impor `"temporal-polyfill/full/global"` di baris pertama `server/prisma/db.ts`). TanStack Table dikunci ke v8, karena v9 mengganti API-nya (`useReactTable` dan `getCoreRowModel` tidak ada lagi) dan [pagination.md](pagination.md) memakai v8.

```bash
# dependencies
bun add react react-dom nitro \
  @tanstack/react-query @tanstack/react-router @tanstack/react-table@^8 @tanstack/redact \
  @orpc/server@beta @orpc/client@beta @orpc/tanstack-query@beta \
  zod date-fns @t3-oss/env-core jose \
  react-hook-form @hookform/resolvers \
  @ui-sdk/react @ui-sdk/core cn class-variance-authority lucide-react \
  @prisma/orm-postgres@~8.0.1 @prisma/orm-target-postgres@~8.0.1 \
  @prisma/orm-family-sql@~8.0.1 @prisma/orm-framework@~8.0.1 @prisma/orm-toolchain@~8.0.1 \
  pg temporal-polyfill

# devDependencies
bun add -d vite @vitejs/plugin-react tailwindcss @tailwindcss/vite \
  @tanstack/router-plugin typescript @types/bun @types/react @types/react-dom @types/pg \
  prisma@~8.0.1 eslint-plugin-perfectionist \
  @tanstack/eslint-plugin-router @tanstack/eslint-plugin-query
```

`bun fmt`, `bun lint` dan `bun test` sudah bawaan Bun, jadi tidak perlu paket formatter, linter atau test runner tambahan. Stack ini butuh Bun 1.5 ke atas, karena `bun lint` baru ada di versi itu.

```json
// package.json (bagian yang ditulis sendiri; dependencies diisi otomatis oleh bun add)
{
  "type": "module",
  "scripts": {
    "dev": "bunx --bun vite",
    "build": "bunx --bun vite build",
    "start": "bun run .output/server/index.mjs",
    "test": "bun test",
    "db:emit": "bunx --bun prisma contract emit",
    "db:plan": "bunx --bun prisma migration plan --name",
    "db:migrate": "bunx --bun prisma db migrate",
    "db:seed": "bun server/prisma/seed.ts"
  }
}
```

`--bun` memaksa Vite dan Prisma CLI jalan di Bun, bukan Node.

```typescript
// vite.config.ts
import tailwindcss from "@tailwindcss/vite";
import { redact } from "@tanstack/redact/vite";
import { tanstackRouter } from "@tanstack/router-plugin/vite";
import react from "@vitejs/plugin-react";
import { nitro } from "nitro/vite";
import { defineConfig } from "vite";

export default defineConfig({
  resolve: { tsconfigPaths: true },
  server: { port: 3000 },
  plugins: [
    tanstackRouter({ target: "react", autoCodeSplitting: true }), // harus sebelum react()
    react(),
    redact(), // ganti runtime react/react-dom di bundle client dengan TanStack Redact
    tailwindcss(),
    nitro({ serverDir: "./server", preset: "bun", ignore: ["modules/**"] }),
  ],
});
```

`redact()` dari `@tanstack/redact/vite` mengganti runtime `react` dan `react-dom` di bundle client saat build untuk memperkecil ukuran bundle tanpa mengubah kode aplikasi (import di kode tetap dari `"react"` dan `"react-dom"`). Untuk SPA tanpa SSR yang tidak memakai `hydrateRoot`, bisa juga pakai `redact({ features: { hydration: false } })`. Semua config Nitro ditaruh di `nitro()` di `vite.config.ts`, tanpa file `nitro.config.ts`. `serverDir` wajib diisi karena Nitro tidak memindai folder apa pun secara default. `ignore: ["modules/**"]` juga wajib: Nitro menganggap isi `server/modules/` sebagai modul Nitro, dan tanpa baris ini build gagal di file `*.schema.ts`.

`index.html` di root. Judulnya ditulis langsung; env hanya dibaca lewat `clientEnv`.

```html
<!doctype html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My App</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

`.gitignore` di root. `bun lint` melewati file yang ada di sini, jadi hasil build tidak ikut di-lint. `routeTree.gen.ts`, `contract.json` dan `contract.d.ts` tetap di-commit.

```gitignore
node_modules/
.output/
.env
uploads/
```

```json
// tsconfig.json
{
  "extends": "nitro/tsconfig",
  "compilerOptions": {
    "lib": ["ESNext", "DOM", "DOM.Iterable"],
    "jsx": "react-jsx",
    "types": ["vite/client", "@types/bun"],
    "paths": {
      "@/*": ["./src/*"],
      "#server/*": ["./server/*"]
    }
  }
}
```

`vite/client` memberi tipe untuk `import.meta.env` dan import aset di frontend. `@types/bun` memberi tipe untuk API Bun dan `bun:test`.

**Hindari:**

- Monorepo atau workspaces untuk satu app.
- Folder `hooks/`, `services/` atau `types/` sejak hari pertama. `components/`, `features/`, `utils/`, `lib/` dan `routes/` sudah cukup. Fungsi bantu masuk `utils/`, bukan `lib/`.
- File barrel `index.ts` yang cuma meneruskan export.
- Memisahkan backend ke repo atau server lain kalau Nitro di Vite sudah cukup.
- File `nitro.config.ts` terpisah.

## Env dengan t3-env

Config dibaca lewat `@t3-oss/env-core` dengan zod, dipisah jadi satu file untuk client dan satu untuk server. Kode lain mengimpor `clientEnv` atau `serverEnv`, bukan membaca `import.meta.env` atau `process.env` langsung.

```ts
// src/env.ts  ->  import { clientEnv } from "@/env" (buat saat frontend butuh env VITE_*)
import { createEnv } from "@t3-oss/env-core";

export const clientEnv = createEnv({
  clientPrefix: "VITE_",
  client: {
    // tambahkan variabel VITE_* dengan schema zod di sini saat dibutuhkan
  },
  runtimeEnv: import.meta.env,
  emptyStringAsUndefined: true,
});
```

```ts
// server/env.ts  ->  import { serverEnv } from "#server/env"
import { createEnv } from "@t3-oss/env-core";
import { z } from "zod";

export const serverEnv = createEnv({
  server: {
    DATABASE_URL: z.url(),
    JWT_SECRET: z.string().min(32),
    NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
  },
  runtimeEnv: process.env,
  emptyStringAsUndefined: true,
});
```

Variabel client wajib berawalan `VITE_`, karena hanya itu yang dikirim Vite ke browser. Rahasia hanya ada di `server/env.ts`, jadi tidak pernah ikut ke bundle frontend. Kalau ada variabel yang kurang, `serverEnv` langsung gagal saat start, jadi kesalahan config cepat ketahuan.

**Hindari:**

- Membaca `process.env` atau `import.meta.env` langsung di kode lain. Pengecualian hanya `prisma.config.ts`, yang dijalankan CLI Prisma di luar aplikasi.
- Menaruh rahasia di variabel `VITE_`.

## Lint dan format

Pakai formatter dan linter bawaan Bun, `bun fmt` dan `bun lint` (butuh Bun 1.5 ke atas). Pengaturan keduanya ada di `bunfig.toml`.

```toml
# bunfig.toml
[fmt]
printWidth = 100

[lint]
typeAware = true # aturan yang butuh info tipe, misalnya no-floating-promises
plugins = [
  "eslint-plugin-perfectionist",
  "@tanstack/eslint-plugin-router",
  "@tanstack/eslint-plugin-query",
]

[lint.categories]
suspicious = "warn"
perf = "warn"

[lint.rules]
"perfectionist/sort-imports" = "warn"
"perfectionist/sort-named-imports" = "warn"
"perfectionist/sort-jsx-props" = "warn"

# TanStack Router: isi preset react-recommended-type-checked
"@tanstack/router/create-route-property-order" = "warn"
"@tanstack/router/route-param-names" = "error"
"@tanstack/router/no-unselected-router-state" = "warn"
"@tanstack/router/prefer-structural-sharing" = "warn"

# TanStack Query: isi preset recommended
"@tanstack/query/exhaustive-deps" = "error"
"@tanstack/query/no-rest-destructuring" = "warn"
"@tanstack/query/stable-query-client" = "error"
"@tanstack/query/no-unstable-deps" = "error"
"@tanstack/query/infinite-query-property-order" = "error"
"@tanstack/query/no-void-query-fn" = "error"
"@tanstack/query/mutation-property-order" = "error"

"@typescript-eslint/only-throw-error" = "off" # throw redirect() dari TanStack Router bukan Error
```

Cara kerjanya:

- **React dan TypeScript:** tanpa config pun, `bun lint` sudah menyalakan aturan recommended ESLint, typescript-eslint, dan aturan React seperti `rules-of-hooks`, `exhaustive-deps` dan `jsx-key` kalau `react` ada di `package.json`. `bun lint` tidak punya preset atau `extends`, jadi tidak ada yang perlu dipasang.
- **`typeAware = true`** menambah aturan yang butuh info tipe, misalnya `@typescript-eslint/no-floating-promises` untuk promise yang lupa di-`await`. Promise yang memang tidak ditunggu, seperti `invalidateQueries` dan `navigate` di `onSuccess`, ditandai dengan `void`.
- **Warning `react-perf`** (fungsi atau objek baru sebagai prop) dibiarkan. Jangan menambah `useCallback` atau `useMemo` hanya untuk menghilangkannya.
- **Perfectionist** dimuat sebagai plugin ESLint lewat `plugins`, lalu aturannya dinyalakan satu per satu di `[lint.rules]`. Tiga aturan di atas mengurutkan import, isi `{ }` di named import, dan props JSX memakai setelan default perfectionist (urutan kelompoknya ada di `SKILL.md`), karena docs Bun belum menunjukkan cara memberi opsi ke aturan plugin.
- **TanStack Router dan Query** dimuat dengan nama package-nya, dan awalan aturannya `@tanstack/router/` dan `@tanstack/query/`. Karena preset tidak bisa dipakai, isi preset `react-recommended-type-checked` (Router) dan `recommended` (Query) ditulis satu per satu. Aturan ini juga menjaga urutan properti, misalnya `loader` sebelum `component` di route dan `onMutate` sebelum `onError` di mutation.
- **Sebelum commit:** jalankan `bun lint --fix` lalu `bun fmt`. Di CI pakai `bun lint` dan `bun fmt --check` (gagal kalau ada file yang belum rapi).

**Hindari:**

- ESLint, Prettier atau Biome di samping `bun fmt` dan `bun lint`.
- Mematikan banyak aturan lint sekaligus hanya supaya check lulus.
