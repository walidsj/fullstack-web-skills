# CRUD dengan relasi, pagination dan pencarian

Kasus ini menambah catatan (`Note`) milik tiap user. Yang baru dibanding [crud.md](crud.md): relasi ke `User`, data hanya bisa dibaca dan diubah pemiliknya, daftar dibagi per halaman, dan kata pencarian disimpan di URL.

```prisma
// server/prisma/contract.prisma (tambahan)
model Note {
  id        Int      @id @default(autoincrement())
  title     String
  content   String
  createdAt temporal.CreatedAt
  updatedAt temporal.UpdatedAt
  userId    Int
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

// di model User tambahkan:
//   notes Note[]
```

```ts
// server/modules/note.schema.ts
import { z } from "zod";

export const noteInputSchema = z.object({
  title: z.string().trim().min(1, "Judul wajib diisi").max(200, "Judul maksimal 200 karakter"),
  content: z.string().trim().max(5000, "Isi maksimal 5000 karakter"),
});

export const noteIdSchema = z.object({
  id: z.number().int().positive(),
});

export const noteUpdateSchema = noteInputSchema.extend(noteIdSchema.shape);

export const NOTE_PAGE_SIZE = 20;

// Dipakai di input procedure dan di URL; nilai yang tidak valid kembali ke default
export const noteListSchema = z.object({
  page: z.number().int().min(1).catch(1),
  q: z.string().trim().catch(""),
});
```

```ts
// server/modules/note.ts
import { authed } from "#server/lib/orpc";
import {
  NOTE_PAGE_SIZE,
  noteIdSchema,
  noteInputSchema,
  noteListSchema,
  noteUpdateSchema,
} from "#server/modules/note.schema";
import { db } from "#server/prisma/db";

export const noteRouter = {
  list: authed.input(noteListSchema).handler(async ({ input, context }) => {
    const notes = db.orm.public.Note
      .where({ userId: context.user.id })
      .where((note) => note.title.ilike(`%${input.q}%`));

    const items = await notes
      .orderBy((note) => note.createdAt.desc())
      .limit(NOTE_PAGE_SIZE)
      .offset((input.page - 1) * NOTE_PAGE_SIZE)
      .all();
    const { total } = await notes.aggregate((a) => ({ total: a.count() }));

    return { items, total };
  }),

  find: authed.input(noteIdSchema).handler(async ({ input, context, errors }) => {
    const note = await db.orm.public.Note.where({ id: input.id, userId: context.user.id }).first();
    if (!note) throw errors.NOT_FOUND();
    return note;
  }),

  create: authed.input(noteInputSchema).handler(({ input, context }) =>
    db.orm.public.Note.create({
      title: input.title,
      content: input.content,
      userId: context.user.id,
    }),
  ),

  update: authed.input(noteUpdateSchema).handler(async ({ input, context, errors }) => {
    const note = await db.orm.public.Note
      .where({ id: input.id, userId: context.user.id })
      .updateFirst({ title: input.title, content: input.content });
    if (!note) throw errors.NOT_FOUND();
    return note;
  }),

  delete: authed.input(noteIdSchema).handler(async ({ input, context, errors }) => {
    const note = await db.orm.public.Note.where({ id: input.id, userId: context.user.id }).deleteFirst();
    if (!note) throw errors.NOT_FOUND();
    return note;
  }),
};
```

Setiap query menyertakan `userId: context.user.id`, jadi catatan milik orang lain dianggap tidak ada (`NOT_FOUND`) dan keberadaannya tidak bocor. Pencarian memakai `ilike` yang tidak membedakan huruf besar dan kecil. Total dihitung dengan `aggregate` dari query yang sama, lalu `limit` dan `offset` mengambil satu halaman.

Di frontend, tabel memakai TanStack Table dengan pagination dari server (`manualPagination`). Halaman dan kata pencarian disimpan di URL lewat `validateSearch` dengan schema yang sama, jadi `/notes?page=2&q=rapat` bisa di-refresh atau dibagikan. `loaderDeps` membuat loader jalan lagi setiap search berubah. Tampilan tabel dan tombol halamannya dipisah ke `DataTable`, karena dipakai di banyak halaman.

