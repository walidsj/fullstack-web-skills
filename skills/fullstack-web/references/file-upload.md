# Upload dan download file

File disimpan dengan nama acak di folder `uploads/`, datanya dicatat di database sebagai milik user, dan hanya pemiliknya yang bisa mengunduh. oRPC menerima `File` di input dan mengirim `File` di output, jadi tidak perlu route Nitro terpisah.

```prisma
// server/prisma/contract.prisma (tambahan)
model Attachment {
  id        Int      @id @default(autoincrement())
  name      String
  type      String
  size      Int
  key       String   @unique
  createdAt temporal.CreatedAt
  updatedAt temporal.UpdatedAt
  userId    Int
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

// di model User tambahkan:
//   attachments Attachment[]
```

```ts
// server/modules/attachment.schema.ts
import { z } from "zod";

export const MAX_FILE_SIZE = 5 * 1024 * 1024; // 5 MB
export const ALLOWED_TYPES = ["image/png", "image/jpeg", "application/pdf"];

export const attachmentUploadSchema = z.object({
  file: z.file().max(MAX_FILE_SIZE, "Ukuran maksimal 5 MB").mime(ALLOWED_TYPES, "Hanya PNG, JPG atau PDF"),
});

export const attachmentIdSchema = z.object({
  id: z.number().int().positive(),
});
```

```ts
// server/modules/attachment.ts
import { authed } from "#server/lib/orpc";
import { attachmentIdSchema, attachmentUploadSchema } from "#server/modules/attachment.schema";
import { db } from "#server/prisma/db";

const UPLOAD_DIR = "uploads";

export const attachmentRouter = {
  list: authed.handler(({ context }) =>
    db.orm.public.Attachment.where({ userId: context.user.id })
      .orderBy((attachment) => attachment.createdAt.desc())
      .all(),
  ),

  upload: authed.input(attachmentUploadSchema).handler(async ({ input, context }) => {
    const key = crypto.randomUUID();
    await Bun.write(`${UPLOAD_DIR}/${key}`, input.file);

    return db.orm.public.Attachment.create({
      name: input.file.name,
      type: input.file.type,
      size: input.file.size,
      key,
      userId: context.user.id,
    });
  }),

  download: authed.input(attachmentIdSchema).handler(async ({ input, context, errors }) => {
    const attachment = await db.orm.public.Attachment.where({ id: input.id, userId: context.user.id }).first();
    if (!attachment) throw errors.NOT_FOUND();

    const blob = Bun.file(`${UPLOAD_DIR}/${attachment.key}`);
    return new File([blob], attachment.name, { type: attachment.type });
  }),

  delete: authed.input(attachmentIdSchema).handler(async ({ input, context, errors }) => {
    const attachment = await db.orm.public.Attachment.where({ id: input.id, userId: context.user.id }).deleteFirst();
    if (!attachment) throw errors.NOT_FOUND();

    await Bun.file(`${UPLOAD_DIR}/${attachment.key}`).delete();
    return attachment;
  }),
};
```

Di frontend, `File` dari input langsung dikirim sebagai input mutation. Hasil `download` juga berupa `File`, lalu disimpan ke komputer user lewat fungsi kecil di `src/utils/`.

```ts
// src/utils/download-file.ts
// Menyimpan File dari server ke komputer user lewat link sementara
export function downloadFile(file: File) {
  const url = URL.createObjectURL(file);
  const link = document.createElement("a");
  link.href = url;
  link.download = file.name;
  link.click();
  URL.revokeObjectURL(url);
}
```

```tsx
// src/features/attachment/AttachmentPanel.tsx
import { useMutation, useQueryClient, useSuspenseQuery } from "@tanstack/react-query";

import { Button, buttonVariants } from "@/components/ui/Button";
import { Empty, EmptyDescription, EmptyHeader, EmptyTitle } from "@/components/ui/Empty";
import { FileInput, FileInputDropzone, FileInputTrigger } from "@/components/ui/FileInput";
import { toast } from "@/components/ui/Toast";
import { orpc } from "@/lib/orpc";
import { downloadFile } from "@/utils/download-file";
import { ALLOWED_TYPES, MAX_FILE_SIZE } from "#server/modules/attachment.schema";

export function AttachmentPanel() {
  const queryClient = useQueryClient();
  const { data: attachments } = useSuspenseQuery(orpc.attachment.list.queryOptions());

  const upload = useMutation(
    orpc.attachment.upload.mutationOptions({
      onSuccess: () => {
        void queryClient.invalidateQueries({ queryKey: orpc.attachment.key() });
        toast.success("File terunggah");
      },
      onError: (error) => toast.error(error.message),
    }),
  );

  const download = useMutation(
    orpc.attachment.download.mutationOptions({
      onSuccess: (file) => downloadFile(file),
      onError: (error) => toast.error(error.message),
    }),
  );

  return (
    <section className="flex flex-col gap-3">
      <FileInput
        accept={ALLOWED_TYPES}
        disabled={upload.isPending}
        maxSize={MAX_FILE_SIZE}
        onReject={() => toast.error("File harus PNG, JPG atau PDF maksimal 5 MB")}
        onValueChange={(files) => {
          const file = files[0];
          if (file) upload.mutate({ file });
        }}
        value={[]}
      >
        <FileInputDropzone>
          <p className="text-sm text-muted-foreground">Seret file ke sini atau pilih dari perangkat</p>
          <FileInputTrigger className={buttonVariants({ size: "sm", variant: "outline" })}>
            Pilih file
          </FileInputTrigger>
        </FileInputDropzone>
      </FileInput>
      {attachments.length === 0 ? (
        <Empty>
          <EmptyHeader>
            <EmptyTitle>Belum ada lampiran</EmptyTitle>
            <EmptyDescription>Unggah PNG, JPG, atau PDF hingga 5 MB.</EmptyDescription>
          </EmptyHeader>
        </Empty>
      ) : (
        <ul className="divide-y">
          {attachments.map((attachment) => (
            <li className="flex items-center justify-between py-2" key={attachment.id}>
              <span className="text-sm">{attachment.name}</span>
              <Button onClick={() => download.mutate({ id: attachment.id })} size="sm" variant="outline">
                Unduh
              </Button>
            </li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

Kalau ukuran atau tipe file ditolak, server mengirim `INPUT_VALIDATION_FAILED` dengan pesan dari schema, dan pesan itu muncul di toast.

**Hindari:**

- Menyimpan file dengan nama asli dari user. Nama bisa bentrok atau berisi `../`. Pakai `crypto.randomUUID()` dan simpan nama asli di database.
- Membatasi tipe hanya lewat `accept` di input. Itu bisa dilewati, jadi ukuran dan tipe tetap dicek di schema server.
- Menyimpan isi file di kolom database.
- Folder `uploads/` di dalam `public/` atau masuk git. Taruh di luar keduanya dan ikutkan di backup server.
