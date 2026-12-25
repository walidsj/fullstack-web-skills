# Membuat komponen UI

Referensi ini dipakai saat menambah komponen baru ke `src/components/ui/`. Untuk setup awal, pola `web.css`, dan contoh komponen inti (`Button`, `Input`, `Field`, `Select`, `Checkbox`, `Menu`, `Dialog`, `AlertDialog`, `Popover`, `Tooltip`, `Badge`), baca [ui.md](ui.md) dulu.

## Alur membuat komponen

1. **Cek `src/components/ui/` dulu.** Jangan membuat ulang komponen yang sudah ada.
2. **Cek katalog bawaan `@ui-sdk/react`** di bawah. Untuk semua komponen interaktif (popup, fokus, keyboard, seleksi, drag, input khusus), selalu pakai `@ui-sdk/react/<entry>`. Sebelum menulis wrapper-nya, baca `node_modules/@ui-sdk/react/docs/components/<entry>.md` (atau `https://ui-sdk.dev/docs/react/components/<entry>`) untuk memastikan nama part dan props-nya tepat.
3. **Cek katalog tambahan ala shadcn** di bawah untuk komponen presentasional atau komposit yang tidak disediakan `@ui-sdk/react` (`Card`, `Alert`, `Table`, `Empty`, `Skeleton`, `Spinner`, dll.).
4. **Kalau tetap belum ada** (misalnya interaksi grid fokus atau drag-and-drop khusus), bangun dari perilaku di `@ui-sdk/core` (cari topiknya di `node_modules/@ui-sdk/react/docs/core.md`). Jangan menulis ulang logika ARIA atau navigasi keyboard dari nol.

## Aturan pembuatan komponen

- **Satu file per komponen** di `src/components/ui/<PascalCase>.tsx`, tanpa file barrel `index.ts`.
- **Manfaatkan `@ui-sdk/core/web.css` dulu.** Untuk komponen `@ui-sdk/react`, cukup ekspor ulang part yang tampilannya sudah pas dengan `web.css`, dan bungkus tipis dengan `cn` hanya untuk penyesuaian default yang dipakai berulang (misalnya `w-full` pada `Input` dan `SelectTrigger`, atau `Checkbox` yang langsung menyertakan `CheckboxIndicator`).
- **Pakai `ComponentProps`** (React 19, tanpa `forwardRef`), terima `className` dan `{...props}`, lalu gabung dengan `cn(..., className)` agar pemakai tetap bisa menimpa gaya layout.
- **Varian dengan `cva`**, memakai warna semantik tema (`background`, `foreground`, `muted`, `muted-foreground`, `border`, `primary`, `secondary`, `success`, `info`, `danger`), tanpa warna mentah (`bg-blue-500`) dan tanpa override `dark:` manual.
- **Layout rapi:** gunakan `flex`/`grid` + `gap-*` (bukan `space-y-*`/`space-x-*`), `size-*` untuk lebar dan tinggi yang sama, dan `truncate` untuk teks terpotong.
- **Aksesibilitas bawaan:** beri `role="alert"` pada `Alert`, `role="status"` + `aria-label` pada `Spinner`, `aria-current="page"` pada halaman aktif `Breadcrumb`, `aria-hidden="true"` pada ikon dekoratif, dan `aria-label` pada tombol tanpa teks.

## Katalog komponen default `@ui-sdk/react`

Semua komponen interaktif di bawah ini sudah tersedia di `@ui-sdk/react` beserta tampilan dasarnya dari `@ui-sdk/core/web.css`. Buat file di `src/components/ui/` hanya saat komponen mulai dipakai (jangan generate semuanya sejak hari pertama).

### Form & Input