```tsx
// src/components/DataTable.tsx
import type { Table as TanStackTable } from "@tanstack/react-table";

import { flexRender } from "@tanstack/react-table";

import { Button } from "@/components/ui/Button";
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/Table";

export function DataTable<TData>({ table }: { table: TanStackTable<TData> }) {
  const rows = table.getRowModel().rows;

  return (
    <div className="flex flex-col gap-3">
      <Table>
        <TableHeader>
          {table.getHeaderGroups().map((headerGroup) => (
            <TableRow key={headerGroup.id}>
              {headerGroup.headers.map((header) => (
                <TableHead key={header.id}>
                  {flexRender(header.column.columnDef.header, header.getContext())}
                </TableHead>
              ))}
            </TableRow>
          ))}
        </TableHeader>
        <TableBody>
          {rows.map((row) => (
            <TableRow key={row.id}>
              {row.getVisibleCells().map((cell) => (
                <TableCell key={cell.id}>
                  {flexRender(cell.column.columnDef.cell, cell.getContext())}
                </TableCell>
              ))}
            </TableRow>
          ))}
          {rows.length === 0 && (
            <TableRow>
              <TableCell
                className="py-6 text-center text-muted-foreground"
                colSpan={table.getAllColumns().length}
              >
                Tidak ada data
              </TableCell>
            </TableRow>
          )}
        </TableBody>
      </Table>
      <div className="flex items-center gap-2">
        <Button disabled={!table.getCanPreviousPage()} onClick={() => table.previousPage()} size="sm" variant="outline">
          Sebelumnya
        </Button>
        <span className="text-sm text-muted-foreground">
          Halaman {table.getState().pagination.pageIndex + 1} dari {Math.max(table.getPageCount(), 1)}
        </span>
        <Button disabled={!table.getCanNextPage()} onClick={() => table.nextPage()} size="sm" variant="outline">
          Berikutnya
        </Button>
      </div>
    </div>
  );
}
```

Di halaman, kolom ditulis di luar komponen dengan `createColumnHelper`, supaya tidak dibuat ulang setiap render. Tipe barisnya diambil langsung dari router (`InferRouterOutputs<typeof router>["note"]["list"]["items"][number]`), bukan ditulis ulang dengan `interface`. State pagination diambil dari URL (`page` mulai dari 1, `pageIndex` mulai dari 0), dan perubahan dari tabel ditulis balik ke URL lewat `functionalUpdate`. `rowCount` dari total di server membuat tabel tahu jumlah halamannya.

```tsx
// src/routes/_authed/notes.tsx  ->  halaman /notes
import type { InferRouterOutputs } from "@orpc/server";

import { useSuspenseQuery } from "@tanstack/react-query";
import { createFileRoute } from "@tanstack/react-router";
import { createColumnHelper, functionalUpdate, getCoreRowModel, useReactTable } from "@tanstack/react-table";

import type { router } from "#server/router";

import { DataTable } from "@/components/DataTable";
import { Input } from "@/components/ui/Input";
import { orpc } from "@/lib/orpc";
import { formatDate } from "@/utils/date";
import { NOTE_PAGE_SIZE, noteListSchema } from "#server/modules/note.schema";

type Note = InferRouterOutputs<typeof router>["note"]["list"]["items"][number];

const columnHelper = createColumnHelper<Note>();

const columns = [
  columnHelper.accessor("title", { header: "Judul" }),
  columnHelper.accessor("createdAt", {
    header: "Dibuat",
    cell: (info) => formatDate(info.getValue()),
  }),
];

export const Route = createFileRoute("/_authed/notes")({
  validateSearch: noteListSchema,
  loaderDeps: ({ search }) => search,
  loader: ({ context, deps }) => {
    const options = orpc.note.list.queryOptions({ input: deps });
    return context.queryClient.query({ ...options, staleTime: "static" });
  },
  component: NotesPage,
});

function NotesPage() {
  const search = Route.useSearch();
  const navigate = Route.useNavigate();
  const { data } = useSuspenseQuery(orpc.note.list.queryOptions({ input: search }));
  const pagination = { pageIndex: search.page - 1, pageSize: NOTE_PAGE_SIZE };

  const table = useReactTable({
    data: data.items,
    columns,
    getCoreRowModel: getCoreRowModel(),
    getRowId: (note) => String(note.id),
    manualPagination: true,
    rowCount: data.total,
    state: { pagination },
    onPaginationChange: (updater) => {
      const next = functionalUpdate(updater, pagination);
      void navigate({ search: { ...search, page: next.pageIndex + 1 } });
    },
  });

  return (
    <section className="flex flex-col gap-4">
      <h1 className="text-xl font-semibold">Catatan</h1>
      <Input
        onValueChange={(q) => {
          void navigate({ search: { q, page: 1 }, replace: true });
        }}
        placeholder="Cari judul..."
        value={search.q}
      />
      <DataTable table={table} />
    </section>
  );
}
```

Form tambah dan ubah sama polanya dengan `TodoForm` di [crud.md](crud.md), cukup ganti schema ke `noteInputSchema` dan procedure ke `orpc.note.*`.

**Hindari:**

- Mengambil semua data lalu memotongnya di frontend. Pakai `limit` dan `offset` di query.
- Menyimpan halaman dan kata pencarian di `useState`. Taruh di URL lewat `validateSearch`.
- Memakai `getPaginationRowModel` untuk data dari server. Itu memotong data di browser; dengan `manualPagination` cukup `getCoreRowModel`.
- Menulis tabel HTML sendiri di setiap halaman. Pakai `DataTable` dan cukup definisikan kolomnya.
- Menulis ulang `interface` atau `type` baris tabel secara manual (misalnya `interface NoteRow { ... }`) untuk `createColumnHelper`. Ambil langsung dari `InferRouterOutputs<typeof router>` atau `z.infer<typeof ...Schema>`.
- Mengecek pemilik setelah data diambil (`if (note.userId !== user.id)`). Masukkan `userId` langsung ke `where`.
- Menerima `userId` dari input client. Ambil dari `context.user`.
