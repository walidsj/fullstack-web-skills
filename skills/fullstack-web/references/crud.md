# CRUD lengkap

Satu fitur Todo yang lengkap: daftar, tambah, ubah dan hapus. Jadikan ini acuan untuk setiap fitur CRUD baru. Alurnya selalu sama: procedure di `server/modules/`, data dibaca lewat loader dan `useSuspenseQuery`, diubah lewat `useMutation`, lalu cache disegarkan dengan `orpc.todo.key()`.

**Backend.** Schema zod untuk Todo dipisah ke `todo.schema.ts` di sebelah `todo.ts`. File ini hanya mengimpor zod, jadi aman dipakai ulang di frontend. Procedure di `todo.ts` memakai schema itu untuk create dan update, dan aksi yang datanya tidak ada melempar `errors.NOT_FOUND()`.

```ts
// server/modules/todo.schema.ts
import { z } from "zod";

export const todoInputSchema = z.object({
  title: z.string().trim().min(1, "Judul wajib diisi").max(200, "Judul maksimal 200 karakter"),
});

export const todoIdSchema = z.object({
  id: z.number().int().positive(),
});

export const todoUpdateSchema = todoInputSchema.extend(todoIdSchema.shape);
```

```ts
// server/modules/todo.ts
import { authed, base } from "#server/lib/orpc";
import { todoIdSchema, todoInputSchema, todoUpdateSchema } from "#server/modules/todo.schema";
import { db } from "#server/prisma/db";

export const todoRouter = {
  list: base.handler(() => db.orm.public.Todo.orderBy((todo) => todo.id.desc()).all()),

  find: base.input(todoIdSchema).handler(async ({ input, errors }) => {
    const todo = await db.orm.public.Todo.first({ id: input.id });
    if (!todo) throw errors.NOT_FOUND();
    return todo;
  }),

  create: authed
    .input(todoInputSchema)
    .handler(({ input }) => db.orm.public.Todo.create({ title: input.title })),

  update: authed.input(todoUpdateSchema).handler(async ({ input, errors }) => {
    const todo = await db.orm.public.Todo.where({ id: input.id }).updateFirst({ title: input.title });
    if (!todo) throw errors.NOT_FOUND();
    return todo;
  }),

  delete: authed.input(todoIdSchema).handler(async ({ input, errors }) => {
    const todo = await db.orm.public.Todo.where({ id: input.id }).deleteFirst();
    if (!todo) throw errors.NOT_FOUND();
    return todo;
  }),
};
```

`updateFirst()` dan `deleteFirst()` di Prisma 8 mengembalikan `null` kalau datanya tidak ada, jadi cukup satu guard untuk `NOT_FOUND`. Di `server/router.ts` modul ini tetap dipasang sebagai `todo: todoRouter`.

**Form tambah dan ubah.** Satu komponen dipakai untuk keduanya. Kalau prop `todo` ada, form mengisi nilai awal dan memanggil `update`; kalau tidak, memanggil `create`. Form memakai `todoInputSchema` yang sama dengan server, jadi pesan validasi di browser dan di server selalu sama. Error ditangani di `onError` milik masing-masing `mutationOptions`. Tipe `Todo` diambil langsung dari router dengan `InferRouterOutputs`, jadi tidak ditulis ulang.

```tsx
// src/features/todo/TodoForm.tsx
import type { InferRouterOutputs } from "@orpc/server";

import { zodResolver } from "@hookform/resolvers/zod";
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { useNavigate } from "@tanstack/react-router";
import { Controller, useForm } from "react-hook-form";

import type { router } from "#server/router";

import { Button } from "@/components/ui/Button";
import { Field, FieldError, FieldGroup, FieldLabel } from "@/components/ui/Field";
import { Input } from "@/components/ui/Input";
import { Spinner } from "@/components/ui/Spinner";
import { toast } from "@/components/ui/Toast";
import { orpc } from "@/lib/orpc";
import { setServerErrors } from "@/utils/form-errors";
import { todoInputSchema } from "#server/modules/todo.schema";

type Todo = InferRouterOutputs<typeof router>["todo"]["find"];

export function TodoForm({ todo }: { todo?: Todo }) {
  const queryClient = useQueryClient();
  const navigate = useNavigate();
  const form = useForm({
    resolver: zodResolver(todoInputSchema),
    defaultValues: { title: todo?.title ?? "" },
  });

  const create = useMutation(
    orpc.todo.create.mutationOptions({
      onSuccess: () => {
        form.reset();
        void queryClient.invalidateQueries({ queryKey: orpc.todo.key() });
      },
      onError: (error) => {
        const handled = setServerErrors(error, form.setError);
        if (!handled) toast.error(error.message);
      },
    }),
  );

  const update = useMutation(
    orpc.todo.update.mutationOptions({
      onSuccess: () => {
        void queryClient.invalidateQueries({ queryKey: orpc.todo.key() });
        void navigate({ to: "/" });
      },
      onError: (error) => {
        const handled = setServerErrors(error, form.setError);
        if (!handled) toast.error(error.message);
      },
    }),
  );

  const isPending = create.isPending || update.isPending;

  const submit = form.handleSubmit((values) => {
    if (todo) {
      update.mutate({ id: todo.id, ...values });
      return;
    }

    create.mutate(values);
  });

  return (
    <form onSubmit={submit}>
      <FieldGroup>
        <Controller
          control={form.control}
          name="title"
          render={({ field, fieldState }) => (
            <Field invalid={fieldState.invalid} name={field.name}>
              <FieldLabel>Judul</FieldLabel>
              <Input
                onBlur={field.onBlur}
                onValueChange={field.onChange}
                ref={field.ref}
                value={field.value}
              />
              <FieldError>{fieldState.error?.message}</FieldError>
            </Field>
          )}
        />
        <Button disabled={isPending} type="submit">
          {isPending && <Spinner />}
          {todo ? "Simpan perubahan" : "Tambah"}
        </Button>
      </FieldGroup>
    </form>
  );
}
```

