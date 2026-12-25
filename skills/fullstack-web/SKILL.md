---
name: fullstack-web
description: Pola kode untuk web app fullstack TypeScript dengan Bun, Vite, Nitro, oRPC v2, Prisma 8 + PostgreSQL, TanStack Router/Query/Table/Redact, react-hook-form, zod, date-fns, @ui-sdk/react dan Tailwind v4. Pakai saat membuat proyek baru dengan stack ini, atau saat menulis, mengubah atau me-review kode di proyek yang memakainya.
---

# Fullstack web

Satu repo, satu `package.json`, satu server Vite: React di `src/`, API Nitro + oRPC di `server/`. Tujuannya kode yang jelas dan mudah dibaca manusia, bukan kode sesingkat atau selengkap mungkin.

## Alur kerja

1. **Lihat proyeknya dulu.** Baca `package.json` dan fitur yang paling mirip. Kalau proyek sudah punya pola yang konsisten dan berbeda dari skill ini, ikuti pola proyek dan sebutkan bedanya ke user.
2. **Baca reference yang cocok** dari tabel di bawah sebelum menulis kode. Library di stack ini baru ganti API (oRPC v2, Prisma 8, UI SDK beta), jadi contoh di reference lebih bisa dipercaya daripada ingatan. Selesai kalau setiap bagian yang akan disentuh punya reference yang sudah dibaca.
3. **Tulis dari data ke tampilan:** contract + `db:emit` + migration → `<fitur>.schema.ts` → procedure → pasang di `server/router.ts` → form dan komponen → route. Lewati langkah yang tidak dibutuhkan.
4. **Periksa.** Jalankan `bun run build` (juga memperbarui `routeTree.gen.ts`), `bunx tsc --noEmit`, `bun lint --fix`, `bun fmt`, dan `bun test` kalau ada test yang terkait. Lalu cocokkan perubahan dengan daftar **Hindari** di setiap reference yang dibaca. Selesai kalau semua perintah lolos dan tidak ada poin Hindari yang dilanggar; yang tidak bisa dijalankan disebutkan ke user.

## Reference

| Yang dikerjakan | Baca |
| --- | --- |
| Proyek baru, struktur folder, paket, config Vite/TypeScript, env, lint | [setup.md](references/setup.md) |
| Procedure, middleware, error, handler oRPC, webhook atau route Nitro biasa | [backend.md](references/backend.md) |
| Model, relasi, query, migration | [database.md](references/database.md) |
| `App.tsx`, client oRPC, halaman, loader, dialog berbasis route (`<Outlet />`), state React | [routing.md](references/routing.md) |
| Form dan error validasi per field | [form.md](references/form.md) |
| Format, parsing, dan perhitungan tanggal/waktu (`date-fns`) | [date.md](references/date.md) |
| Komponen di `src/components/ui/`, dialog, menu, select, popover | [ui.md](references/ui.md) |
| Menambah komponen UI baru, katalog `@ui-sdk/react` dan komponen tambahan ala shadcn | [components.md](references/components.md) |
| `globals.css`, warna tema, dark mode | [theme.md](references/theme.md) |
| Fitur CRUD dari server sampai halaman | [crud.md](references/crud.md) |
| Daftar, login, logout, halaman yang butuh login | [auth.md](references/auth.md) |
| Data milik user, tabel, pagination, pencarian di URL | [pagination.md](references/pagination.md) |
| Upload dan download file | [file-upload.md](references/file-upload.md) |
| Role, permission, halaman admin, seed admin | [role-permission.md](references/role-permission.md) |
| Form yang field-nya disusun user, `useFieldArray` | [dynamic-form.md](references/dynamic-form.md) |
| Test procedure dan fungsi | [testing.md](references/testing.md) |
| Build, PM2, urutan deploy | [deploy.md](references/deploy.md) |
| API library yang tidak ada di reference lain | [docs.md](references/docs.md), berisi link docs resmi |

Kalau skill khusus library terpasang (`orpc`, `nitro`, `ui-sdk`, `tanstack-*`), pakai untuk detail API. Untuk gaya dan struktur kode, skill ini yang diikuti.

## Prinsip

1. **Pakai yang bawaan dulu.** Bun, Web API (`fetch`, `Request`, `Response`, `URL`), React dan Tailwind sudah cukup untuk hampir semua hal. Tambah library hanya kalau docs resmi menyarankannya atau user memintanya.
2. **Satu file dulu.** Pecah file hanya kalau sudah susah dibaca atau dipakai di dua tempat atau lebih, bukan karena “nanti mungkin”.
3. **Abstraksi seperlunya.** Abstraksi boleh kalau membuat maksud kode lebih jelas atau menghapus kode yang berulang. Hindari layer service, repository, factory atau dependency injection yang cuma membungkus satu pemakaian.
4. **Tipe secukupnya.** Biarkan TypeScript menebak tipe. Tulis tipe hanya di batas: input dari luar, props, dan nilai balik fungsi yang diekspor. Tipe data server atau form tidak ditulis ulang manual dengan `interface`/`type` — selalu ambil dari router oRPC (`InferRouterOutputs<typeof router>`, `InferRouterInputs<typeof router>`) atau dari schema zod (`z.infer<typeof ...Schema>`).
5. **Tidak ada kode untuk nanti.** Tidak ada opsi, config, flag, atau abstraksi yang belum dipakai sekarang.
6. **Error naik ke batas.** Tangkap error di satu tempat per batas, bukan `try/catch` di setiap fungsi (lihat Error handling).
7. **Jelas lebih penting dari singkat.** Pakai nama yang menjelaskan konteks dan alur yang mudah diikuti. Hindari trik, one-liner yang dipadatkan, dan penyederhanaan yang terlalu agresif sampai maksudnya hilang.
8. **Simpan ke `const` dulu.** Nilai yang dipakai diberi nama dulu, baru dipakai, misalnya `const root = document.getElementById("root")!` lalu `createRoot(root)`, bukan panggilan yang bersarang.
9. **Guard di awal.** Cek syarat dengan keluar lebih awal sebelum logika utama (lihat Error handling).

