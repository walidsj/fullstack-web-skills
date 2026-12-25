# Role dan permission

Autentikasi ([auth.md](auth.md)) menjawab siapa user-nya. File ini menjawab user itu boleh melakukan apa. Role dibuat admin dari aplikasi dan disimpan di database bersama permission-nya. Daftar kunci permission tetap ditulis di kode, supaya `can("todo:delete")` typesafe dan form role cukup memilih dari daftar itu.

```prisma
// server/prisma/contract.prisma (tambahan)
model Role {
  id          Int              @id @default(autoincrement())
  name        String           @unique
  createdAt   temporal.CreatedAt
  updatedAt   temporal.UpdatedAt
  permissions RolePermission[]
  users       User[]
}

// Satu baris = satu kunci permission milik satu role.
// Tabel penghubung tanpa createdAt/updatedAt: barisnya hanya dibuat dan dihapus.
model RolePermission {
  roleId     Int
  permission String
  role       Role   @relation(fields: [roleId], references: [id], onDelete: Cascade)

  @@id([roleId, permission])
}

// di model User tambahkan:
//   roleId Int?
//   role   Role? @relation(fields: [roleId], references: [id], onDelete: SetNull)
```

Setiap user punya satu role (`roleId`). Itu yang paling sederhana dan cukup untuk kebanyakan aplikasi. Kalau nanti satu user butuh beberapa role, ganti `roleId` dengan tabel penghubung `UserRole` seperti `RolePermission`. User baru belum punya role, jadi belum punya permission sampai admin memberinya role. Role yang dihapus membuat user-nya kembali tanpa role (`onDelete: SetNull`).

```ts
// server/utils/permissions.ts
// Tidak mengimpor kode server lain, jadi aman dipakai juga di frontend
export const PERMISSIONS = [
  "todo:update",
  "todo:delete",
  "form:manage",
  "user:manage",
  "role:manage",
] as const;

export type Permission = (typeof PERMISSIONS)[number];

// Baris RolePermission dari database menjadi Permission[].
// Kunci yang sudah dihapus dari PERMISSIONS diabaikan.
export function toPermissions(rows: { permission: string }[]) {
  return rows.map((row) => row.permission).filter(isPermission);
}

function isPermission(value: string): value is Permission {
  return PERMISSIONS.some((permission) => permission === value);
}
```

Fitur baru cukup menambah kunci di `PERMISSIONS`, lalu admin mencentangnya di form role. Database hanya menyimpan role mana punya kunci yang mana.

`authed` ([backend.md](backend.md)) sekarang ikut memuat role beserta permission-nya, sekali per request, lalu menaruh daftarnya di context. `can` dibuat di bawahnya dan cukup mengecek context menggunakan `errors.FORBIDDEN()` yang sudah tersedia di `base`.

```ts
// server/lib/orpc.ts (perubahan di authed, lalu can di bawahnya)
import type { Permission } from "#server/utils/permissions";

import { toPermissions } from "#server/utils/permissions";

export const authed = base.use(async ({ context, next, errors }) => {
  const token = getCookie(context.reqHeaders, AUTH_COOKIE) ?? "";
  const userId = await verifyToken(token);
  const user = userId
    ? await db.orm.public.User
        .include("role", (role) => role.include("permissions"))
        .first({ id: userId })
    : null;
  if (!user) throw errors.UNAUTHORIZED();

  const permissions = toPermissions(user.role?.permissions ?? []);
  return next({ context: { user, permissions } });
});

export function can(permission: Permission) {
  return authed.use(({ context, next, errors }) => {
    if (!context.permissions.includes(permission)) throw errors.FORBIDDEN();
    return next();
  });
}
```

```ts
// server/modules/todo.ts (perubahan)
update: can("todo:update").input(todoUpdateSchema).handler(/* sama seperti crud.md */),
delete: can("todo:delete").input(todoIdSchema).handler(/* sama seperti crud.md */),
```

`auth.me` mengembalikan nama role dan daftar permission, supaya frontend tahu tombol dan halaman mana yang ditampilkan:

```ts
// server/modules/auth.ts (perubahan di me)
me: authed.handler(({ context }) => ({
  id: context.user.id,
  email: context.user.email,
  role: context.user.role?.name ?? null,
  permissions: context.permissions,
})),
```

