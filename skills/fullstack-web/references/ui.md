# Komponen UI

Untuk perilaku seperti navigasi keyboard, fokus, pilihan, popup dan drag and drop, dasarnya komponen dari `@ui-sdk/react` (Input, Field, Button, Menu, Select, Tabs, Combobox, Date Picker, dan lainnya). Komponen butuh React 19 dan masih beta, jadi API-nya bisa berubah. Setiap komponen diimpor dari path-nya sendiri, misalnya `@ui-sdk/react/menu`.

Tampilan dasarnya memakai `@ui-sdk/core/web.css` yang diimpor di `src/styles/globals.css` dengan `layer(components)` dan dihubungkan ke token `--ui-*` ([theme.md](theme.md)). Karena border, padding, focus ring, backdrop, animasi popup, dan ikon bawaan (seperti panah select dan centang checkbox) sudah ditangani `web.css`, kita tidak perlu menulis ulang banyak class Tailwind. Untuk daftar lengkap komponen bawaan `@ui-sdk/react` dan template komponen tambahan ala shadcn (`Card`, `Alert`, `Table`, `Empty`, `Skeleton`, `Spinner`, dll.), lihat [components.md](components.md).

Folder `src/components/ui/` tetap jadi satu pintu impor untuk seluruh aplikasi, satu file per komponen. Kalau suatu hari ingin mengubah gaya secara global atau ganti library, cukup ubah folder ini. Di dalamnya:

- **Komponen yang butuh varian sendiri** (`Button`, `Badge`) memakai `cva` dan `cn`.
- **Komponen `@ui-sdk` lain** cukup dibungkus tipis kalau butuh sedikit penyesuaian default (misalnya `w-full` pada `Input`, atau `Checkbox` yang langsung menyertakan `CheckboxIndicator`), dan bagian lain yang sudah pas dengan `web.css` cukup diekspor ulang apa adanya.

```tsx
// src/components/ui/Button.tsx
import type { VariantProps } from "class-variance-authority";
import type { ComponentProps } from "react";

import { Button as BaseButton } from "@ui-sdk/react/button";
import { cva } from "class-variance-authority";
import { cn } from "cn";

export const buttonVariants = cva("font-medium", {
  variants: {
    variant: {
      primary: "border-primary bg-primary text-primary-foreground hover:bg-primary/90",
      secondary: "border-secondary bg-secondary text-secondary-foreground hover:bg-secondary/90",
      success: "border-success bg-success text-success-foreground hover:bg-success/90",
      info: "border-info bg-info text-info-foreground hover:bg-info/90",
      danger: "border-danger bg-danger text-danger-foreground hover:bg-danger/90",
      outline: "border-border bg-background text-foreground hover:bg-muted",
      ghost: "border-transparent bg-transparent text-foreground hover:bg-muted",
    },
    size: {
      sm: "h-8 px-3 text-sm",
      md: "h-10 px-4",
    },
  },
  defaultVariants: { variant: "primary", size: "md" },
});

type ButtonProps = ComponentProps<typeof BaseButton> & VariantProps<typeof buttonVariants>;

export function Button({ variant, size, className, ...props }: ButtonProps) {
  return <BaseButton className={cn(buttonVariants({ variant, size }), className)} {...props} />;
}
```

```tsx
// src/components/ui/Input.tsx
import type { ComponentProps } from "react";

import { Input as BaseInput } from "@ui-sdk/react/input";
import { cn } from "cn";

export function Input({ className, ...props }: ComponentProps<typeof BaseInput>) {
  return <BaseInput className={cn("w-full", className)} {...props} />;
}
```

```tsx
// src/components/ui/Field.tsx
export {
  Field,
  FieldError,
  FieldGroup,
  FieldLabel,
  FieldLegend,
  FieldSet,
} from "@ui-sdk/react/field";
```

`FieldGroup` menyusun field-field sebuah form dengan jarak yang sama, jadi `<form>` tidak perlu `space-y-*` sendiri. `FieldSet` dan `FieldLegend` (elemen `<fieldset>` dan `<legend>` asli) mengelompokkan field yang satu tema, misalnya alamat atau satu baris di form dinamis, dan semua field di dalamnya bisa dimatikan sekaligus dengan `disabled`. Pakai keduanya di setiap form yang punya lebih dari satu field atau kelompok.

```tsx
// src/components/ui/Select.tsx
import type { ComponentProps } from "react";

import { SelectTrigger as BaseSelectTrigger } from "@ui-sdk/react/select";
import { cn } from "cn";

export { Select, SelectContent, SelectItem, SelectLabel, SelectValue } from "@ui-sdk/react/select";

export function SelectTrigger({ className, ...props }: ComponentProps<typeof BaseSelectTrigger>) {
  return <BaseSelectTrigger className={cn("w-full", className)} {...props} />;
}
```

