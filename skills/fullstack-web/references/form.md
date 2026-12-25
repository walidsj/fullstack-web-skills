# Form dengan react-hook-form

Pakai react-hook-form dengan schema zod lewat `zodResolver`, kontrol dari UI SDK, dan `useMutation` dari oRPC untuk kirim data. `Input` UI SDK memberi nilai lewat `onValueChange`, bukan lewat event, jadi field dihubungkan dengan `Controller`, bukan `register`.

```ts
// src/utils/form-errors.ts
import type { ORPCError } from "@orpc/client";
import type { FieldValues, Path, UseFormSetError } from "react-hook-form";

import { isDefinedError } from "@orpc/client";
import { z } from "zod";

const validationDataSchema = z.object({
  fieldErrors: z.record(z.string(), z.array(z.string()).optional()),
});

// Menempelkan error INPUT_VALIDATION_FAILED dari oRPC ke field form.
// Mengembalikan true kalau error sudah ditangani di form.
export function setServerErrors<T extends FieldValues>(
  error: Error | ORPCError<string, unknown>,
  setError: UseFormSetError<T>,
) {
  if (!isDefinedError(error) || error.code !== "INPUT_VALIDATION_FAILED") return false;

  const result = validationDataSchema.safeParse(error.data);
  if (!result.success) return false;

  for (const [name, messages] of Object.entries(result.data.fieldErrors)) {
    const message = messages?.[0];
    if (message) setError(name as Path<T>, { message });
  }

  return true;
}
```

Parameter `error` bertipe `Error | ORPCError<string, unknown>` supaya `isDefinedError` bisa mempersempitnya. Kalau bertipe `unknown`, hasil `isDefinedError` jadi `never`. Di dalam helper, tipe error per procedure tidak diketahui, jadi `error.data` dicek dulu dengan zod, bukan di-cast.

Contoh form yang hanya menambah data. Untuk satu form yang dipakai tambah dan ubah, lihat `TodoForm` di [crud.md](crud.md).

```tsx
// src/features/todo/TodoForm.tsx
import { zodResolver } from "@hookform/resolvers/zod";
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { Controller, useForm } from "react-hook-form";

import { Button } from "@/components/ui/Button";
import { Field, FieldError, FieldGroup, FieldLabel } from "@/components/ui/Field";
import { Input } from "@/components/ui/Input";
import { Spinner } from "@/components/ui/Spinner";
import { toast } from "@/components/ui/Toast";
import { orpc } from "@/lib/orpc";
import { setServerErrors } from "@/utils/form-errors";
import { todoInputSchema } from "#server/modules/todo.schema";

export function TodoForm() {
  const queryClient = useQueryClient();
  const form = useForm({
    resolver: zodResolver(todoInputSchema),
    defaultValues: { title: "" },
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

  return (
    <form onSubmit={form.handleSubmit((values) => create.mutate(values))}>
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
        <Button disabled={create.isPending} type="submit">
          {create.isPending && <Spinner />}
          Simpan
        </Button>
      </FieldGroup>
    </form>
  );
}
```

Cara kerjanya:

- **Validasi di form** hanya untuk pesan cepat ke user. Validasi yang menentukan tetap di `.input()` procedure oRPC.
- **Error dari server:** `setServerErrors` di `src/utils/form-errors.ts` mengecek `isDefinedError(error)` dan kode `INPUT_VALIDATION_FAILED`, lalu menempelkan pesan pertama tiap field lewat `setError`, jadi muncul di `FieldError` yang sama. Kalau bukan error itu, fungsinya mengembalikan `false` dan error ditampilkan dengan `toast.error`. Helper yang sama dipakai di semua form.
- **`Field`** menyambungkan label, input dan pesan error. `fieldState.invalid` membuat input mendapat `aria-invalid`.
- **`Button`** UI SDK default-nya `type="button"`, jadi `type="submit"` wajib ditulis.
- Kalau schema form sama dengan input procedure, jangan tulis ulang: impor dari `server/modules/<fitur>.schema.ts`, yang hanya berisi schema zod (contohnya di [crud.md](crud.md)). Folder `./shared` tetap tidak perlu.

**Hindari:**

- `useState` untuk setiap field form. Pakai `useForm` dan `Controller`.
- Cek manual di `onSubmit` seperti `if (!title)`. Pakai schema zod.
- Library form kedua di proyek yang sama.