Modul `role` dipakai admin untuk membuat, mengubah dan menghapus role. Schema-nya boleh mengimpor `permissions.ts`, karena file itu juga tanpa kode server.

```ts
// server/modules/role.schema.ts
import { z } from "zod";

import { PERMISSIONS } from "#server/utils/permissions";

export const roleInputSchema = z.object({
  name: z.string().trim().min(1, "Nama role wajib diisi").max(50, "Nama role maksimal 50 karakter"),
  permissions: z.array(z.enum(PERMISSIONS)).min(1, "Pilih minimal satu permission"),
});

export const roleIdSchema = z.object({
  id: z.number().int().positive(),
});

export const roleUpdateSchema = roleInputSchema.extend(roleIdSchema.shape);
```

```ts
// server/modules/role.ts
import { can } from "#server/lib/orpc";
import { roleIdSchema, roleInputSchema, roleUpdateSchema } from "#server/modules/role.schema";
import { db } from "#server/prisma/db";
import { toPermissions } from "#server/utils/permissions";

type RoleWithPermissions = { id: number; name: string; permissions: { permission: string }[] };

function toRoleOutput(role: RoleWithPermissions) {
  return { id: role.id, name: role.name, permissions: toPermissions(role.permissions) };
}

export const roleRouter = {
  list: can("role:manage").handler(async () => {
    const roles = await db.orm.public.Role
      .include("permissions")
      .orderBy((role) => role.name.asc())
      .all();
    return roles.map(toRoleOutput);
  }),

  find: can("role:manage").input(roleIdSchema).handler(async ({ input, errors }) => {
    const role = await db.orm.public.Role.include("permissions").first({ id: input.id });
    if (!role) throw errors.NOT_FOUND();
    return toRoleOutput(role);
  }),

  create: can("role:manage").input(roleInputSchema).handler(async ({ input, errors }) => {
    const existing = await db.orm.public.Role.first({ name: input.name });
    if (existing) throw errors.CONFLICT({ message: "Nama role sudah dipakai" });

    const role = await db.orm.public.Role.create({
      name: input.name,
      permissions: (rows) => rows.create(input.permissions.map((permission) => ({ permission }))),
    });
    return { id: role.id, name: role.name, permissions: input.permissions };
  }),

  update: can("role:manage").input(roleUpdateSchema).handler(async ({ input, errors }) => {
    const sameName = await db.orm.public.Role.first({ name: input.name });
    if (sameName && sameName.id !== input.id) throw errors.CONFLICT({ message: "Nama role sudah dipakai" });

    return db.transaction(async (tx) => {
      const role = await tx.orm.public.Role.where({ id: input.id }).updateFirst({ name: input.name });
      if (!role) throw errors.NOT_FOUND();

      // Permission lama dihapus, lalu diganti pilihan baru
      await tx.orm.public.RolePermission.where({ roleId: role.id }).deleteAll();
      await tx.orm.public.RolePermission.createAll(
        input.permissions.map((permission) => ({ roleId: role.id, permission })),
      );

      return { id: role.id, name: role.name, permissions: input.permissions };
    });
  }),

  delete: can("role:manage").input(roleIdSchema).handler(async ({ input, errors }) => {
    const role = await db.orm.public.Role.where({ id: input.id }).deleteFirst();
    if (!role) throw errors.NOT_FOUND();
    return role;
  }),
};
```

Role pertama dibuat lewat seed, karena belum ada admin yang bisa membuka halaman role. Daftar dulu lewat aplikasi, lalu jalankan `bun run db:seed email-kamu@contoh.com`. Seed boleh dijalankan lagi setelah menambah kunci di `PERMISSIONS`, supaya role Admin ikut punya kunci baru itu.

```ts
// server/prisma/seed.ts
import { db } from "#server/prisma/db";
import { PERMISSIONS } from "#server/utils/permissions";

const ADMIN_ROLE = "Admin";
const email = Bun.argv[2] ?? "";

const user = await db.orm.public.User.first({ email });
if (!user) throw new Error("Daftar dulu lewat aplikasi, lalu jalankan: bun run db:seed <email>");

await db.transaction(async (tx) => {
  const existing = await tx.orm.public.Role.first({ name: ADMIN_ROLE });
  const role = existing ?? (await tx.orm.public.Role.create({ name: ADMIN_ROLE }));

  await tx.orm.public.RolePermission.where({ roleId: role.id }).deleteAll();
  await tx.orm.public.RolePermission.createAll(
    PERMISSIONS.map((permission) => ({ roleId: role.id, permission })),
  );
  await tx.orm.public.User.where({ id: user.id }).updateFirst({ roleId: role.id });
});

console.log(`${email} sekarang ${ADMIN_ROLE} dengan semua permission`);
```

