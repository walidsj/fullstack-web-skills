# Komponen UI

Untuk perilaku seperti navigasi keyboard, fokus, pilihan, popup dan drag and drop, dasarnya komponen dari `@ui-sdk/react` (Input, Field, Button, Menu, Select, Tabs, Combobox, Date Picker, dan lainnya). Komponennya tampil tanpa gaya, butuh React 19, dan masih beta, jadi API-nya bisa berubah. Setiap komponen diimpor dari path-nya sendiri, misalnya `@ui-sdk/react/menu`.

Komponen dasar yang dipakai di banyak tempat dibungkus sekali di `src/components/ui/`, satu file per komponen. Di situ gaya Tailwind dan variannya ditulis, jadi form dan halaman cukup menulis `<Button>` tanpa deretan class. Kalau suatu hari ganti library, hanya folder ini yang berubah.

```tsx
// src/components/ui/Button.tsx
import type { VariantProps } from "class-variance-authority";
import type { ComponentProps } from "react";

import { Button as BaseButton } from "@ui-sdk/react/button";
import { cva } from "class-variance-authority";
import { cn } from "cn";

export const buttonVariants = cva(
  "inline-flex items-center justify-center gap-2 rounded-lg font-medium transition-colors data-disabled:pointer-events-none data-disabled:opacity-50",
  {
    variants: {
      variant: {
        primary: "bg-primary text-primary-foreground hover:bg-primary/90",
        secondary: "bg-secondary text-secondary-foreground hover:bg-secondary/90",
        success: "bg-success text-success-foreground hover:bg-success/90",
        info: "bg-info text-info-foreground hover:bg-info/90",
        danger: "bg-danger text-danger-foreground hover:bg-danger/90",
        outline: "border bg-background hover:bg-muted",
        ghost: "hover:bg-muted",
      },
      size: {
        sm: "h-8 px-3 text-sm",
        md: "h-10 px-4",
      },
    },
    defaultVariants: { variant: "primary", size: "md" },
  },
);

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

type InputProps = ComponentProps<typeof BaseInput>;

export function Input({ className, ...props }: InputProps) {
  return (
    <BaseInput
      className={cn(
        "h-10 w-full rounded-lg border bg-transparent px-3 outline-none focus-visible:ring-2 focus-visible:ring-primary/50 aria-invalid:border-danger",
        className,
      )}
      {...props}
    />
  );
}
```

```tsx
// src/components/ui/Field.tsx
import type { ComponentProps } from "react";

import {
  Field as BaseField,
  FieldError as BaseFieldError,
  FieldGroup as BaseFieldGroup,
  FieldLabel as BaseFieldLabel,
  FieldLegend as BaseFieldLegend,
  FieldSet as BaseFieldSet,
} from "@ui-sdk/react/field";
import { cn } from "cn";

export function Field({ className, ...props }: ComponentProps<typeof BaseField>) {
  return <BaseField className={cn("space-y-1", className)} {...props} />;
}

export function FieldLabel({ className, ...props }: ComponentProps<typeof BaseFieldLabel>) {
  return <BaseFieldLabel className={cn("text-sm font-medium", className)} {...props} />;
}

export function FieldError({ className, ...props }: ComponentProps<typeof BaseFieldError>) {
  return <BaseFieldError className={cn("text-sm text-danger", className)} {...props} />;
}

export function FieldGroup({ className, ...props }: ComponentProps<typeof BaseFieldGroup>) {
  return <BaseFieldGroup className={cn("flex flex-col gap-4", className)} {...props} />;
}

export function FieldSet({ className, ...props }: ComponentProps<typeof BaseFieldSet>) {
  return <BaseFieldSet className={cn("space-y-3 disabled:opacity-60", className)} {...props} />;
}

export function FieldLegend({ className, ...props }: ComponentProps<typeof BaseFieldLegend>) {
  return <BaseFieldLegend className={cn("text-sm font-semibold", className)} {...props} />;
}
```

`FieldGroup` menyusun field-field sebuah form dengan jarak yang sama, jadi `<form>` tidak perlu `space-y-*` sendiri. `FieldSet` dan `FieldLegend` (elemen `<fieldset>` dan `<legend>` asli) mengelompokkan field yang satu tema, misalnya alamat atau satu baris di form dinamis, dan semua field di dalamnya bisa dimatikan sekaligus dengan `disabled`. Pakai keduanya di setiap form yang punya lebih dari satu field atau kelompok.

