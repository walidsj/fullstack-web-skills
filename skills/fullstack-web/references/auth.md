# Autentikasi dengan database

User disimpan di tabel `User` (lihat `contract.prisma` di [database.md](database.md)). Password di-hash dengan `Bun.password` (default argon2id, salt sudah termasuk di hasilnya), jadi tidak perlu paket bcrypt. Bun belum punya JWT bawaan, jadi token dibuat dengan paket `jose`. Setelah menambah model, jalankan `bun run db:emit`, `db:plan`, lalu `db:migrate`.

Token tidak disimpan di frontend. Server menaruhnya di cookie `httpOnly`, jadi JavaScript di browser tidak bisa membacanya, termasuk script jahat (XSS). Browser mengirim cookie itu sendiri ke `/rpc` di domain yang sama, jadi frontend tidak perlu mengurus token sama sekali.

Rahasia JWT masuk `.env` sebagai `JWT_SECRET` (minimal 32 karakter) dan dibaca lewat `serverEnv`, bersama `NODE_ENV` untuk menentukan cookie `secure`. Isi rahasia bisa dibuat dengan `openssl rand -base64 32`.

```ts
// server/utils/jwt.ts
import { jwtVerify, SignJWT } from "jose";

import { serverEnv } from "#server/env";

export const TOKEN_MAX_AGE = 60 * 60 * 24 * 7; // 7 hari, dalam detik

const secret = new TextEncoder().encode(serverEnv.JWT_SECRET);

export function signToken(userId: number) {
  return new SignJWT({})
    .setProtectedHeader({ alg: "HS256" })
    .setSubject(String(userId))
    .setIssuedAt()
    .setExpirationTime(`${TOKEN_MAX_AGE}s`)
    .sign(secret);
}

// Mengembalikan id user, atau null kalau token kosong, rusak atau kedaluwarsa
export async function verifyToken(token: string) {
  try {
    const { payload } = await jwtVerify(token, secret);
    return Number(payload.sub);
  } catch {
    return null;
  }
}
```

Nama cookie dan opsinya ditulis sekali di satu file. Cookie dibaca dan ditulis dengan helper bawaan oRPC (`@orpc/server/helpers`) lewat `context.reqHeaders` dan `context.resHeaders`, yang sudah tersedia dari plugin request/response headers di handler.

```ts
// server/utils/auth-cookie.ts
import { setCookie } from "@orpc/server/helpers";

import { serverEnv } from "#server/env";
import { TOKEN_MAX_AGE } from "#server/utils/jwt";

export const AUTH_COOKIE = "token";

export function setAuthCookie(resHeaders: Headers | undefined, token: string) {
  setCookie(resHeaders, AUTH_COOKIE, token, {
    httpOnly: true,
    sameSite: "lax", // ditulis eksplisit untuk mencegah CSRF
    secure: serverEnv.NODE_ENV === "production",
    maxAge: TOKEN_MAX_AGE,
  });
}
```

Schema dipisah seperti modul todo, supaya form login dan daftar di frontend memakai aturan yang sama.

```ts
// server/modules/auth.schema.ts
import { z } from "zod";

export const loginSchema = z.object({
  email: z.email("Email tidak valid"),
  password: z.string().min(1, "Password wajib diisi"),
});

export const registerSchema = loginSchema.extend({
  password: z.string().min(8, "Password minimal 8 karakter").max(128, "Password terlalu panjang"),
});
```