Admin memberi role ke user lewat modul `user`. Pilihan role untuk halaman user ikut di modul ini, supaya halaman itu cukup butuh `user:manage`.

```ts
// server/modules/user.schema.ts
import { z } from "zod";

export const userRoleSchema = z.object({
  id: z.number().int().positive(),
  roleId: z.number().int().positive(),
});
```

```ts
// server/modules/user.ts
import { can } from "#server/lib/orpc";
import { userRoleSchema } from "#server/modules/user.schema";
import { db } from "#server/prisma/db";

export const userRouter = {
  list: can("user:manage").handler(() =>
    db.orm.public.User
      .select("id", "email")
      .include("role", (role) => role.select("id", "name"))
      .all(),
  ),

  roleOptions: can("user:manage").handler(() =>
    db.orm.public.Role.select("id", "name").orderBy((role) => role.name.asc()).all(),
  ),

  setRole: can("user:manage").input(userRoleSchema).handler(async ({ input, errors }) => {
    const role = await db.orm.public.Role.first({ id: input.roleId });
    if (!role) throw errors.NOT_FOUND({ message: "Role tidak ditemukan" });

    const user = await db.orm.public.User.where({ id: input.id }).updateFirst({ roleId: role.id });
    if (!user) throw errors.NOT_FOUND();
    return { id: user.id, email: user.email, role: role.name };
  }),
};
```

Di frontend, `context.user` dari layout `_authed` sekarang membawa `permissions`. Layout `roles.tsx` tanpa komponen menjaga semua halaman `/roles` (route tanpa `component` hanya merender halaman di dalamnya), lalu halaman daftar dan halaman ubah ada di bawahnya.

```tsx
// src/routes/_authed/roles.tsx  ->  penjaga semua halaman /roles
import { createFileRoute, redirect } from "@tanstack/react-router";

export const Route = createFileRoute("/_authed/roles")({
  beforeLoad: ({ context }) => {
    if (!context.user.permissions.includes("role:manage")) throw redirect({ to: "/" });
  },
});
```

```tsx
// src/routes/_authed/roles.index.tsx  ->  halaman /roles
import { useMutation, useQueryClient, useSuspenseQuery } from "@tanstack/react-query";
import { createFileRoute, Link } from "@tanstack/react-router";

import { Badge } from "@/components/ui/Badge";
import { Button } from "@/components/ui/Button";
import { toast } from "@/components/ui/Toast";
import { RoleForm } from "@/features/role/RoleForm";
import { orpc } from "@/lib/orpc";

export const Route = createFileRoute("/_authed/roles/")({
  loader: ({ context }) =>
    context.queryClient.query({ ...orpc.role.list.queryOptions(), staleTime: "static" }),
  component: RolesPage,
});

function RolesPage() {
  const queryClient = useQueryClient();
  const { data: roles } = useSuspenseQuery(orpc.role.list.queryOptions());

  const remove = useMutation(
    orpc.role.delete.mutationOptions({
      onSuccess: () => queryClient.invalidateQueries({ queryKey: orpc.role.key() }),
      onError: (error) => toast.error(error.message),
    }),
  );

  return (
    <section className="flex flex-col gap-6">
      <h1 className="text-xl font-semibold">Role</h1>
      <ul className="divide-y">
        {roles.map((role) => (
          <li className="flex items-center gap-2 py-2" key={role.id}>
            <Link className="font-medium hover:underline" params={{ id: role.id }} to="/roles/$id">
              {role.name}
            </Link>
            <Badge variant="secondary">{role.permissions.length} permission</Badge>
            <Button
              className="ml-auto"
              disabled={remove.isPending}
              onClick={() => remove.mutate({ id: role.id })}
              size="sm"
              variant="ghost"
            >
              Hapus
            </Button>
          </li>
        ))}
      </ul>
      <h2 className="font-semibold">Tambah role</h2>
      <RoleForm />
    </section>
  );
}
```