Untuk komponen yang punya popup, file di `ui/` hanya membungkus bagian yang perlu gaya (konten, item, judul). Bagian tanpa gaya seperti root dan trigger diekspor ulang apa adanya, jadi semua bagian tetap diimpor dari satu file. Popup `@ui-sdk` tampil di top layer tanpa portal, dan animasi buka/tutup memakai `data-starting-style` dan `data-ending-style`.

```tsx
// src/components/ui/Select.tsx
import type { ComponentProps } from "react";

import {
  SelectContent as BaseSelectContent,
  SelectItem as BaseSelectItem,
  SelectLabel as BaseSelectLabel,
  SelectTrigger as BaseSelectTrigger,
} from "@ui-sdk/react/select";
import { cn } from "cn";

export { Select, SelectValue } from "@ui-sdk/react/select";

export function SelectLabel({ className, ...props }: ComponentProps<typeof BaseSelectLabel>) {
  return <BaseSelectLabel className={cn("text-sm font-medium", className)} {...props} />;
}

export function SelectTrigger({ className, ...props }: ComponentProps<typeof BaseSelectTrigger>) {
  return (
    <BaseSelectTrigger
      className={cn(
        "flex h-10 w-full items-center justify-between rounded-lg border px-3 data-disabled:opacity-50 data-placeholder:text-muted-foreground",
        className,
      )}
      {...props}
    />
  );
}

export function SelectContent({ className, ...props }: ComponentProps<typeof BaseSelectContent>) {
  return (
    <BaseSelectContent
      className={cn("min-w-40 rounded-lg border bg-background p-1 shadow-lg", className)}
      {...props}
    />
  );
}

export function SelectItem({ className, ...props }: ComponentProps<typeof BaseSelectItem>) {
  return (
    <BaseSelectItem
      className={cn(
        "rounded px-2 py-1.5 text-sm outline-none data-disabled:opacity-50 data-highlighted:bg-muted data-selected:font-medium",
        className,
      )}
      {...props}
    />
  );
}
```

Checkbox dibungkus dengan cara yang sama, termasuk ikon centangnya. `CheckboxGroup` dipakai kalau beberapa pilihan disimpan sebagai satu array, misalnya daftar permission di [role-permission.md](role-permission.md).

```tsx
// src/components/ui/Checkbox.tsx
import type { ComponentProps } from "react";

import {
  Checkbox as BaseCheckbox,
  CheckboxGroup as BaseCheckboxGroup,
  CheckboxIndicator,
} from "@ui-sdk/react/checkbox";
import { cn } from "cn";
import { CheckIcon } from "lucide-react";

export function Checkbox({ className, ...props }: ComponentProps<typeof BaseCheckbox>) {
  return (
    <BaseCheckbox
      className={cn(
        "flex size-4 shrink-0 items-center justify-center rounded border data-checked:border-primary data-checked:bg-primary data-checked:text-primary-foreground data-disabled:opacity-50",
        className,
      )}
      {...props}
    >
      <CheckboxIndicator>
        <CheckIcon aria-hidden="true" className="size-3" />
      </CheckboxIndicator>
    </BaseCheckbox>
  );
}

export function CheckboxGroup({ className, ...props }: ComponentProps<typeof BaseCheckboxGroup>) {
  return <BaseCheckboxGroup className={cn("grid gap-2", className)} {...props} />;
}
```

```tsx
// src/components/ui/Menu.tsx
import type { ComponentProps } from "react";

import {
  MenuContent as BaseMenuContent,
  MenuItem as BaseMenuItem,
  MenuSeparator as BaseMenuSeparator,
} from "@ui-sdk/react/menu";
import { cn } from "cn";

export { Menu, MenuTrigger } from "@ui-sdk/react/menu";

export function MenuContent({ className, ...props }: ComponentProps<typeof BaseMenuContent>) {
  return (
    <BaseMenuContent
      className={cn("min-w-40 rounded-lg border bg-background p-1 shadow-lg", className)}
      {...props}
    />
  );
}

export function MenuItem({ className, ...props }: ComponentProps<typeof BaseMenuItem>) {
  return (
    <BaseMenuItem
      className={cn(
        "flex items-center gap-2 rounded px-2 py-1.5 text-sm outline-none data-disabled:opacity-50 data-highlighted:bg-muted",
        className,
      )}
      {...props}
    />
  );
}

export function MenuSeparator({ className, ...props }: ComponentProps<typeof BaseMenuSeparator>) {
  return <BaseMenuSeparator className={cn("my-1 h-px bg-border", className)} {...props} />;
}
```