| Komponen | File `ui/` | Entry `@ui-sdk/react` | Kegunaan & catatan wrapper |
| --- | --- | --- | --- |
| Autocomplete | `Autocomplete.tsx` | `@ui-sdk/react/autocomplete` | Input teks bebas dengan saran |
| Button | `Button.tsx` | `@ui-sdk/react/button` | Aksi; bungkus dengan `cva` varian warna & ukuran ([ui.md](ui.md)) |
| Checkbox | `Checkbox.tsx` | `@ui-sdk/react/checkbox` | Pilihan biner & `CheckboxGroup`; bungkus `CheckboxIndicator` ([ui.md](ui.md)) |
| Color Picker | `ColorPicker.tsx` | `@ui-sdk/react/color-picker` | Pilih warna lewat area, slider, preset, atau input CSS |
| Combobox | `Combobox.tsx` | `@ui-sdk/react/combobox` | Cari dan pilih satu atau beberapa opsi |
| Date Input | `DateInput.tsx` | `@ui-sdk/react/date-input` | Ketik tanggal per segmen sesuai lokal |
| Date Picker | `DatePicker.tsx` | `@ui-sdk/react/date-picker` | Input tanggal + popup kalender (termasuk rentang) |
| Field | `Field.tsx` | `@ui-sdk/react/field` | Hubungkan label, deskripsi, dan error validasi ([ui.md](ui.md)) |
| File Input | `FileInput.tsx` | `@ui-sdk/react/file-input` | Pilih, seret, atau tempel file dengan validasi (template di bawah, dipakai di [file-upload.md](file-upload.md)) |
| Input | `Input.tsx` | `@ui-sdk/react/input` | Input teks satu baris; tambah `w-full` ([ui.md](ui.md)) |
| Label | `Label.tsx` | `@ui-sdk/react/label` | Label kontrol di luar `Field` |
| Listbox | `Listbox.tsx` | `@ui-sdk/react/listbox` | Daftar pilihan yang selalu terbuka |
| Number Input | `NumberInput.tsx` | `@ui-sdk/react/number-input` | Input angka dengan stepper dan format lokal |
| OTP Input | `OtpInput.tsx` | `@ui-sdk/react/otp-input` | Input kode verifikasi (paste & autofill) |
| Password Input | `PasswordInput.tsx` | `@ui-sdk/react/password-input` | Input password dengan toggle tampil/sembunyi (template di bawah, dipakai di [auth.md](auth.md)) |
| Radio | `Radio.tsx` | `@ui-sdk/react/radio` | Pilih satu dari beberapa opsi (`RadioGroup` + `Radio`) |
| Rating | `Rating.tsx` | `@ui-sdk/react/rating` | Penilaian bintang utuh atau setengah |
| Segmented Control | `SegmentedControl.tsx` | `@ui-sdk/react/segmented-control` | Pilih satu opsi dari deretan tombol dengan indikator geser |
| Select | `Select.tsx` | `@ui-sdk/react/select` | Pilih satu/beberapa dari popup; `SelectTrigger` tambah `w-full` ([ui.md](ui.md)) |
| Slider | `Slider.tsx` | `@ui-sdk/react/slider` | Pilih angka atau rentang dengan geser |
| Switch | `Switch.tsx` | `@ui-sdk/react/switch` | Saklar aktif/nonaktif |
| Textarea | `Textarea.tsx` | `@ui-sdk/react/textarea` | Input teks banyak baris; tambah `w-full` |
| Time Input | `TimeInput.tsx` | `@ui-sdk/react/time-input` | Ketik jam/menit per segmen sesuai lokal |
| Toggle | `Toggle.tsx` | `@ui-sdk/react/toggle` | Tombol tekan aktif/nonaktif & `ToggleGroup` |
| Token Input | `TokenInput.tsx` | `@ui-sdk/react/token-input` | Campur teks dengan token/chip (tag, orang, file) |

### Overlay & Popup

| Komponen | File `ui/` | Entry `@ui-sdk/react` | Kegunaan & catatan wrapper |
| --- | --- | --- | --- |
| Alert Dialog | `Dialog.tsx` | `@ui-sdk/react/alert-dialog` | Dialog konfirmasi; satu file dengan `Dialog` ([ui.md](ui.md)) |
| Dialog | `Dialog.tsx` | `@ui-sdk/react/dialog` | Modal tugas terfokus ([ui.md](ui.md)) |
| Drawer | `Drawer.tsx` | `@ui-sdk/react/drawer` | Panel geser dari tepi layar (bisa juga jadi basis `Sheet`) |
| Hover Card | `HoverCard.tsx` | `@ui-sdk/react/hover-card` | Pratinjau saat hover atau fokus keyboard |
| Menu | `Menu.tsx` | `@ui-sdk/react/menu` | Dropdown menu & context menu ([ui.md](ui.md)) |
| Popover | `Popover.tsx` | `@ui-sdk/react/popover` | Panel interaktif di samping trigger ([ui.md](ui.md)) |
| Tooltip | `Tooltip.tsx` | `@ui-sdk/react/tooltip` | Petunjuk singkat saat hover/fokus ([ui.md](ui.md)) |
| Trigger Menu | `TriggerMenu.tsx` | `@ui-sdk/react/trigger-menu` | Menu saran di posisi kursor untuk `@`, `/`, atau `#` |

### Navigasi & Layout

