# Backend dengan oRPC

Hampir semua API lewat oRPC, termasuk upload dan download file, karena tipenya mengalir otomatis dari server ke client. Setupnya ada di `server/lib/orpc.ts`: context, `base` dengan error yang typesafe, dan middleware `authed` yang membaca token dari cookie `httpOnly`.

```typescript
// server/lib/orpc.ts
import type {
  RequestHeadersHandlerPluginContext,
  ResponseHeadersHandlerPluginContext,
} from "@orpc/server/plugins";

import { ORPCError, os, ValidationError } from "@orpc/server";
import { getCookie } from "@orpc/server/helpers";
import { z } from "zod";

import { db } from "#server/prisma/db";
import { AUTH_COOKIE } from "#server/utils/auth-cookie";
import { verifyToken } from "#server/utils/jwt";

interface ServerContext extends RequestHeadersHandlerPluginContext, ResponseHeadersHandlerPluginContext {}

export const base = os
  .$context<ServerContext>()
  .errors({
    NOT_FOUND: { message: "Data tidak ditemukan" },
    UNAUTHORIZED: { message: "Belum login" },
    FORBIDDEN: { message: "Tidak punya akses" },
    CONFLICT: { message: "Data sudah ada" },
    INPUT_VALIDATION_FAILED: {
      data: z.object({
        formErrors: z.array(z.string()),
        fieldErrors: z.record(z.string(), z.array(z.string()).optional()),
      }),
    },
  })
  // Input yang gagal zod (BAD_REQUEST) diubah jadi INPUT_VALIDATION_FAILED
  .use(async ({ next, errors }) => {
    try {
      return await next();
    } catch (error) {
      if (
        !(error instanceof ORPCError) ||
        error.code !== "BAD_REQUEST" ||
        !(error.cause instanceof ValidationError)
      ) {
        throw error;
      }

      const zodError = new z.ZodError(error.cause.issues as z.core.$ZodIssue[]);
      throw errors.INPUT_VALIDATION_FAILED({
        message: z.prettifyError(zodError),
        data: z.flattenError(zodError),
        cause: error,
      });
    }
  });

// Token JWT dari cookie dicek, lalu user-nya dibaca dari database
export const authed = base.use(async ({ context, next, errors }) => {
  const token = getCookie(context.reqHeaders, AUTH_COOKIE) ?? "";
  const userId = await verifyToken(token);
  const user = userId ? await db.orm.public.User.first({ id: userId }) : null;
  if (!user) throw errors.UNAUTHORIZED();

  return next({ context: { user } });
});
```

Isi `server/utils/auth-cookie.ts` dan `server/utils/jwt.ts` ada di [auth.md](auth.md) (Autentikasi dengan database).

Error dilempar dengan `errors.X()` dari `base`, jadi client tahu persis error apa saja yang mungkin muncul. Schema zod di `.input()` sekaligus jadi validasi server. Middleware di `base` dipasang sebelum `.input()` di setiap procedure, jadi bisa menangkap `BAD_REQUEST` dari validasi itu dan melemparnya ulang sebagai `errors.INPUT_VALIDATION_FAILED` yang berisi pesan per field.

Procedure dikelompokkan per fitur di `server/modules/`, satu file per modul. Schema zod yang dipakai di procedure dan juga di form frontend dipisah ke file `<fitur>.schema.ts` di sebelahnya (lihat [crud.md](crud.md)). Kalau satu modul sudah terlalu panjang, baru jadikan folder (`server/modules/todo/router.ts`, `schema.ts`).

Contoh modul lengkap (`todo.schema.ts` dan `todo.ts`) ada di [crud.md](crud.md).

Upload dan download file juga lewat oRPC: input berisi `File` yang dibatasi ukurannya dengan zod, dan handler boleh langsung mengembalikan `File` atau `Blob`. Contoh lengkapnya, dengan login, nama file acak dan cek pemilik, ada di [file-upload.md](file-upload.md).

```ts
// server/router.ts
import { attachmentRouter } from "#server/modules/attachment";
import { authRouter } from "#server/modules/auth";
import { formRouter } from "#server/modules/form";
import { noteRouter } from "#server/modules/note";
import { roleRouter } from "#server/modules/role";
import { todoRouter } from "#server/modules/todo";
import { userRouter } from "#server/modules/user";

export const router = {
  auth: authRouter,
  todo: todoRouter,
  note: noteRouter,
  attachment: attachmentRouter,
  user: userRouter,
  role: roleRouter,
  form: formRouter,
};
```