Dialog biasa dan dialog konfirmasi (`AlertDialog`) ada di satu file karena gayanya sama. Class ditulis langsung di className setiap komponen, tanpa variabel atau konstanta.

```tsx
// src/components/ui/Dialog.tsx
import type { ComponentProps } from "react";

import {
  AlertDialogBackdrop as BaseAlertDialogBackdrop,
  AlertDialogContent as BaseAlertDialogContent,
  AlertDialogDescription as BaseAlertDialogDescription,
  AlertDialogTitle as BaseAlertDialogTitle,
} from "@ui-sdk/react/alert-dialog";
import {
  DialogBackdrop as BaseDialogBackdrop,
  DialogContent as BaseDialogContent,
  DialogDescription as BaseDialogDescription,
  DialogTitle as BaseDialogTitle,
} from "@ui-sdk/react/dialog";
import { cn } from "cn";

export { AlertDialog, AlertDialogClose, AlertDialogTrigger } from "@ui-sdk/react/alert-dialog";
export { Dialog, DialogClose, DialogTrigger } from "@ui-sdk/react/dialog";

export function DialogBackdrop({ className, ...props }: ComponentProps<typeof BaseDialogBackdrop>) {
  return (
    <BaseDialogBackdrop
      className={cn(
        "fixed inset-0 bg-black/40 transition-opacity data-ending-style:opacity-0 data-starting-style:opacity-0",
        className,
      )}
      {...props}
    />
  );
}

export function DialogContent({ className, ...props }: ComponentProps<typeof BaseDialogContent>) {
  return (
    <BaseDialogContent
      className={cn(
        "fixed top-1/2 left-1/2 w-full max-w-md -translate-x-1/2 -translate-y-1/2 space-y-4 rounded-xl border bg-background p-6 shadow-xl transition data-ending-style:scale-95 data-ending-style:opacity-0 data-starting-style:scale-95 data-starting-style:opacity-0",
        className,
      )}
      {...props}
    />
  );
}

export function DialogTitle({ className, ...props }: ComponentProps<typeof BaseDialogTitle>) {
  return <BaseDialogTitle className={cn("text-lg font-semibold", className)} {...props} />;
}

export function DialogDescription({ className, ...props }: ComponentProps<typeof BaseDialogDescription>) {
  return <BaseDialogDescription className={cn("text-sm text-muted-foreground", className)} {...props} />;
}

export function AlertDialogBackdrop({ className, ...props }: ComponentProps<typeof BaseAlertDialogBackdrop>) {
  return (
    <BaseAlertDialogBackdrop
      className={cn(
        "fixed inset-0 bg-black/40 transition-opacity data-ending-style:opacity-0 data-starting-style:opacity-0",
        className,
      )}
      {...props}
    />
  );
}

export function AlertDialogContent({ className, ...props }: ComponentProps<typeof BaseAlertDialogContent>) {
  return (
    <BaseAlertDialogContent
      className={cn(
        "fixed top-1/2 left-1/2 w-full max-w-md -translate-x-1/2 -translate-y-1/2 space-y-4 rounded-xl border bg-background p-6 shadow-xl transition data-ending-style:scale-95 data-ending-style:opacity-0 data-starting-style:scale-95 data-starting-style:opacity-0",
        className,
      )}
      {...props}
    />
  );
}

export function AlertDialogTitle({ className, ...props }: ComponentProps<typeof BaseAlertDialogTitle>) {
  return <BaseAlertDialogTitle className={cn("text-lg font-semibold", className)} {...props} />;
}

export function AlertDialogDescription({
  className,
  ...props
}: ComponentProps<typeof BaseAlertDialogDescription>) {
  return (
    <BaseAlertDialogDescription
      className={cn("text-sm text-muted-foreground", className)}
      {...props}
    />
  );
}
```