| Komponen | File `ui/` | Entry `@ui-sdk/react` | Kegunaan & catatan wrapper |
| --- | --- | --- | --- |
| Accordion | `Accordion.tsx` | `@ui-sdk/react/accordion` | Buka-tutup beberapa bagian konten |
| Carousel | `Carousel.tsx` | `@ui-sdk/react/carousel` | Geser slide dengan scroll native dan keyboard |
| Collapsible | `Collapsible.tsx` | `@ui-sdk/react/collapsible` | Buka-tutup satu panel dengan animasi tinggi |
| Command | `Command.tsx` | `@ui-sdk/react/command` | Command palette (biasa dipadukan dengan `Dialog`) |
| Menubar | `Menubar.tsx` | `@ui-sdk/react/menubar` | Bilah menu aplikasi dengan satu tab stop |
| Navigation Menu | `NavigationMenu.tsx` | `@ui-sdk/react/navigation-menu` | Navigasi situs dengan panel dropdown |
| Pagination | `Pagination.tsx` | `@ui-sdk/react/pagination` | Navigasi halaman berbasis tombol atau link |
| Resizable | `Resizable.tsx` | `@ui-sdk/react/resizable` | Panel yang ukurannya bisa diubah |
| Scroll Area | `ScrollArea.tsx` | `@ui-sdk/react/scroll-area` | Area scroll dengan scrollbar rapi |
| Separator | `Separator.tsx` | `@ui-sdk/react/separator` | Garis pemisah horizontal atau vertikal |
| Stepper | `Stepper.tsx` | `@ui-sdk/react/stepper` | Alur bertahap (checkout, onboarding) |
| Tabs | `Tabs.tsx` | `@ui-sdk/react/tabs` | Berpindah antar panel tab |
| Toolbar | `Toolbar.tsx` | `@ui-sdk/react/toolbar` | Kumpulan tombol/kontrol dengan navigasi panah |
| Tree | `Tree.tsx` | `@ui-sdk/react/tree` | Struktur hierarki file atau menu bertingkat |

### Tampilan & Feedback

| Komponen | File `ui/` | Entry `@ui-sdk/react` | Kegunaan & catatan wrapper |
| --- | --- | --- | --- |
| Avatar | `Avatar.tsx` | `@ui-sdk/react/avatar` | Foto profil dengan fallback otomatis |
| Calendar | `Calendar.tsx` | `@ui-sdk/react/calendar` | Grid bulan untuk memilih tanggal/rentang |
| Image Cropper | `ImageCropper.tsx` | `@ui-sdk/react/image-cropper` | Potong, geser, dan zoom gambar |
| Meter | `Meter.tsx` | `@ui-sdk/react/meter` | Ukuran dalam rentang tertentu (kuota, kapasitas) |
| Progress | `Progress.tsx` | `@ui-sdk/react/progress` | Kemajuan proses (tertentu atau indeterminate) |
| Timeline | `Timeline.tsx` | `@ui-sdk/react/timeline` | Urutan kejadian berwaktu (riwayat aktivitas, status pesanan) |
| Toast | `Toast.tsx` | `@ui-sdk/react/toast` | Notifikasi bawaan UI SDK (`Toaster` + `toast`, lihat [ui.md](ui.md)) |
| Waterfall | `Waterfall.tsx` | `@ui-sdk/react/waterfall` | Batang waktu bertingkat (trace, request timing) |

## Katalog komponen tambahan (ala shadcn)

Komponen di bawah ini tidak ada di `@ui-sdk/react`, jadi dibuat sendiri di `src/components/ui/` dengan HTML semantik, `cva`, `cn`, dan token tema aplikasi.

| Komponen | File | Basis | Kegunaan |
| --- | --- | --- | --- |
| Alert | `src/components/ui/Alert.tsx` | HTML + `cva` | Callout / pemberitahuan (`default`, `info`, `success`, `danger`) |
| Aspect Ratio | `src/components/ui/AspectRatio.tsx` | HTML + CSS `aspectRatio` | Wadah rasio tetap (`16/9`, `4/3`, `1/1`) |
| Badge | `src/components/ui/Badge.tsx` | HTML + `cva` | Label status/kategori (contoh lengkap di [ui.md](ui.md)) |
| Breadcrumb | `src/components/ui/Breadcrumb.tsx` | HTML `<nav>`/`<ol>` | Jejak navigasi halaman |
| Button Group | `src/components/ui/ButtonGroup.tsx` | HTML + `cva` | Menyatukan beberapa tombol dalam satu grup |
| Card | `src/components/ui/Card.tsx` | HTML semantik | Wadah konten terstruktur (header, body, footer) |
| Chart | `src/components/ui/Chart.tsx` | Paket `recharts` (opsional) | Grafik; pasang `recharts` hanya saat proyek butuh chart |
| Code Block | `src/components/ui/CodeBlock.tsx` | HTML `<pre>`/`<code>` | Blok kode dengan header dan tombol salin |
| Data Table | `src/components/DataTable.tsx` | `@tanstack/react-table` | Tabel dengan pagination server (contoh lengkap di [pagination.md](pagination.md)) |
| Empty | `src/components/ui/Empty.tsx` | HTML semantik | Tampilan kosong saat data belum ada |
| Input Group | `src/components/ui/InputGroup.tsx` | HTML + `@ui-sdk/react/input` | Input dengan ikon, teks awalan/akhiran, atau tombol menyatu |
| Item | `src/components/ui/Item.tsx` | HTML semantik | Baris daftar terstruktur (media, judul, deskripsi, aksi) |
| Kbd | `src/components/ui/Kbd.tsx` | HTML `<kbd>` | Penanda tombol/shortcut (bisa dipadukan dengan `@ui-sdk/react/shortcuts`) |
| Native Select | `src/components/ui/NativeSelect.tsx` | HTML `<select>` | Dropdown native ringan untuk form sederhana |
| Sheet | `src/components/ui/Sheet.tsx` | `@ui-sdk/react/drawer` | Panel geser dari tepi layar (default `side="right"`) |
| Sidebar | `src/components/ui/Sidebar.tsx` | Layout + `Drawer` | Navigasi samping desktop + drawer mobile |
| Skeleton | `src/components/ui/Skeleton.tsx` | HTML + `animate-pulse` | Placeholder saat konten dimuat |
| Spinner | `src/components/ui/Spinner.tsx` | `lucide-react` | Indikator loading berputar untuk tombol atau blok |
| Table | `src/components/ui/Table.tsx` | HTML `<table>` | Primitif tabel semantik (bisa dipakai juga oleh `DataTable`) |
| Typography | `src/components/ui/Typography.tsx` | HTML semantik | Gaya teks konsisten (`H1`–`H4`, `P`, `Blockquote`, `InlineCode`, `Lead`, `Muted`) |