`server/router.ts` hanya menggabungkan router tiap modul. Di client tidak ada yang berubah: tetap `orpc.todo.list`, `orpc.attachment.upload` dan seterusnya.

Kalau satu procedure perlu memakai procedure lain, panggil dengan `call(todoRouter.find, { id }, { context })` dari `@orpc/server`, supaya validasi dan middleware-nya tetap jalan.

Satu route catch-all Nitro meneruskan semua request `/rpc/*` ke oRPC. Plugin compression, request headers dan response headers selalu dipasang, dan error yang tidak terduga dicatat lewat interceptor `onError`, seperti di contoh adapter resmi oRPC.

```ts
// server/routes/rpc/[...].ts
import { onError } from "@orpc/server";
import { RPCHandler } from "@orpc/server/fetch";
import {
  RequestHeadersHandlerPlugin,
  ResponseCompressionHandlerPlugin,
  ResponseHeadersHandlerPlugin,
} from "@orpc/server/plugins";
import { defineHandler } from "nitro";

import { router } from "#server/router";

const handler = new RPCHandler(router, {
  plugins: [
    new ResponseCompressionHandlerPlugin(),
    new RequestHeadersHandlerPlugin(),
    new ResponseHeadersHandlerPlugin(),
  ],
  interceptors: [
    onError((error) => {
      console.error(error);
    }),
  ],
});

export default defineHandler(async (event) => {
  const { matched, response } = await handler.handle(event.req, { prefix: "/rpc" });
  if (matched) return response;
  return new Response("Not Found", { status: 404 });
});
```

Di procedure, header request dibaca lewat `context.reqHeaders?.get("...")`, dan header atau cookie respons diatur lewat `context.resHeaders?.set("...", "...")`. Keduanya bisa `undefined` saat procedure dipanggil langsung, misalnya di test, jadi selalu pakai `?.`.

**Hindari:**

- `new ORPCError(...)` di handler. Definisikan error di `base` dan lempar `errors.X()`.
- Cek `typeof` manual untuk input. Validasi selalu pakai zod di `.input()`.
- Procedure yang ditulis langsung di `server/router.ts`, atau folder per modul (`router.ts`, `schema.ts`, `service.ts`) sebelum satu file modul benar-benar panjang.
- Schema `.output()` untuk setiap procedure. Tipe nilai balik handler sudah mengalir ke client.
- Middleware dan context untuk hal yang dipakai satu procedure saja.
- Route Nitro biasa sekaligus procedure oRPC untuk data yang sama. Pilih satu.
- Middleware yang sama dipasang di dua level, misalnya di `base` lalu lagi di procedure. Di oRPC v2 middleware itu akan jalan dua kali.
- Data rahasia di `message` atau `data` error. Keduanya dikirim apa adanya ke client.
- Schema `data` untuk error umum seperti `UNAUTHORIZED` atau `NOT_FOUND`. Cukup `message`; schema hanya untuk error yang memang membawa data, seperti `INPUT_VALIDATION_FAILED`.

## Route Nitro biasa

Hanya untuk kasus yang benar-benar tidak bisa lewat oRPC, misalnya webhook dari layanan luar. Satu file = satu route: path file jadi URL, dan akhiran `.get` atau `.post` membatasi method. Input tetap divalidasi dengan zod, dan pesan error 400 diambil dari zod.

```ts
// server/api/webhook.post.ts  ->  POST /api/webhook
import { defineHandler } from "nitro";
import { HTTPError } from "nitro/h3";
import { z } from "zod";

const bodySchema = z.object({ event: z.string().min(1) });

export default defineHandler(async (event) => {
  const json = await event.req.json();
  const body = bodySchema.safeParse(json);
  if (!body.success) throw new HTTPError(z.prettifyError(body.error), { status: 400 });

  return { received: body.data.event };
});
```

`HTTPError` adalah pengganti `createError` di H3 v2. Kalau import dari `nitro/h3` tidak tersedia di versimu, pakai `import { HTTPError } from "h3"`.

**Hindari:**

- Layer controller, service dan repository.
- Router buatan sendiri atau Express/Hono di atas Nitro.
- Membungkus semua respons jadi `{ success, data, error }`. Kembalikan datanya langsung, dan pakai status HTTP untuk error.