```tsx
// src/routes/_authed/roles.$id.tsx  ->  halaman /roles/:id
import { useSuspenseQuery } from "@tanstack/react-query";
import { createFileRoute, Link } from "@tanstack/react-router";
import { z } from "zod";

import { RoleForm } from "@/features/role/RoleForm";
import { orpc } from "@/lib/orpc";

const paramsSchema = z.object({ id: z.coerce.number().int().positive() });

export const Route = createFileRoute("/_authed/roles/$id")({
  params: {
    parse: (params) => paramsSchema.parse(params),
    stringify: ({ id }) => ({ id: String(id) }),
  },
  loader: ({ context, params }) => {
    const options = orpc.role.find.queryOptions({ input: { id: params.id } });
    return context.queryClient.query({ ...options, staleTime: "static" });
  },
  component: EditRolePage,
});

function EditRolePage() {
  const { id } = Route.useParams();
  const { data: role } = useSuspenseQuery(orpc.role.find.queryOptions({ input: { id } }));

  return (
    <section className="flex flex-col gap-4">
      <Link className="text-sm hover:underline" to="/roles">
        Kembali
      </Link>
      <h1 className="text-xl font-semibold">Ubah role {role.name}</h1>
      <RoleForm key={role.id} role={role} />
    </section>
  );
}
```

Form role memakai `FieldGroup` untuk seluruh form dan `FieldSet` untuk kelompok checkbox permission. Checkbox dibuat dari `PERMISSIONS`, jadi kunci baru langsung muncul di form. CheckboxGroup dari ui/ menyimpan pilihan sebagai array, jadi bisa langsung dihubungkan ke field.value dan field.onChange.

```tsx
// src/features/role/RoleForm.tsx
import type { InferRouterOutputs } from "@orpc/server";

import { zodResolver } from "@hookform/resolvers/zod";
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { useNavigate } from "@tanstack/react-router";
import { Controller, useForm } from "react-hook-form";

import type { router } from "#server/router";

import { Button } from "@/components/ui/Button";
import { Checkbox, CheckboxGroup } from "@/components/ui/Checkbox";
import { Field, FieldError, FieldGroup, FieldLabel, FieldLegend, FieldSet } from "@/components/ui/Field";
import { Input } from "@/components/ui/Input";
import { Spinner } from "@/components/ui/Spinner";
import { toast } from "@/components/ui/Toast";
import { orpc } from "@/lib/orpc";
import { setServerErrors } from "@/utils/form-errors";
import { roleInputSchema } from "#server/modules/role.schema";
import { PERMISSIONS } from "#server/utils/permissions";

type Role = InferRouterOutputs<typeof router>["role"]["find"];

export function RoleForm({ role }: { role?: Role }) {
  const queryClient = useQueryClient();
  const navigate = useNavigate();
  const form = useForm({
    resolver: zodResolver(roleInputSchema),
    defaultValues: { name: role?.name ?? "", permissions: role?.permissions ?? [] },
  });

  const create = useMutation(
    orpc.role.create.mutationOptions({
      onSuccess: () => {
        form.reset();
        void queryClient.invalidateQueries({ queryKey: orpc.role.key() });
      },
      onError: (error) => {
        const handled = setServerErrors(error, form.setError);
        if (!handled) toast.error(error.message);
      },
    }),
  );

  const update = useMutation(
    orpc.role.update.mutationOptions({
      onSuccess: () => {
        void queryClient.invalidateQueries({ queryKey: orpc.role.key() });
        void navigate({ to: "/roles" });
      },
      onError: (error) => {
        const handled = setServerErrors(error, form.setError);
        if (!handled) toast.error(error.message);
      },
    }),
  );

  const isPending = create.isPending || update.isPending;

  const submit = form.handleSubmit((values) => {
    if (role) {
      update.mutate({ id: role.id, ...values });
      return;
    }

    create.mutate(values);
  });

  return (
    <form onSubmit={submit}>
      <FieldGroup>
        <Controller
          control={form.control}
          name="name"
          render={({ field, fieldState }) => (
            <Field invalid={fieldState.invalid} name={field.name}>
              <FieldLabel>Nama role</FieldLabel>
              <Input onBlur={field.onBlur} onValueChange={field.onChange} ref={field.ref} value={field.value} />
              <FieldError>{fieldState.error?.message}</FieldError>
            </Field>
          )}
        />
        <Controller
          control={form.control}
          name="permissions"
          render={({ field, fieldState }) => (
            <FieldSet disabled={isPending}>
              <FieldLegend>Permission</FieldLegend>
              <Field invalid={fieldState.invalid} name={field.name}>
                <CheckboxGroup className="sm:grid-cols-2" onValueChange={field.onChange} value={field.value}>
                  {PERMISSIONS.map((permission) => (
                    <label className="flex items-center gap-2 text-sm" key={permission}>
                      <Checkbox value={permission} />
                      {permission}
                    </label>
                  ))}
                </CheckboxGroup>
                <FieldError>{fieldState.error?.message}</FieldError>
              </Field>
            </FieldSet>
          )}
        />
        <Button disabled={isPending} type="submit">
          {isPending && <Spinner />}
          {role ? "Simpan perubahan" : "Tambah role"}
        </Button>
      </FieldGroup>
    </form>
  );
}
```