**Komponen Chat / AI (opsional):** kalau aplikasi punya antarmuka chat AI ala shadcn, susun komponen `MessageScroller`, `Message`, `Bubble`, `Attachment`, `Marker`, dan `Trace` di `src/features/chat/` (atau `src/components/ui/` kalau dipakai lintas fitur) dengan memanfaatkan `ScrollArea` dan `Collapsible` dari `@ui-sdk/react`.

## Template wrapper `@ui-sdk/react` tambahan

Contoh wrapper tipis untuk komponen `@ui-sdk/react` di luar [ui.md](ui.md) yang dipakai fitur lain di skill ini.

### PasswordInput

`PasswordInput` menggabungkan kontrol input native dan tombol toggle tampil/sembunyi (ikon mata sudah digambar `web.css`). `inputRef` dan `onBlur` diteruskan ke `PasswordInputControl` supaya cocok dengan `Controller` react-hook-form.

```tsx
// src/components/ui/PasswordInput.tsx
import type { ComponentProps } from "react";

import {
  PasswordInput as BasePasswordInput,
  PasswordInputControl,
  PasswordInputToggle,
} from "@ui-sdk/react/password-input";
import { cn } from "cn";

type PasswordInputProps = ComponentProps<typeof BasePasswordInput> & {
  inputRef?: ComponentProps<typeof PasswordInputControl>["ref"];
  onBlur?: ComponentProps<typeof PasswordInputControl>["onBlur"];
  placeholder?: string;
};

export function PasswordInput({
  className,
  inputRef,
  onBlur,
  placeholder,
  ...props
}: PasswordInputProps) {
  return (
    <BasePasswordInput className={cn("w-full", className)} {...props}>
      <PasswordInputControl onBlur={onBlur} placeholder={placeholder} ref={inputRef} />
      <PasswordInputToggle aria-label="Tampilkan password" />
    </BasePasswordInput>
  );
}
```

### FileInput

```tsx
// src/components/ui/FileInput.tsx
export {
  FileInput,
  FileInputDropzone,
  FileInputItem,
  FileInputItemRemove,
  FileInputList,
  FileInputTrigger,
  formatFileSize,
} from "@ui-sdk/react/file-input";
```

## Template implementasi komponen tambahan

Contoh siap pakai untuk komponen tambahan di `src/components/ui/`. Buat hanya file yang memang dibutuhkan fitur.

### Alert

```tsx
// src/components/ui/Alert.tsx
import type { VariantProps } from "class-variance-authority";
import type { ComponentProps } from "react";

import { cva } from "class-variance-authority";
import { cn } from "cn";

const alertVariants = cva("flex flex-col gap-1 rounded-lg border px-4 py-3 text-sm", {
  variants: {
    variant: {
      default: "bg-background text-foreground",
      info: "border-info/40 bg-info/10 text-foreground",
      success: "border-success/40 bg-success/10 text-foreground",
      danger: "border-danger/40 bg-danger/10 text-danger",
    },
  },
  defaultVariants: { variant: "default" },
});

type AlertProps = ComponentProps<"div"> & VariantProps<typeof alertVariants>;

export function Alert({ className, variant, ...props }: AlertProps) {
  return <div className={cn(alertVariants({ variant }), className)} role="alert" {...props} />;
}

export function AlertTitle({ className, ...props }: ComponentProps<"h5">) {
  return <h5 className={cn("font-medium tracking-tight", className)} {...props} />;
}

export function AlertDescription({ className, ...props }: ComponentProps<"div">) {
  return <div className={cn("text-sm text-muted-foreground", className)} {...props} />;
}
```

