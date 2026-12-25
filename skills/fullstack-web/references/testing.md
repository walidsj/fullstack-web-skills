# Testing

Pakai `bun test`, taruh file `.test.ts` di sebelah file yang diuji, dan uji logika yang penting, bukan setiap baris. Procedure oRPC dipanggil langsung dengan `call()` dari `@orpc/server`, tanpa server HTTP. Header untuk middleware `authed` diberikan lewat opsi `context`.

```ts
// server/modules/todo.test.ts
import { call } from "@orpc/server";
import { expect, test } from "bun:test";

import { todoRouter } from "#server/modules/todo";
import { db } from "#server/prisma/db";
import { AUTH_COOKIE } from "#server/utils/auth-cookie";
import { signToken } from "#server/utils/jwt";

test("create ditolak tanpa token", async () => {
  const input = { title: "Belajar oRPC" };
  const result = call(todoRouter.create, input);

  await expect(result).rejects.toThrow();
});

test("create berhasil dengan token", async () => {
  const passwordHash = await Bun.password.hash("rahasia-test");
  const user = await db.orm.public.User.create({ email: `test-${Date.now()}@example.com`, passwordHash });
  const token = await signToken(user.id);
  const reqHeaders = new Headers({ cookie: `${AUTH_COOKIE}=${token}` });
  const input = { title: "Belajar oRPC" };
  const todo = await call(todoRouter.create, input, { context: { reqHeaders } });

  expect(todo.title).toBe("Belajar oRPC");
});
```

Procedure yang memakai database dijalankan dengan database terpisah, bukan database produksi. Untuk fungsi biasa, `mock()` dari `bun:test` sudah cukup. Kalau sebuah test bergantung pada procedure lain yang tidak ingin dijalankan, docs oRPC menyarankan membuat versi palsunya dengan `implement()`.

**Hindari:**

- Menginstal Jest atau Vitest. `bun test` sudah ada.
- Mock untuk semua dependensi. Kalau sebuah fungsi butuh banyak mock, biasanya fungsinya yang perlu disederhanakan.
- Snapshot untuk semua komponen.
- Menguji detail implementasi, misalnya state internal, alih-alih hasil yang terlihat.
- Folder `__tests__/` dan helper test sebelum ada lebih dari beberapa test.