```tsx
// src/components/ui/Popover.tsx
import type { ComponentProps } from "react";

import {
  PopoverContent as BasePopoverContent,
  PopoverDescription as BasePopoverDescription,
  PopoverTitle as BasePopoverTitle,
} from "@ui-sdk/react/popover";
import { cn } from "cn";

export { Popover, PopoverClose, PopoverTrigger } from "@ui-sdk/react/popover";

export function PopoverContent({ className, ...props }: ComponentProps<typeof BasePopoverContent>) {
  return (
    <BasePopoverContent
      className={cn(
        "w-72 space-y-2 rounded-lg border bg-background p-4 shadow-lg outline-none transition data-ending-style:opacity-0 data-starting-style:opacity-0",
        className,
      )}
      {...props}
    />
  );
}

export function PopoverTitle({ className, ...props }: ComponentProps<typeof BasePopoverTitle>) {
  return <BasePopoverTitle className={cn("font-medium", className)} {...props} />;
}

export function PopoverDescription({ className, ...props }: ComponentProps<typeof BasePopoverDescription>) {
  return <BasePopoverDescription className={cn("text-sm text-muted-foreground", className)} {...props} />;
}
```

```tsx
// src/components/ui/Tooltip.tsx
import type { ComponentProps } from "react";

import { TooltipContent as BaseTooltipContent } from "@ui-sdk/react/tooltip";
import { cn } from "cn";

export { Tooltip, TooltipTrigger } from "@ui-sdk/react/tooltip";

export function TooltipContent({ className, ...props }: ComponentProps<typeof BaseTooltipContent>) {
  return (
    <BaseTooltipContent
      className={cn(
        "rounded bg-foreground px-2 py-1 text-xs text-background transition data-ending-style:opacity-0 data-starting-style:opacity-0",
        className,
      )}
      {...props}
    />
  );
}
```

Trigger diberi gaya tombol lewat `buttonVariants` yang diekspor dari `Button.tsx`, jadi tidak perlu komponen trigger baru. Di dialog konfirmasi, tombol batal ditaruh pertama karena dialog memfokuskan tombol tutup pertama saat dibuka.

```tsx
// src/features/todo/TodoActions.tsx
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { useNavigate } from "@tanstack/react-router";
import { toast } from "react-hot-toast";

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
          <MenuItem onSelect={() => navigate({ to: "/todos/$id", params: { id } })} value="edit">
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

Pemakaiannya cukup `import { Button } from "@/components/ui/Button"` lalu `<Button variant="outline" size="sm">`. Props bawaan `@ui-sdk` tetap jalan karena semuanya diteruskan, termasuk `ref` (React 19), `onValueChange`, `side` dan `align`. `className` tambahan digabung lewat `cn`, jadi gaya bisa ditimpa di tempat pemakaian. Bagian lain yang jarang dipakai (misalnya `SelectGroup`, `MenuSub`, `PopoverArrow`) baru ditambahkan ke `ui/` saat benar-benar dipakai.

State komponen muncul sebagai data attribute (`data-highlighted`, `data-disabled`, `data-open`), jadi cukup pakai varian Tailwind seperti `data-highlighted:bg-muted`. Di proyek React cukup `@ui-sdk/react`; `@ui-sdk/web` hanya untuk Web Components yang dipakai di luar React.

Class kondisional memakai paket `cn` (gabungan `clsx` dan `tailwind-merge`). Komponen yang punya varian memakai `cva` dan `cn`, seperti `Button` di atas atau badge ini:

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
- Mengimpor `Button`, `Input` atau `Field` langsung dari `@ui-sdk` di form atau halaman, lalu menulis ulang class-nya. Pakai versi di `@/components/ui/`.
- Membuat komponen trigger baru hanya untuk gaya tombol. Pakai `className={buttonVariants({ ... })}` di trigger.
- `createPortal` atau komponen portal sendiri untuk popup. Popup `@ui-sdk` sudah memakai top layer.
- File `index.ts` yang mengekspor ulang semua isi `ui/`. Impor langsung dari file komponennya.
- Helper `cn` buatan sendiri. Pakai paket `cn`.
- Sistem design token dan varian komponen yang lengkap sebelum UI-nya ada.