### AspectRatio

```tsx
// src/components/ui/AspectRatio.tsx
import type { ComponentProps } from "react";

import { cn } from "cn";

type AspectRatioProps = ComponentProps<"div"> & {
  ratio?: number;
};

export function AspectRatio({ className, ratio = 16 / 9, style, ...props }: AspectRatioProps) {
  return (
    <div
      className={cn("relative w-full overflow-hidden", className)}
      style={{ aspectRatio: String(ratio), ...style }}
      {...props}
    />
  );
}
```

### Breadcrumb

```tsx
// src/components/ui/Breadcrumb.tsx
import type { ComponentProps } from "react";

import { cn } from "cn";
import { ChevronRight, MoreHorizontal } from "lucide-react";

export function Breadcrumb(props: ComponentProps<"nav">) {
  return <nav aria-label="Breadcrumb" {...props} />;
}

export function BreadcrumbList({ className, ...props }: ComponentProps<"ol">) {
  return (
    <ol
      className={cn("flex flex-wrap items-center gap-1.5 text-sm text-muted-foreground", className)}
      {...props}
    />
  );
}

export function BreadcrumbItem({ className, ...props }: ComponentProps<"li">) {
  return <li className={cn("inline-flex items-center gap-1.5", className)} {...props} />;
}

export function BreadcrumbLink({ className, ...props }: ComponentProps<"a">) {
  return <a className={cn("transition-colors hover:text-foreground", className)} {...props} />;
}

export function BreadcrumbPage({ className, ...props }: ComponentProps<"span">) {
  return (
    <span
      aria-current="page"
      className={cn("font-medium text-foreground", className)}
      {...props}
    />
  );
}

export function BreadcrumbSeparator({ children, className, ...props }: ComponentProps<"li">) {
  return (
    <li aria-hidden="true" className={cn("inline-flex items-center", className)} role="presentation" {...props}>
      {children ?? <ChevronRight className="size-3.5" />}
    </li>
  );
}

export function BreadcrumbEllipsis({ className, ...props }: ComponentProps<"span">) {
  return (
    <span aria-hidden="true" className={cn("inline-flex size-6 items-center justify-center", className)} role="presentation" {...props}>
      <MoreHorizontal className="size-4" />
      <span className="sr-only">Lainnya</span>
    </span>
  );
}
```

Untuk link internal TanStack Router, pakai `<Link className="transition-colors hover:text-foreground" to="...">` langsung di dalam `BreadcrumbItem`.

### ButtonGroup

```tsx
// src/components/ui/ButtonGroup.tsx
import type { VariantProps } from "class-variance-authority";
import type { ComponentProps } from "react";

import { cva } from "class-variance-authority";
import { cn } from "cn";

const buttonGroupVariants = cva("inline-flex w-fit items-stretch", {
  variants: {
    orientation: {
      horizontal:
        "flex-row [&>*:not(:first-child)]:-ml-px [&>*:not(:first-child)]:rounded-l-none [&>*:not(:last-child)]:rounded-r-none",
      vertical:
        "flex-col [&>*:not(:first-child)]:-mt-px [&>*:not(:first-child)]:rounded-t-none [&>*:not(:last-child)]:rounded-b-none",
    },
  },
  defaultVariants: { orientation: "horizontal" },
});

type ButtonGroupProps = ComponentProps<"div"> & VariantProps<typeof buttonGroupVariants>;

export function ButtonGroup({ className, orientation, ...props }: ButtonGroupProps) {
  return (
    <div
      className={cn(buttonGroupVariants({ orientation }), className)}
      role="group"
      {...props}
    />
  );
}
```

### Card