```tsx
// src/routes/_authed/users.tsx  ->  halaman /users
import { useMutation, useQueryClient, useSuspenseQuery } from "@tanstack/react-query";
import { createFileRoute, redirect } from "@tanstack/react-router";

import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/Select";
import { toast } from "@/components/ui/Toast";
import { orpc } from "@/lib/orpc";

export const Route = createFileRoute("/_authed/users")({
  beforeLoad: ({ context }) => {
    if (!context.user.permissions.includes("user:manage")) throw redirect({ to: "/" });
  },
  loader: ({ context }) =>
    Promise.all([
      context.queryClient.query({ ...orpc.user.list.queryOptions(), staleTime: "static" }),
      context.queryClient.query({ ...orpc.user.roleOptions.queryOptions(), staleTime: "static" }),
    ]),
  component: UsersPage,
});

function UsersPage() {
  const queryClient = useQueryClient();
  const { data: users } = useSuspenseQuery(orpc.user.list.queryOptions());
  const { data: roles } = useSuspenseQuery(orpc.user.roleOptions.queryOptions());

  const setRole = useMutation(
    orpc.user.setRole.mutationOptions({
      onSuccess: () => queryClient.invalidateQueries({ queryKey: orpc.user.key() }),
      onError: (error) => toast.error(error.message),
    }),
  );

  return (
    <ul className="divide-y">
      {users.map((user) => (
        <li className="flex items-center justify-between py-2" key={user.id}>
          <span>{user.email}</span>
          <Select
            onValueChange={(value) => {
              if (!value) return;
              setRole.mutate({ id: user.id, roleId: Number(value) });
            }}
            value={user.role ? String(user.role.id) : null}
          >
            <SelectTrigger className="w-40">
              <SelectValue placeholder="Tanpa role" />
            </SelectTrigger>
            <SelectContent>
              {roles.map((role) => (
                <SelectItem key={role.id} value={String(role.id)}>
                  {role.name}
                </SelectItem>
              ))}
            </SelectContent>
          </Select>
        </li>
      ))}
    </ul>
  );
}
```

Tombol disembunyikan dengan daftar permission dari `auth.me`. `includes` tetap typesafe, karena tipenya `Permission[]`:

```tsx
// di halaman daftar todo
const { data: me } = useSuspenseQuery(orpc.auth.me.queryOptions());

{me.permissions.includes("todo:delete") && <TodoActions id={todo.id} />}
```

**Hindari:**

- Mengecek permission hanya di frontend. Tombol yang disembunyikan tetap bisa dipanggil langsung, jadi procedure wajib memakai `can()`.
- Mengecek nama role di kode, misalnya `user.role.name === "Admin"`. Role bisa diganti nama atau dihapus admin, jadi yang dicek selalu permission.
- Menyimpan kunci permission hanya di database. Daftar `PERMISSIONS` di kode yang membuat `can()` typesafe; database hanya menyimpan pasangan role dan kunci.
- Menyimpan role atau permission di JWT. `authed` membaca dari database di setiap request, jadi perubahan role langsung berlaku.
- Mengganti permission role tanpa transaksi. Hapus lalu tulis ulang di dalam `db.transaction`, supaya tidak tersimpan setengah jadi.
- Beberapa role per user sejak awal. Tambah tabel `UserRole` hanya kalau satu role per user benar-benar tidak cukup.