Tanda kode sudah over-engineered: file baru untuk fungsi kecil yang cuma dipakai di satu tempat, folder `services/` atau `types/` di proyek kecil, interface untuk class yang implementasinya cuma satu, dan nama seperti `Manager`, `Factory` atau `Service` untuk hal sederhana.

## Import dan alias

Selalu named import untuk semua package, tanpa default import atau namespace import. Default import hanya kalau package memang tidak punya named export, seperti plugin Vite. Tipe selalu diimpor dengan `import type`, terpisah dari import nilai.

```typescript
// benar
import type { RouterClient } from "@orpc/server";
import type { ReactNode } from "react";

import { useState } from "react";
import { z } from "zod";

import type { router } from "#server/router";

import { Button } from "@/components/ui/Button";
import { toast } from "@/components/ui/Toast";
import { todoInputSchema } from "#server/modules/todo.schema";

// salah
import z from "zod";
import * as z from "zod";
import React from "react";            // lalu React.useState, React.ReactNode
import * as React from "react";
import { os, type RouterClient } from "@orpc/server"; // tipe dicampur dengan nilai
```

Import memakai alias, bukan path relatif panjang: `@/` untuk `./src` dan `#server/` untuk `./server`. `resolve.tsconfigPaths` sudah bawaan Vite 8, jadi tidak perlu plugin tambahan. Folder `./shared` dengan alias `#shared/*` hanya dibuat kalau memang ada kode yang dipakai frontend dan server sekaligus. Tipe yang sudah mengalir lewat oRPC tidak dihitung.

**Hindari:**

- `import z from "zod"`, `import * as z from "zod"`, `import React from "react"` dan `import * as React from "react"`.
- Path relatif yang naik banyak level seperti `../../server/router`. Pakai `#server/router`.
- Folder `shared/` “untuk jaga-jaga”, atau tipe yang ditulis ulang di sana padahal sudah bisa diambil dari router oRPC.

## Error handling

Biarkan error naik, lalu tangani di satu tempat per batas:

- **Procedure oRPC:** lempar `errors.X()` dari `base`. Input yang tidak lolos zod diubah jadi `INPUT_VALIDATION_FAILED` oleh middleware di `base`. Error lain jadi 500 tanpa membocorkan detail ke client.
- **Route Nitro biasa:** lempar `HTTPError` untuk kesalahan dari klien (400, 404).
- **Halaman:** error di loader atau `useSuspenseQuery` ditangkap router dan ditampilkan `DefaultError`.
- **Mutation:** `onError` menampilkan `toast.error(error.message)`.
- **Form:** panggil `setServerErrors(error, form.setError)` di `onError`. Helper itu mengecek `isDefinedError` dan `INPUT_VALIDATION_FAILED` sendiri, dan kalau hasilnya `false`, tampilkan toast.
- **Guard:** gabungkan semua syarat dalam satu `if` yang keluar lebih awal (`return` atau `throw error`) kalau syaratnya tidak terpenuhi, lalu lempar error utamanya di akhir. Hindari `if` bertingkat atau beberapa `if` terpisah untuk satu keputusan.

**Hindari:**

- `try/catch` di setiap fungsi, terutama yang cuma `console.log` lalu menelan error, atau menangkap lalu melempar ulang tanpa menambah apa pun.
- Hierarki class error sendiri (`AppError`, `ValidationError`, `NotFoundError`).
- Library tipe `Result` (misalnya `neverthrow`) kalau user tidak memintanya.

## Penamaan

- **File komponen React (`.tsx`):** PascalCase, sama dengan nama komponennya (`App.tsx`, `TodoForm.tsx`, `DefaultError.tsx`). Pengecualian: `main.tsx`, dan file di folder `routes/` yang mengikuti konvensi router (`__root.tsx`, `index.tsx`, `[...].ts`).
- **File `.ts`:** kebab-case (`query-client.ts`, `form-errors.ts`, `router.ts`, `env.ts`).
- **Fungsi dan variabel:** camelCase, nama yang menjelaskan isinya (`todos`, `queryClient`), tanpa singkatan seperti `td` atau `res2`.
- **Komponen dan tipe:** PascalCase (`HomePage`, `ServerContext`).
- **Konstanta tetap:** UPPER\_SNAKE\_CASE (`AUTH_COOKIE`).
- **Schema zod:** berakhiran `Schema` (`todoSchema`).
- **Hook:** berawalan `use`, hanya kalau memang dipakai di beberapa tempat.
- **Procedure oRPC:** dikelompokkan per data, dengan kata kerja pendek (`todo.list`, `todo.find`, `todo.create`).

## Urutan import dan props

Ikut default perfectionist, jadi `bun lint --fix` bisa merapikannya:

1. `import type` dari package
2. import package
3. `import type` dari alias (`@/` dan `#server/`)
4. import dari alias: `@/` dulu, lalu `#server/`

Satu baris kosong di antara kelompok, tanpa baris kosong di dalamnya. Di dalam kelompok, urut abjad menurut path. Isi `{ }` dan props JSX juga urut abjad, termasuk `key` dan `ref`.

## Bahasa

Teks untuk user (label, pesan error, toast) dan komentar kode ditulis dalam bahasa Indonesia, kecuali proyeknya sudah memakai bahasa lain. Komentar hanya untuk alasan yang tidak terlihat dari kodenya.