```tsx
// src/components/ui/Card.tsx
import type { ComponentProps } from "react";

import { cn } from "cn";

export function Card({ className, ...props }: ComponentProps<"div">) {
  return (
    <div
      className={cn("flex flex-col gap-4 rounded-xl border bg-background p-6 text-foreground shadow-sm", className)}
      {...props}
    />
  );
}

export function CardHeader({ className, ...props }: ComponentProps<"div">) {
  return (
    <div
      className={cn("grid auto-rows-min grid-cols-[1fr_auto] items-start gap-x-4 gap-y-1", className)}
      {...props}
    />
  );
}

export function CardTitle({ className, ...props }: ComponentProps<"h3">) {
  return <h3 className={cn("col-start-1 text-base font-semibold leading-none", className)} {...props} />;
}

export function CardDescription({ className, ...props }: ComponentProps<"p">) {
  return <p className={cn("col-start-1 text-sm text-muted-foreground", className)} {...props} />;
}

export function CardAction({ className, ...props }: ComponentProps<"div">) {
  return <div className={cn("col-start-2 row-span-2 row-start-1 self-start justify-self-end", className)} {...props} />;
}

export function CardContent({ className, ...props }: ComponentProps<"div">) {
  return <div className={cn("flex flex-col gap-3", className)} {...props} />;
}

export function CardFooter({ className, ...props }: ComponentProps<"div">) {
  return <div className={cn("flex items-center gap-2 pt-2", className)} {...props} />;
}
```

### CodeBlock

```tsx
// src/components/ui/CodeBlock.tsx
import type { ComponentProps } from "react";

import { cn } from "cn";
import { Check, Copy } from "lucide-react";
import { useState } from "react";

import { Button } from "@/components/ui/Button";

type CodeBlockProps = ComponentProps<"div"> & {
  code: string;
  label?: string;
};

export function CodeBlock({ className, code, label, ...props }: CodeBlockProps) {
  const [copied, setCopied] = useState(false);

  const handleCopy = () => {
    void navigator.clipboard.writeText(code).then(() => {
      setCopied(true);
      setTimeout(() => setCopied(false), 1500);
    });
  };

  return (
    <div className={cn("overflow-hidden rounded-lg border bg-muted/40", className)} {...props}>
      <div className="flex items-center justify-between border-b px-3 py-1.5 text-xs text-muted-foreground">
        <span>{label ?? "Kode"}</span>
        <Button aria-label="Salin kode" onClick={handleCopy} size="sm" type="button" variant="ghost">
          {copied ? <Check aria-hidden="true" className="size-3.5" /> : <Copy aria-hidden="true" className="size-3.5" />}
          {copied ? "Tersalin" : "Salin"}
        </Button>
      </div>
      <pre className="overflow-x-auto p-3 text-sm">
        <code>{code}</code>
      </pre>
    </div>
  );
}
```

### Empty

```tsx
// src/components/ui/Empty.tsx
import type { ComponentProps } from "react";

import { cn } from "cn";

export function Empty({ className, ...props }: ComponentProps<"div">) {
  return (
    <div
      className={cn(
        "flex flex-col items-center justify-center gap-4 rounded-xl border border-dashed p-8 text-center",
        className,
      )}
      {...props}
    />
  );
}

export function EmptyHeader({ className, ...props }: ComponentProps<"div">) {
  return <div className={cn("flex max-w-sm flex-col items-center gap-2", className)} {...props} />;
}

export function EmptyMedia({ className, ...props }: ComponentProps<"div">) {
  return (
    <div
      className={cn("flex size-10 items-center justify-center rounded-lg bg-muted text-muted-foreground", className)}
      {...props}
    />
  );
}

export function EmptyTitle({ className, ...props }: ComponentProps<"h3">) {
  return <h3 className={cn("text-base font-semibold", className)} {...props} />;
}

export function EmptyDescription({ className, ...props }: ComponentProps<"p">) {
  return <p className={cn("text-sm text-muted-foreground", className)} {...props} />;
}

export function EmptyContent({ className, ...props }: ComponentProps<"div">) {
  return <div className={cn("flex flex-wrap items-center justify-center gap-2", className)} {...props} />;
}
```

### InputGroup

```tsx
// src/components/ui/InputGroup.tsx
import type { ComponentProps } from "react";

import { Input as BaseInput } from "@ui-sdk/react/input";
import { Textarea as BaseTextarea } from "@ui-sdk/react/textarea";
import { cn } from "cn";

export function InputGroup({ className, ...props }: ComponentProps<"div">) {
  return (
    <div
      className={cn(
        "flex w-full items-center rounded-lg border bg-background focus-within:border-primary focus-within:ring-2 focus-within:ring-primary/30",
        className,
      )}
      role="group"
      {...props}
    />
  );
}

export function InputGroupAddon({ className, ...props }: ComponentProps<"div">) {
  return (
    <div
      className={cn("flex shrink-0 items-center gap-1.5 px-3 text-sm text-muted-foreground", className)}
      {...props}
    />
  );
}

export function InputGroupInput({ className, ...props }: ComponentProps<typeof BaseInput>) {
  return (
    <BaseInput
      className={cn("w-full flex-1 border-0 bg-transparent shadow-none focus-visible:ring-0", className)}
      {...props}
    />
  );
}

export function InputGroupTextarea({ className, ...props }: ComponentProps<typeof BaseTextarea>) {
  return (
    <BaseTextarea
      className={cn("w-full flex-1 border-0 bg-transparent shadow-none focus-visible:ring-0", className)}
      {...props}
    />
  );
}
```

