# Database dengan Prisma 8 + PostgreSQL

Prisma 8 tidak punya `PrismaClient` lagi: model ditulis di contract, `prisma contract emit` membuat tipenya, lalu client dibuat saat runtime. PostgreSQL adalah satu-satunya database yang sudah stabil (Generally Available) di Prisma 8, sedangkan yang lain masih Early Access. Query ditulis langsung di handler procedure oRPC, seperti di `server/modules/todo.ts` ([crud.md](crud.md)).

Isi `server/prisma/contract.prisma`. Baris `// use prisma-8` wajib jadi baris pertama file; kalau ada komentar lain di atasnya, `db:emit` gagal.

```prisma
// use prisma-8

capabilities {
  +postgres18
  +postgresDriver
}

model User {
  id           Int                @id @default(autoincrement())
  email        String             @unique
  passwordHash String
  createdAt    temporal.CreatedAt
  updatedAt    temporal.UpdatedAt
}

model Todo {
  id        Int                @id @default(autoincrement())
  title     String
  createdAt temporal.CreatedAt
  updatedAt temporal.UpdatedAt
}
```

```ts
// prisma.config.ts
import { defineConfig as ormConfig } from "@prisma/orm-postgres/config";
import { definePrismaConfig } from "prisma/config";

export default definePrismaConfig({
  orm: ormConfig({
    contract: "./server/prisma/contract.prisma",
    db: { connection: process.env.DATABASE_URL! },
  }),
});
```

```ts
// server/prisma/db.ts
import postgres from "@prisma/orm-postgres/runtime"; // docs memakai default import
import { contractFromJson } from "@prisma/orm-postgres/static";

import type { Contract } from "#server/prisma/contract.d";

import { serverEnv } from "#server/env";
import contractJson from "#server/prisma/contract.json" with { type: "json" };

const contract = contractFromJson<Contract>(contractJson);

export const db = postgres({ contract, url: serverEnv.DATABASE_URL });
```

Model diakses lewat `db.orm.public.<Model>`, karena `public` adalah schema PostgreSQL tempat semua model di contract berada. Untuk mengubah dan menghapus satu baris, pakai `where(...).updateFirst(...)` dan `where(...).deleteFirst()`; keduanya mengembalikan `null` kalau barisnya tidak ada.

**Aturan membuat tabel:**

- **Selalu ada `createdAt` dan `updatedAt`.** Tulis `createdAt temporal.CreatedAt` dan `updatedAt temporal.UpdatedAt` di setiap model. Prisma 8 tidak punya `@updatedAt`; `temporal.UpdatedAt` mengisi waktu saat create dan setiap update. Pengecualian hanya tabel penghubung seperti `RolePermission`, yang barisnya cuma dibuat dan dihapus.
- **Hindari kolom `Json`.** Data yang bentuknya tetap disimpan sebagai kolom biasa, `enum` atau tabel relasi, supaya bisa dicari, diberi relasi dan dicek tipenya. `Json` hanya untuk data yang memang bebas bentuknya, misalnya `metadata` dari layanan luar, dan isinya selalu di-parse ulang dengan zod saat dibaca.

Alurnya:

1. Ubah `contract.prisma`.
2. Jalankan `bun run db:emit` supaya `contract.json` dan `contract.d.ts` ikut diperbarui, lalu commit keduanya.
3. Kalau tabel berubah, jalankan `bun run db:plan add_todo` lalu `bun run db:migrate`.

Contoh `DATABASE_URL` untuk server lokal: `postgresql://user:password@localhost:5432/my_app`. Capability `+postgres18` mengikuti contoh di docs Prisma, jadi sesuaikan kalau server Postgres-mu versi lain.

**Hindari:**

- Layer repository atau service di atas Prisma. Query langsung di handler procedure.
- Mengedit `contract.json` atau `contract.d.ts` dengan tangan. Jalankan `db:emit`.
- SQL mentah (`db.raw.sql`) kalau `db.orm` sudah bisa.
- Mengubah tabel langsung di database tanpa lewat migration.
- Pola Prisma 7 seperti `new PrismaClient()`, `prisma generate` atau `findMany`. Semuanya sudah tidak ada di Prisma 8.
