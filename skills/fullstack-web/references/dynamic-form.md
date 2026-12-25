# Form dinamis

Admin menyusun form sendiri (judul dan daftar field), lalu siapa saja bisa mengisinya. Ada dua hal baru: `useFieldArray` untuk menambah dan menghapus baris field, dan schema zod yang dibangun dari definisi field, dipakai di form isian dan di server. Definisi field dan jawaban disimpan sebagai baris di tabel sendiri, bukan kolom `Json`, karena bentuknya tetap.

```prisma
// server/prisma/contract.prisma (tambahan)
enum FieldType {
  text
  number
  email
}

model Form {
  id        Int                @id @default(autoincrement())
  title     String
  createdAt temporal.CreatedAt
  updatedAt temporal.UpdatedAt
  fields    FormField[]
  responses FormResponse[]
}

model FormField {
  id        Int                @id @default(autoincrement())
  name      String
  label     String
  type      FieldType
  required  Boolean
  position  Int
  createdAt temporal.CreatedAt
  updatedAt temporal.UpdatedAt
  formId    Int
  form      Form               @relation(fields: [formId], references: [id], onDelete: Cascade)
  answers   FormAnswer[]
}

model FormResponse {
  id        Int                @id @default(autoincrement())
  createdAt temporal.CreatedAt
  updatedAt temporal.UpdatedAt
  formId    Int
  form      Form               @relation(fields: [formId], references: [id], onDelete: Cascade)
  answers   FormAnswer[]
}

// Satu baris = jawaban untuk satu field
model FormAnswer {
  id         Int                @id @default(autoincrement())
  value      String
  createdAt  temporal.CreatedAt
  updatedAt  temporal.UpdatedAt
  responseId Int
  response   FormResponse       @relation(fields: [responseId], references: [id], onDelete: Cascade)
  fieldId    Int
  field      FormField          @relation(fields: [fieldId], references: [id], onDelete: Cascade)
}
```

```ts
// server/modules/form.schema.ts
import { z } from "zod";

export const FIELD_TYPES = ["text", "number", "email"] as const;

export const formFieldSchema = z.object({
  name: z.string().regex(/^[a-z][a-z0-9_]*$/, "Huruf kecil, angka atau _"),
  label: z.string().trim().min(1, "Label wajib diisi"),
  type: z.enum(FIELD_TYPES),
  required: z.boolean(),
});

export type FormField = z.infer<typeof formFieldSchema>;

export const formInputSchema = z.object({
  title: z.string().trim().min(1, "Judul wajib diisi"),
  fields: z.array(formFieldSchema).min(1, "Minimal satu field"),
});

export const formIdSchema = z.object({
  id: z.number().int().positive(),
});

export const formAnswerSchema = formIdSchema.extend({
  answers: z.record(z.string(), z.string()),
});

const answerRules: Record<FormField["type"], z.ZodType<string, string>> = {
  text: z.string().trim().min(1, "Wajib diisi"),
  number: z.string().trim().regex(/^-?\d+(\.\d+)?$/, "Harus berupa angka"),
  email: z.email("Email tidak valid"),
};

// Membuat schema jawaban dari definisi field; field yang tidak wajib boleh kosong
export function buildAnswerSchema(fields: FormField[]) {
  const shape = Object.fromEntries(
    fields.map((field) => {
      const rule = answerRules[field.type];
      return [field.name, field.required ? rule : rule.or(z.literal(""))];
    }),
  );

  return z.object(shape);
}
```

```ts
// server/modules/form.ts
import { z } from "zod";

import { base, can } from "#server/lib/orpc";
import { buildAnswerSchema, formAnswerSchema, formIdSchema, formInputSchema } from "#server/modules/form.schema";
import { db } from "#server/prisma/db";

export const formRouter = {
  create: can("form:manage").input(formInputSchema).handler(async ({ input }) => {
    const form = await db.orm.public.Form.create({
      title: input.title,
      // Urutan field disimpan di position, sesuai urutan di form
      fields: (rows) => rows.create(input.fields.map((field, position) => ({ ...field, position }))),
    });
    return { id: form.id, title: form.title };
  }),

  find: base.input(formIdSchema).handler(async ({ input, errors }) => {
    const form = await db.orm.public.Form
      .include("fields", (field) => field.orderBy((row) => row.position.asc()))
      .first({ id: input.id });
    if (!form) throw errors.NOT_FOUND();
    return form;
  }),

  submit: base.input(formAnswerSchema).handler(async ({ input, errors }) => {
    const form = await db.orm.public.Form.include("fields").first({ id: input.id });
    if (!form) throw errors.NOT_FOUND();

    const answerSchema = buildAnswerSchema(form.fields);
    const result = answerSchema.safeParse(input.answers);
    if (!result.success) {
      throw errors.INPUT_VALIDATION_FAILED({
        message: z.prettifyError(result.error),
        data: z.flattenError(result.error),
      });
    }

    const answers = result.data;
    const response = await db.orm.public.FormResponse.create({
      formId: form.id,
      answers: (rows) =>
        rows.create(form.fields.map((field) => ({ fieldId: field.id, value: answers[field.name] ?? "" }))),
    });
    return { id: response.id };
  }),
};
```