### Item

```tsx
// src/components/ui/Item.tsx
import type { ComponentProps } from "react";

import { cn } from "cn";

export function ItemGroup({ className, ...props }: ComponentProps<"div">) {
  return <div className={cn("flex flex-col divide-y rounded-lg border", className)} role="list" {...props} />;
}

export function Item({ className, ...props }: ComponentProps<"div">) {
  return <div className={cn("flex items-center gap-3 p-3 text-sm", className)} role="listitem" {...props} />;
}

export function ItemMedia({ className, ...props }: ComponentProps<"div">) {
  return <div className={cn("flex shrink-0 items-center justify-center", className)} {...props} />;
}

export function ItemContent({ className, ...props }: ComponentProps<"div">) {
  return <div className={cn("flex min-w-0 flex-1 flex-col gap-0.5", className)} {...props} />;
}

export function ItemTitle({ className, ...props }: ComponentProps<"div">) {
  return <div className={cn("truncate font-medium", className)} {...props} />;
}

export function ItemDescription({ className, ...props }: ComponentProps<"p">) {
  return <p className={cn("truncate text-xs text-muted-foreground", className)} {...props} />;
}

export function ItemActions({ className, ...props }: ComponentProps<"div">) {
  return <div className={cn("flex shrink-0 items-center gap-2", className)} {...props} />;
}
```

### Kbd

```tsx
// src/components/ui/Kbd.tsx
import type { ComponentProps } from "react";

import { cn } from "cn";

export function Kbd({ className, ...props }: ComponentProps<"kbd">) {
  return (
    <kbd
      className={cn(
        "inline-flex h-5 min-w-5 items-center justify-center rounded border bg-muted px-1.5 font-mono text-xs font-medium text-muted-foreground",
        className,
      )}
      {...props}
    />
  );
}

export function KbdGroup({ className, ...props }: ComponentProps<"span">) {
  return <span className={cn("inline-flex items-center gap-1", className)} {...props} />;
}
```

### NativeSelect

```tsx
// src/components/ui/NativeSelect.tsx
import type { ComponentProps } from "react";

import { cn } from "cn";

export function NativeSelect({ className, ...props }: ComponentProps<"select">) {
  return (
    <select
      className={cn(
        "h-10 w-full rounded-lg border bg-background px-3 text-sm outline-none focus-visible:border-primary focus-visible:ring-2 focus-visible:ring-primary/30 disabled:opacity-50 aria-invalid:border-danger",
        className,
      )}
      {...props}
    />
  );
}

export function NativeSelectOption(props: ComponentProps<"option">) {
  return <option {...props} />;
}

export function NativeSelectOptGroup(props: ComponentProps<"optgroup">) {
  return <optgroup {...props} />;
}
```

### Sheet

`Sheet` adalah preset tipis di atas `@ui-sdk/react/drawer` dengan `side="right"` secara default, jadi fokus, escape, backdrop, dan drag tetap ditangani UI SDK.

```tsx
// src/components/ui/Sheet.tsx
import type { ComponentProps } from "react";

import { Drawer } from "@ui-sdk/react/drawer";

export {
  DrawerBackdrop as SheetBackdrop,
  DrawerClose as SheetClose,
  DrawerContent as SheetContent,
  DrawerDescription as SheetDescription,
  DrawerTitle as SheetTitle,
  DrawerTrigger as SheetTrigger,
} from "@ui-sdk/react/drawer";

export function Sheet({ side = "right", ...props }: ComponentProps<typeof Drawer>) {
  return <Drawer side={side} {...props} />;
}
```

### Skeleton

```tsx
// src/components/ui/Skeleton.tsx
import type { ComponentProps } from "react";

import { cn } from "cn";

export function Skeleton({ className, ...props }: ComponentProps<"div">) {
  return <div aria-hidden="true" className={cn("animate-pulse rounded-md bg-muted", className)} {...props} />;
}
```

### Spinner

```tsx
// src/components/ui/Spinner.tsx
import type { ComponentProps } from "react";

import { cn } from "cn";
import { Loader2 } from "lucide-react";

export function Spinner({ className, ...props }: ComponentProps<typeof Loader2>) {
  return (
    <Loader2
      aria-label="Memuat..."
      className={cn("size-4 animate-spin", className)}
      role="status"
      {...props}
    />
  );
}
```

Untuk tombol yang sedang proses, komposisikan `Spinner` + `disabled` langsung di dalam `<Button>`:

```tsx
<Button disabled={save.isPending} type="submit">
  {save.isPending && <Spinner />}
  Simpan
</Button>
```

### Table