`Checkbox` dibungkus supaya pemakai cukup menulis `<Checkbox />` tanpa selalu menambah `<CheckboxIndicator />`. Dengan `web.css`, `CheckboxIndicator` sudah menggambar ikon centang (dan tanda minus saat indeterminate) secara otomatis lewat CSS, jadi tidak perlu ikon tambahan. `CheckboxGroup` dipakai kalau beberapa pilihan disimpan sebagai satu array, misalnya daftar permission di [role-permission.md](role-permission.md).

```tsx
// src/components/ui/Checkbox.tsx
import type { ComponentProps } from "react";

import {
  Checkbox as BaseCheckbox,
  CheckboxGroup as BaseCheckboxGroup,
  CheckboxIndicator,
} from "@ui-sdk/react/checkbox";
import { cn } from "cn";

export function Checkbox(props: ComponentProps<typeof BaseCheckbox>) {
  return (
    <BaseCheckbox {...props}>
      <CheckboxIndicator />
    </BaseCheckbox>
  );
}

export function CheckboxGroup({ className, ...props }: ComponentProps<typeof BaseCheckboxGroup>) {
  return <BaseCheckboxGroup className={cn("grid gap-2", className)} {...props} />;
}
```

Untuk `Menu`, `Dialog`, `AlertDialog`, `Popover`, dan `Tooltip`, `web.css` sudah menangani permukaan popup, shadow, backdrop, posisi top layer, dan animasi buka/tutup (`data-starting-style` / `data-ending-style`). Cukup ekspor ulang dari file masing-masing; kalau nanti ada bagian yang butuh penyesuaian class global, baru ubah bagian itu jadi wrapper tipis dengan `cn`. Untuk dialog Create/Update yang data-oriented (butuh `loader`, `params`, atau search params), pakai pola sub-route + `<Outlet />` di [routing.md](routing.md); pakai `Dialog`/`AlertDialog` langsung di komponen hanya untuk konfirmasi atau dialog sederhana.

```tsx
// src/components/ui/Menu.tsx
export { Menu, MenuContent, MenuItem, MenuSeparator, MenuTrigger } from "@ui-sdk/react/menu";
```

```tsx
// src/components/ui/Dialog.tsx
export {
  AlertDialog,
  AlertDialogBackdrop,
  AlertDialogClose,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogTitle,
  AlertDialogTrigger,
} from "@ui-sdk/react/alert-dialog";
export {
  Dialog,
  DialogBackdrop,
  DialogClose,
  DialogContent,
  DialogDescription,
  DialogTitle,
  DialogTrigger,
} from "@ui-sdk/react/dialog";
```

```tsx
// src/components/ui/Popover.tsx
export {
  Popover,
  PopoverClose,
  PopoverContent,
  PopoverDescription,
  PopoverTitle,
  PopoverTrigger,
} from "@ui-sdk/react/popover";
```

```tsx
// src/components/ui/Tooltip.tsx
export { Tooltip, TooltipContent, TooltipTrigger } from "@ui-sdk/react/tooltip";
```

Notifikasi memakai `@ui-sdk/react/toast`, jadi tidak perlu paket toast terpisah. `Toaster` dipasang sekali di `__root.tsx`, lalu komponen lain memanggil `toast.success(...)` atau `toast.error(...)` dari file ini.

```tsx
// src/components/ui/Toast.tsx
import { Toast, ToastClose, ToastDescription, ToastRegion, ToastTitle } from "@ui-sdk/react/toast";

export { toast } from "@ui-sdk/react/toast";

export function Toaster() {
  return (
    <ToastRegion>
      {() => (
        <Toast>
          <div className="flex flex-col gap-0.5">
            <ToastTitle />
            <ToastDescription />
          </div>
          <ToastClose aria-label="Tutup" />
        </Toast>
      )}
    </ToastRegion>
  );
}
```

Trigger diberi gaya tombol varian lewat `buttonVariants` yang diekspor dari `Button.tsx`, jadi tidak perlu komponen trigger baru. Di dialog konfirmasi, tombol batal ditaruh pertama karena dialog memfokuskan tombol tutup pertama saat dibuka.