Error dari `submit` memakai bentuk yang sama dengan validasi biasa, jadi `setServerErrors` di form isian langsung menempelkannya ke field yang salah.

```tsx
// src/features/form/FormBuilder.tsx
import { zodResolver } from "@hookform/resolvers/zod";
import { useMutation } from "@tanstack/react-query";
import { useNavigate } from "@tanstack/react-router";
import { Controller, useFieldArray, useForm } from "react-hook-form";

import type { FormField } from "#server/modules/form.schema";

import { Button } from "@/components/ui/Button";
import { Checkbox } from "@/components/ui/Checkbox";
import { Field, FieldError, FieldGroup, FieldLabel, FieldLegend, FieldSet } from "@/components/ui/Field";
import { Input } from "@/components/ui/Input";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/Select";
import { Spinner } from "@/components/ui/Spinner";
import { toast } from "@/components/ui/Toast";
import { orpc } from "@/lib/orpc";
import { setServerErrors } from "@/utils/form-errors";
import { FIELD_TYPES, formInputSchema } from "#server/modules/form.schema";

const emptyField = { name: "", label: "", type: "text", required: false } satisfies FormField;

export function FormBuilder() {
  const navigate = useNavigate();
  const form = useForm({
    resolver: zodResolver(formInputSchema),
    defaultValues: { title: "", fields: [emptyField] },
  });
  const { fields, append, remove } = useFieldArray({ control: form.control, name: "fields" });

  const create = useMutation(
    orpc.form.create.mutationOptions({
      onSuccess: (created) => navigate({ to: "/forms/$id", params: { id: created.id } }),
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
              <FieldLabel>Judul form</FieldLabel>
              <Input onBlur={field.onBlur} onValueChange={field.onChange} ref={field.ref} value={field.value} />
              <FieldError>{fieldState.error?.message}</FieldError>
            </Field>
          )}
        />

        {fields.map((item, index) => (
          <FieldSet className="rounded-lg border p-3" disabled={create.isPending} key={item.id}>
            <FieldLegend className="px-1">Field {index + 1}</FieldLegend>
            <div className="flex items-end gap-2">
              <Controller
                control={form.control}
                name={`fields.${index}.label`}
                render={({ field, fieldState }) => (
                  <Field className="flex-1" invalid={fieldState.invalid} name={field.name}>
                    <FieldLabel>Label</FieldLabel>
                    <Input onBlur={field.onBlur} onValueChange={field.onChange} ref={field.ref} value={field.value} />
                    <FieldError>{fieldState.error?.message}</FieldError>
                  </Field>
                )}
              />
              <Controller
                control={form.control}
                name={`fields.${index}.name`}
                render={({ field, fieldState }) => (
                  <Field className="flex-1" invalid={fieldState.invalid} name={field.name}>
                    <FieldLabel>Nama</FieldLabel>
                    <Input onBlur={field.onBlur} onValueChange={field.onChange} ref={field.ref} value={field.value} />
                    <FieldError>{fieldState.error?.message}</FieldError>
                  </Field>
                )}
              />
              <Controller
                control={form.control}
                name={`fields.${index}.type`}
                render={({ field }) => (
                  <Select onValueChange={field.onChange} value={field.value}>
                    <SelectTrigger className="w-32">
                      <SelectValue />
                    </SelectTrigger>
                    <SelectContent>
                      {FIELD_TYPES.map((type) => (
                        <SelectItem key={type} value={type}>
                          {type}
                        </SelectItem>
                      ))}
                    </SelectContent>
                  </Select>
                )}
              />
              <Controller
                control={form.control}
                name={`fields.${index}.required`}
                render={({ field }) => (
                  <label className="flex h-10 items-center gap-2 text-sm">
                    <Checkbox checked={field.value} onCheckedChange={(checked) => field.onChange(checked === true)} />
                    Wajib
                  </label>
                )}
              />
              <Button disabled={fields.length === 1} onClick={() => remove(index)} size="sm" type="button" variant="ghost">
                Hapus
              </Button>
            </div>
          </FieldSet>
        ))}

        <div className="flex gap-2">
          <Button onClick={() => append(emptyField)} type="button" variant="outline">
            Tambah field
          </Button>
          <Button disabled={create.isPending} type="submit">
            {create.isPending && <Spinner />}
            Simpan form
          </Button>
        </div>
      </FieldGroup>
    </form>
  );
}
```