```tsx
// src/components/ui/Table.tsx
import type { ComponentProps } from "react";

import { cn } from "cn";

export function Table({ className, ...props }: ComponentProps<"table">) {
  return (
    <div className="w-full overflow-x-auto">
      <table className={cn("w-full caption-bottom text-sm", className)} {...props} />
    </div>
  );
}

export function TableHeader({ className, ...props }: ComponentProps<"thead">) {
  return <thead className={cn("border-b text-left text-muted-foreground", className)} {...props} />;
}

export function TableBody({ className, ...props }: ComponentProps<"tbody">) {
  return <tbody className={cn("divide-y", className)} {...props} />;
}

export function TableFooter({ className, ...props }: ComponentProps<"tfoot">) {
  return <tfoot className={cn("border-t bg-muted/50 font-medium", className)} {...props} />;
}

export function TableRow({ className, ...props }: ComponentProps<"tr">) {
  return <tr className={cn("transition-colors hover:bg-muted/40", className)} {...props} />;
}

export function TableHead({ className, ...props }: ComponentProps<"th">) {
  return <th className={cn("px-3 py-2 font-medium", className)} {...props} />;
}

export function TableCell({ className, ...props }: ComponentProps<"td">) {
  return <td className={cn("px-3 py-2 align-middle", className)} {...props} />;
}

export function TableCaption({ className, ...props }: ComponentProps<"caption">) {
  return <caption className={cn("mt-3 text-sm text-muted-foreground", className)} {...props} />;
}
```

### Typography

```tsx
// src/components/ui/Typography.tsx
import type { ComponentProps } from "react";

import { cn } from "cn";

export function H1({ className, ...props }: ComponentProps<"h1">) {
  return <h1 className={cn("text-3xl font-bold tracking-tight", className)} {...props} />;
}

export function H2({ className, ...props }: ComponentProps<"h2">) {
  return <h2 className={cn("text-2xl font-semibold tracking-tight", className)} {...props} />;
}

export function H3({ className, ...props }: ComponentProps<"h3">) {
  return <h3 className={cn("text-xl font-semibold tracking-tight", className)} {...props} />;
}

export function H4({ className, ...props }: ComponentProps<"h4">) {
  return <h4 className={cn("text-lg font-semibold tracking-tight", className)} {...props} />;
}

export function P({ className, ...props }: ComponentProps<"p">) {
  return <p className={cn("leading-7", className)} {...props} />;
}

export function Blockquote({ className, ...props }: ComponentProps<"blockquote">) {
  return <blockquote className={cn("border-l-2 pl-4 italic text-muted-foreground", className)} {...props} />;
}

export function InlineCode({ className, ...props }: ComponentProps<"code">) {
  return <code className={cn("rounded bg-muted px-1.5 py-0.5 font-mono text-sm", className)} {...props} />;
}

export function Lead({ className, ...props }: ComponentProps<"p">) {
  return <p className={cn("text-lg text-muted-foreground", className)} {...props} />;
}

export function Muted({ className, ...props }: ComponentProps<"p">) {
  return <p className={cn("text-sm text-muted-foreground", className)} {...props} />;
}
```

### Sidebar dan Chart

- **Sidebar:** komposisikan `<aside>` statis di layar besar (`hidden md:flex md:w-64 md:flex-col border-r`) dan `Drawer` (`side="left"`) dari `@ui-sdk/react/drawer` untuk layar kecil, dengan menu navigasi yang sama. Simpan di `src/components/ui/Sidebar.tsx` kalau dipakai di beberapa layout.
- **Chart:** pasang `recharts` hanya saat aplikasi memang butuh grafik, lalu bungkus container responsif dan tooltip warna tema (`var(--primary)`, `var(--muted-foreground)`, `var(--border)`) di `src/components/ui/Chart.tsx`.

**Hindari:**

- Membuat semua file di katalog di atas sejak hari pertama. Buat komponen hanya saat halaman atau fitur membutuhkannya.
- Menulis komponen interaktif (dialog, select, tabs, accordion, drawer, tooltip, combobox) dengan `<div>` dan `role=` manual padahal sudah ada di katalog `@ui-sdk/react`.
- Menebak nama part atau props komponen `@ui-sdk/react` tanpa membaca `node_modules/@ui-sdk/react/docs/components/<entry>.md`.
- Menjalankan `shadcn init` atau mencampur primitif Radix UI / Base UI dengan `@ui-sdk/react` di proyek yang sama.
- Memasang library toast terpisah (`react-hot-toast`, `sonner`) saat `@ui-sdk/react/toast` sudah tersedia.
- Menaruh prop `isLoading` di `Button` — komposisikan `<Spinner />` + `disabled`.
- Memakai warna mentah Tailwind (`bg-blue-500`, `text-gray-500`) atau `dark:` manual di komponen `ui/` padahal token tema sudah tersedia.