```tsx
// src/features/todo/TodoActions.tsx
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { useNavigate } from "@tanstack/react-router";

import { buttonVariants } from "@/components/ui/Button";
import {
  AlertDialog,
  AlertDialogBackdrop,
  AlertDialogClose,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogTitle,
  AlertDialogTrigger,
} from "@/components/ui/Dialog";
import { Menu, MenuContent, MenuItem, MenuTrigger } from "@/components/ui/Menu";
import { toast } from "@/components/ui/Toast";
import { orpc } from "@/lib/orpc";

export function TodoActions({ id }: { id: number }) {
  const queryClient = useQueryClient();
  const navigate = useNavigate();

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
    <div className="flex gap-2">
      <Menu>
        <MenuTrigger className={buttonVariants({ variant: "outline", size: "sm" })}>Aksi</MenuTrigger>
        <MenuContent>
          <MenuItem
            onSelect={() => {
              void navigate({ to: "/todos/$id", params: { id } });
            }}
            value="edit"
          >
            Ubah
          </MenuItem>
        </MenuContent>
      </Menu>

      <AlertDialog>
        <AlertDialogTrigger className={buttonVariants({ variant: "danger", size: "sm" })}>
          Hapus
        </AlertDialogTrigger>
        <AlertDialogBackdrop />
        <AlertDialogContent>
          <AlertDialogTitle>Hapus todo ini?</AlertDialogTitle>
          <AlertDialogDescription>Todo yang dihapus tidak bisa dikembalikan.</AlertDialogDescription>
          <div className="flex justify-end gap-2">
            <AlertDialogClose className={buttonVariants({ variant: "outline" })}>Batal</AlertDialogClose>
            <AlertDialogClose
              className={buttonVariants({ variant: "danger" })}
              onClick={() => remove.mutate({ id })}
              value="confirm"
            >
              Hapus
            </AlertDialogClose>
          </div>
        </AlertDialogContent>
      </AlertDialog>
    </div>
  );
}
```

Pemakaiannya cukup `import { Button } from "@/components/ui/Button"` lalu `<Button size="sm" variant="outline">`. Props bawaan `@ui-sdk` tetap jalan karena semuanya diteruskan, termasuk `ref` (React 19), `onValueChange`, `side` dan `align`. Karena `web.css` berada di `layer(components)`, class Tailwind tambahan lewat `className` langsung menimpa gaya default tanpa `!important`. Bagian lain yang jarang dipakai (misalnya `SelectGroup`, `MenuSub`, `PopoverArrow`) baru ditambahkan ke `ui/` saat benar-benar dipakai.

State komponen muncul sebagai data attribute (`data-highlighted`, `data-disabled`, `data-open`), jadi kalau butuh kustomisasi tambahan cukup pakai varian Tailwind seperti `data-highlighted:bg-muted`. Perlu diingat `web.css` juga menggambar ikon default di beberapa bagian (panah `SelectTrigger`, centang `CheckboxIndicator`) dan mengatur tinggi kontrol bawaan (`calc(var(--ui-spacing) * 8)`), jadi jangan menumpuk ikon tambahan kecuali memang menggantinya dengan `<svg>` atau token `--ui-icon-*`. Di proyek React cukup `@ui-sdk/react`; `@ui-sdk/web` hanya untuk Web Components yang dipakai di luar React.

Class kondisional memakai paket `cn` (gabungan `clsx` dan `tailwind-merge`). Komponen yang tidak disediakan `@ui-sdk` dan punya varian memakai `cva` dan `cn`, seperti badge ini:

```tsx
// src/components/ui/Badge.tsx
import type { VariantProps } from "class-variance-authority";
import type { ComponentProps } from "react";

import { cva } from "class-variance-authority";
import { cn } from "cn";

const badgeVariants = cva("rounded-full px-2 py-0.5 text-xs font-medium", {
  variants: {
    variant: {
      primary: "bg-primary text-primary-foreground",
      secondary: "bg-secondary text-secondary-foreground",
      success: "bg-success text-success-foreground",
      info: "bg-info text-info-foreground",
      danger: "bg-danger text-danger-foreground",
    },
  },
  defaultVariants: { variant: "secondary" },
});

type BadgeProps = ComponentProps<"span"> & VariantProps<typeof badgeVariants>;

export function Badge({ variant, className, ...props }: BadgeProps) {
  return <span className={cn(badgeVariants({ variant }), className)} {...props} />;
}
```

**Hindari:**

- Menulis sendiri navigasi keyboard, focus trap atau posisi popup. Itu sudah ditangani UI SDK.
- Mencampur beberapa library headless UI (misalnya Radix atau Headless UI) di satu proyek.
- Mengimpor komponen `@ui-sdk` langsung di form atau halaman; selalu impor lewat `@/components/ui/`.
- Menulis ulang seluruh border, shadow, backdrop, atau animasi popup dengan class Tailwind panjang kalau tampilan `web.css` sudah cukup. Override hanya bagian yang benar-benar beda, atau atur lewat token `--ui-*` di `globals.css`.
- Melawan gaya `web.css` dengan `!important`. Pastikan `web.css` diimpor dengan `layer(components)` di `globals.css` supaya utility Tailwind otomatis menang.
- Membuat komponen trigger baru hanya untuk gaya tombol. Pakai `className={buttonVariants({ ... })}` di trigger.
- `createPortal` atau komponen portal sendiri untuk popup. Popup `@ui-sdk` sudah memakai top layer.
- File `index.ts` yang mengekspor ulang semua isi `ui/`. Impor langsung dari file komponennya.
- Helper `cn` buatan sendiri. Pakai paket `cn`.
- Sistem design token dan varian komponen yang lengkap sebelum UI-nya ada.