**Halaman daftar.** Loader mengisi cache, halaman membaca dengan `useSuspenseQuery`, dan tombol hapus memakai mutation `delete` di halaman yang sama.

```tsx
// src/routes/index.tsx  ->  halaman /
import { useMutation, useQueryClient, useSuspenseQuery } from "@tanstack/react-query";
import { createFileRoute, Link } from "@tanstack/react-router";

import { Button } from "@/components/ui/Button";
import { toast } from "@/components/ui/Toast";
import { TodoForm } from "@/features/todo/TodoForm";
import { orpc } from "@/lib/orpc";

export const Route = createFileRoute("/")({
  loader: ({ context }) =>
    context.queryClient.query({ ...orpc.todo.list.queryOptions(), staleTime: "static" }),
  component: HomePage,
});

function HomePage() {
  const queryClient = useQueryClient();
  const { data: todos } = useSuspenseQuery(orpc.todo.list.queryOptions());

  const remove = useMutation(
    orpc.todo.delete.mutationOptions({
      onSuccess: () => {
        void queryClient.invalidateQueries({ queryKey: orpc.todo.key() });
        toast.success("Todo dihapus");
      },
      onError: (error) => toast.error(error.message),
    }),
  );

  return (
    <section className="flex flex-col gap-4">
      <h1 className="text-xl font-semibold">Todo</h1>
      <TodoForm />
      <ul className="divide-y">
        {todos.map((todo) => (
          <li className="flex items-center justify-between py-2" key={todo.id}>
            <Link className="hover:underline" params={{ id: todo.id }} to="/todos/$id">
              {todo.title}
            </Link>
            <Button
              className="text-danger"
              disabled={remove.isPending}
              onClick={() => remove.mutate({ id: todo.id })}
              size="sm"
              variant="ghost"
            >
              Hapus
            </Button>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

**Halaman ubah.** Parameter `$id` dari URL divalidasi dengan zod lalu dipakai sebagai angka. Kalau tidak valid atau datanya tidak ada, router menampilkan `DefaultError`.

```tsx
// src/routes/todos.$id.tsx  ->  halaman /todos/:id
import { useSuspenseQuery } from "@tanstack/react-query";
import { createFileRoute, Link } from "@tanstack/react-router";
import { z } from "zod";

import { TodoForm } from "@/features/todo/TodoForm";
import { orpc } from "@/lib/orpc";

const paramsSchema = z.object({ id: z.coerce.number().int().positive() });

export const Route = createFileRoute("/todos/$id")({
  params: {
    parse: (params) => paramsSchema.parse(params),
    stringify: ({ id }) => ({ id: String(id) }),
  },
  loader: ({ context, params }) => {
    const options = orpc.todo.find.queryOptions({ input: { id: params.id } });
    return context.queryClient.query({ ...options, staleTime: "static" });
  },
  component: EditTodoPage,
});

function EditTodoPage() {
  const { id } = Route.useParams();
  const { data: todo } = useSuspenseQuery(orpc.todo.find.queryOptions({ input: { id } }));

  return (
    <section className="flex flex-col gap-4">
      <Link className="text-sm hover:underline" to="/">
        Kembali
      </Link>
      <h1 className="text-xl font-semibold">Ubah todo</h1>
      <TodoForm key={todo.id} todo={todo} />
    </section>
  );
}
```

Cara kerjanya:

- **Satu kunci cache:** `orpc.todo.key()` mencakup `list` dan `find`, jadi setelah create, update atau delete cukup satu `invalidateQueries`.
- **Error validasi** dari server (misalnya judul lebih dari 200 karakter) muncul di field lewat `setServerErrors`. Error lain, termasuk `NOT_FOUND` dan `UNAUTHORIZED`, tampil sebagai toast.
- **Aksi yang mengubah data** (`create`, `update`, `delete`) memakai `authed`, jadi butuh token. `list` dan `find` memakai `base`.
- **Parameter URL** selalu divalidasi zod di route, sama seperti input procedure di server.

**Hindari:**

- Procedure terpisah per aksi di luar modulnya, misalnya `createTodo` di `server/router.ts`.
- File `*.schema.ts` yang mengimpor `db`, `Bun` atau kode server lain. File ini ikut masuk ke bundle frontend, jadi isinya hanya schema zod.
- Schema form yang ditulis ulang di frontend padahal sama dengan input procedure. Impor dari `todo.schema.ts`.
- Fungsi `handleError` terpisah untuk mutation. Tulis penanganan error langsung di `onError` milik `mutationOptions`.
- Optimistic update atau `setQueryData` manual sebelum memang perlu. `invalidateQueries` sudah cukup.
- Menyalin data `todo` ke `useState` di halaman ubah. Isi `defaultValues` form langsung dari data query.
- Menulis ulang `interface` atau `type` data di frontend (misalnya `interface Todo { ... }`). Ambil dari router dengan `InferRouterOutputs` / `InferRouterInputs` atau dari schema zod dengan `z.infer`.
- Konfirmasi hapus dengan modal buatan sendiri sebelum dibutuhkan. Kalau perlu, pakai komponen dialog dari UI SDK.