```ts
// server/modules/auth.ts
import { deleteCookie } from "@orpc/server/helpers";

import { authed, base } from "#server/lib/orpc";
import { loginSchema, registerSchema } from "#server/modules/auth.schema";
import { db } from "#server/prisma/db";
import { AUTH_COOKIE, setAuthCookie } from "#server/utils/auth-cookie";
import { signToken } from "#server/utils/jwt";

export const authRouter = {
  register: base.input(registerSchema).handler(async ({ input, context, errors }) => {
    const existing = await db.orm.public.User.first({ email: input.email });
    if (existing) throw errors.CONFLICT({ message: "Email sudah terdaftar" });

    const passwordHash = await Bun.password.hash(input.password);
    const user = await db.orm.public.User.create({ email: input.email, passwordHash });
    const token = await signToken(user.id);
    setAuthCookie(context.resHeaders, token);

    return { id: user.id, email: user.email };
  }),

  login: base.input(loginSchema).handler(async ({ input, context, errors }) => {
    const user = await db.orm.public.User.first({ email: input.email });
    const isValid = user ? await Bun.password.verify(input.password, user.passwordHash) : false;
    if (!user || !isValid) throw errors.UNAUTHORIZED({ message: "Email atau password salah" });

    const token = await signToken(user.id);
    setAuthCookie(context.resHeaders, token);

    return { id: user.id, email: user.email };
  }),

  logout: base.handler(({ context }) => {
    deleteCookie(context.resHeaders, AUTH_COOKIE);
  }),

  me: authed.handler(({ context }) => ({
    id: context.user.id,
    email: context.user.email,
  })),
};
```

Middleware `authed` di `server/lib/orpc.ts` ([backend.md](backend.md)) membaca token dari cookie, mengeceknya, lalu membaca user dari database. Setiap procedure yang memakai `authed` bisa langsung memakai `context.user`, dan kalau user sudah dihapus tokennya ikut tidak berlaku.

Di frontend tidak ada kode token: `RPCLink` di `src/lib/orpc.ts` tidak perlu header `authorization`, karena browser mengirim cookie sendiri. Setelah login atau logout, cukup segarkan cache query.

```tsx
// src/features/auth/LoginForm.tsx
import { zodResolver } from "@hookform/resolvers/zod";
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { useNavigate } from "@tanstack/react-router";
import { Controller, useForm } from "react-hook-form";

import { Button } from "@/components/ui/Button";
import { Field, FieldError, FieldGroup, FieldLabel } from "@/components/ui/Field";
import { Input } from "@/components/ui/Input";
import { PasswordInput } from "@/components/ui/PasswordInput";
import { Spinner } from "@/components/ui/Spinner";
import { toast } from "@/components/ui/Toast";
import { orpc } from "@/lib/orpc";
import { setServerErrors } from "@/utils/form-errors";
import { loginSchema } from "#server/modules/auth.schema";

export function LoginForm() {
  const queryClient = useQueryClient();
  const navigate = useNavigate();
  const form = useForm({
    resolver: zodResolver(loginSchema),
    defaultValues: { email: "", password: "" },
  });

  const login = useMutation(
    orpc.auth.login.mutationOptions({
      onSuccess: () => {
        void queryClient.invalidateQueries();
        void navigate({ to: "/" });
      },
      onError: (error) => {
        const handled = setServerErrors(error, form.setError);
        if (!handled) toast.error(error.message);
      },
    }),
  );

  return (
    <form onSubmit={form.handleSubmit((values) => login.mutate(values))}>
      <FieldGroup>
        <Controller
          control={form.control}
          name="email"
          render={({ field, fieldState }) => (
            <Field invalid={fieldState.invalid} name={field.name}>
              <FieldLabel>Email</FieldLabel>
              <Input
                autoComplete="email"
                onBlur={field.onBlur}
                onValueChange={field.onChange}
                ref={field.ref}
                type="email"
                value={field.value}
              />
              <FieldError>{fieldState.error?.message}</FieldError>
            </Field>
          )}
        />
        <Controller
          control={form.control}
          name="password"
          render={({ field, fieldState }) => (
            <Field invalid={fieldState.invalid} name={field.name}>
              <FieldLabel>Password</FieldLabel>
              <PasswordInput
                autoComplete="current-password"
                inputRef={field.ref}
                onBlur={field.onBlur}
                onValueChange={field.onChange}
                value={field.value}
              />
              <FieldError>{fieldState.error?.message}</FieldError>
            </Field>
          )}
        />
        <Button className="w-full" disabled={login.isPending} type="submit">
          {login.isPending && <Spinner />}
          Masuk
        </Button>
      </FieldGroup>
    </form>
  );
}
```

Form daftar polanya sama, dengan `registerSchema` dan `orpc.auth.register`.

Karena cookie `httpOnly` tidak bisa dibaca dari JavaScript, cara frontend tahu sudah login atau belum adalah bertanya ke server lewat `auth.me`. Hasilnya disimpan di cache TanStack Query, jadi tidak dipanggil berulang.