```tsx
// src/features/form/DynamicForm.tsx
import { zodResolver } from "@hookform/resolvers/zod";
import { useMutation } from "@tanstack/react-query";
import { Controller, useForm } from "react-hook-form";

import type { FormField } from "#server/modules/form.schema";

import { Button } from "@/components/ui/Button";
import { Field, FieldError, FieldGroup, FieldLabel } from "@/components/ui/Field";
import { Input } from "@/components/ui/Input";
import { Spinner } from "@/components/ui/Spinner";
import { toast } from "@/components/ui/Toast";
import { orpc } from "@/lib/orpc";
import { setServerErrors } from "@/utils/form-errors";
import { buildAnswerSchema } from "#server/modules/form.schema";

type DynamicFormProps = {
  formId: number;
  fields: FormField[];
};

export function DynamicForm({ formId, fields }: DynamicFormProps) {
  const answerSchema = buildAnswerSchema(fields);
  const defaultValues = Object.fromEntries(fields.map((field) => [field.name, ""]));
  const form = useForm({ resolver: zodResolver(answerSchema), defaultValues });

  const submit = useMutation(
    orpc.form.submit.mutationOptions({
      onSuccess: () => {
        form.reset();
        toast.success("Jawaban terkirim");
      },
      onError: (error) => {
        const handled = setServerErrors(error, form.setError);
        if (!handled) toast.error(error.message);
      },
    }),
  );

  return (
    <form onSubmit={form.handleSubmit((answers) => submit.mutate({ id: formId, answers }))}>
      <FieldGroup>
        {fields.map((item) => (
          <Controller
            control={form.control}
            key={item.name}
            name={item.name}
            render={({ field, fieldState }) => (
              <Field invalid={fieldState.invalid} name={field.name}>
                <FieldLabel>
                  {item.label}
                  {item.required && " *"}
                </FieldLabel>
                <Input
                  onBlur={field.onBlur}
                  onValueChange={field.onChange}
                  ref={field.ref}
                  type={item.type}
                  value={field.value}
                />
                <FieldError>{fieldState.error?.message}</FieldError>
              </Field>
            )}
          />
        ))}
        <Button disabled={submit.isPending} type="submit">
          {submit.isPending && <Spinner />}
          Kirim
        </Button>
      </FieldGroup>
    </form>
  );
}
```

Halaman pembuat form ada di `src/routes/_authed/forms.new.tsx` dengan `beforeLoad` yang mengecek `context.user.permissions.includes("form:manage")`, seperti halaman role di [role-permission.md](role-permission.md). Halaman isian bisa dibuka tanpa login:

```tsx
// src/routes/forms.$id.tsx  ->  halaman /forms/1
import { useSuspenseQuery } from "@tanstack/react-query";
import { createFileRoute } from "@tanstack/react-router";
import { z } from "zod";

import { DynamicForm } from "@/features/form/DynamicForm";
import { orpc } from "@/lib/orpc";

const paramsSchema = z.object({ id: z.coerce.number().int().positive() });

export const Route = createFileRoute("/forms/$id")({
  params: {
    parse: (params) => paramsSchema.parse(params),
    stringify: ({ id }) => ({ id: String(id) }),
  },
  loader: ({ context, params }) => {
    const options = orpc.form.find.queryOptions({ input: params });
    return context.queryClient.query({ ...options, staleTime: "static" });
  },
  component: FillFormPage,
});

function FillFormPage() {
  const params = Route.useParams();
  const { data: form } = useSuspenseQuery(orpc.form.find.queryOptions({ input: params }));

  return (
    <section className="flex flex-col gap-4">
      <h1 className="text-xl font-semibold">{form.title}</h1>
      <DynamicForm fields={form.fields} formId={form.id} key={form.id} />
    </section>
  );
}
```

**Hindari:**

- Menyimpan jawaban tanpa validasi karena bentuknya dinamis. Bangun schema dari definisi field di server, seperti `buildAnswerSchema`.
- Menyimpan definisi field atau jawaban di kolom `Json`, atau membuat kolom baru untuk setiap field. Field adalah baris di `FormField` dan jawaban adalah baris di `FormAnswer`, jadi bisa dicari dan punya relasi.
- Memakai `index` sebagai `key` di `useFieldArray`. Pakai `item.id`.