```tsx
// src/routes/login.tsx  ->  halaman /login
import { createFileRoute, redirect } from "@tanstack/react-router";

import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/Card";
import { LoginForm } from "@/features/auth/LoginForm";
import { orpc } from "@/lib/orpc";

export const Route = createFileRoute("/login")({
  beforeLoad: async ({ context }) => {
    const meOptions = orpc.auth.me.queryOptions();
    const user = await context.queryClient
      .query({ ...meOptions, staleTime: "static" })
      .catch(() => null);
    if (user) throw redirect({ to: "/" });
  },
  component: LoginPage,
});

function LoginPage() {
  return (
    <section className="mx-auto max-w-sm py-12">
      <Card>
        <CardHeader>
          <CardTitle>Masuk</CardTitle>
        </CardHeader>
        <CardContent>
          <LoginForm />
        </CardContent>
      </Card>
    </section>
  );
}
```

Halaman yang butuh login ditaruh di dalam layout `src/routes/_authed/`. Awalan `_` membuat layout ini tidak menambah segmen URL, jadi `src/routes/_authed/todos.$id.tsx` tetap dibuka di `/todos/1`. File `index.tsx` dan `todos.$id.tsx` dari [crud.md](crud.md) dipindah ke folder ini setelah login dipasang. Isinya sama, hanya id di `createFileRoute` berubah jadi `"/_authed/"` dan `"/_authed/todos/$id"`.

```tsx
// src/routes/_authed.tsx
import { createFileRoute, redirect } from "@tanstack/react-router";

import { orpc } from "@/lib/orpc";

export const Route = createFileRoute("/_authed")({
  beforeLoad: async ({ context }) => {
    const meOptions = orpc.auth.me.queryOptions();
    const user = await context.queryClient
      .query({ ...meOptions, staleTime: "static" })
      .catch(() => null);
    if (!user) throw redirect({ to: "/login" });

    return { user };
  },
});
```

```tsx
// src/features/auth/LogoutButton.tsx
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { useNavigate } from "@tanstack/react-router";

import { Button } from "@/components/ui/Button";
import { toast } from "@/components/ui/Toast";
import { orpc } from "@/lib/orpc";

export function LogoutButton() {
  const queryClient = useQueryClient();
  const navigate = useNavigate();

  const logout = useMutation(
    orpc.auth.logout.mutationOptions({
      onSuccess: () => {
        queryClient.clear();
        void navigate({ to: "/login" });
      },
      onError: (error) => toast.error(error.message),
    }),
  );

  return (
    <Button disabled={logout.isPending} onClick={() => logout.mutate()} size="sm" variant="ghost">
      Keluar
    </Button>
  );
}
```

Frontend dan `/rpc` harus satu domain (dilayani Nitro yang sama) supaya cookie terkirim tanpa pengaturan CORS tambahan.

**Hindari:**

- Hash password buatan sendiri (misalnya `crypto.createHash`) atau paket `bcrypt`. Pakai `Bun.password`.
- Pesan login yang membedakan “email tidak terdaftar” dan “password salah”. Cukup satu pesan.
- Mengembalikan `passwordHash` ke client. Pilih field yang dikirim, seperti di `register`, `login` dan `me`.
- Rahasia JWT ditulis di kode atau di `ecosystem.config.cjs`. Simpan di `.env` dan baca lewat `serverEnv`.
- Menyimpan token di `localStorage`, `useState` atau Context, atau mengirimnya lewat header dari frontend. Biarkan cookie `httpOnly` yang membawanya.
- Cookie login tanpa `sameSite`. Docs oRPC menyarankan menulis `sameSite: "lax"` (atau `"strict"`) secara eksplisit, karena tiap browser punya default yang berbeda.
- Login tanpa batas percobaan di production. Batasi jumlah request ke `/rpc/auth/login` di reverse proxy seperti Nginx atau Caddy, bukan dengan kode tambahan di app.
- Menulis nama cookie sebagai string di banyak tempat. Pakai `AUTH_COOKIE`.
- Mengandalkan cek login di frontend saja. `beforeLoad` hanya untuk mengarahkan halaman; yang menjaga data tetap `authed` di server.
