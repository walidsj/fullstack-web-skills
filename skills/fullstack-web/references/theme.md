# Tailwind, tema dan dark mode

Tailwind v4 cukup satu plugin Vite dan satu file CSS global, tanpa `tailwind.config.js`. File ini diimpor sekali di `App.tsx`.

```css
/* src/styles/globals.css */
/* Urutan wajib: layer ui-sdk paling atas, Tailwind, lalu web.css di layer(components)
   supaya reset Tailwind tidak menghapus web.css dan class utility Tailwind tetap menang */
@import "@ui-sdk/core/layer.css";
@import "tailwindcss";
@import "@ui-sdk/core/web.css" layer(components);

/* dark: aktif kalau <html> punya class "dark", bukan mengikuti setelan OS langsung */
@custom-variant dark (&:where(.dark, .dark *));

/* Warna tema ala Bootstrap. Ganti di sini untuk mengubah warna seluruh aplikasi */
:root {
  --radius: 0.5rem;

  /* halaman */
  --background: #ffffff;
  --foreground: #212529;
  --muted: #e9ecef; /* latar hover, item terpilih */
  --muted-foreground: #6c757d; /* teks sekunder */
  --border: #dee2e6;

  /* warna aksi, masing-masing dengan warna teks di atasnya */
  --primary: #0d6efd;
  --primary-foreground: #ffffff;
  --secondary: #6c757d;
  --secondary-foreground: #ffffff;
  --success: #198754;
  --success-foreground: #ffffff;
  --info: #0dcaf0;
  --info-foreground: #000000;
  --danger: #dc3545;
  --danger-foreground: #ffffff;

  /* Hubungkan token @ui-sdk/core/web.css ke warna tema di atas */
  --ui-radius: var(--radius);
  --ui-font-sans: "Inter", sans-serif;
  --ui-background: var(--background);
  --ui-foreground: var(--foreground);
  --ui-muted: var(--muted);
  --ui-muted-foreground: var(--muted-foreground);
  --ui-border: var(--border);
  --ui-input: var(--border);
  --ui-primary: var(--primary);
  --ui-primary-foreground: var(--primary-foreground);
  --ui-destructive: var(--danger);
  --ui-ring: var(--primary);
  --ui-ring-border: var(--primary);
}

.light {
  color-scheme: light;
}

/* Mode gelap cukup mengganti warna halaman dan color-scheme; lima warna aksi tetap sama */
.dark {
  color-scheme: dark;
  --background: #212529;
  --foreground: #dee2e6;
  --muted: #343a40;
  --muted-foreground: #adb5bd;
  --border: #495057;
}

/* Daftarkan variabel di atas sebagai class Tailwind: bg-primary, text-danger, bg-muted, dst */
@theme inline {
  --font-sans: "Inter", sans-serif;
  --radius-lg: var(--radius);
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-border: var(--border);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-success: var(--success);
  --color-success-foreground: var(--success-foreground);
  --color-info: var(--info);
  --color-info-foreground: var(--info-foreground);
  --color-danger: var(--danger);
  --color-danger-foreground: var(--danger-foreground);
}

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground antialiased;
  }
}
```

**Theming.** Polanya mengikuti Bootstrap: ada lima warna aksi (`primary`, `secondary`, `success`, `info`, `danger`), masing-masing dengan pasangan `-foreground` untuk teks di atasnya, ditambah warna halaman (`background`, `foreground`, `muted`, `muted-foreground`, `border`). Nilainya ditulis di `:root`, lalu diteruskan ke token `--ui-*` milik `@ui-sdk/core/web.css` supaya seluruh komponen UI SDK otomatis ikut warna tema tanpa banyak class Tailwind tambahan. `.dark` cukup mengganti warna halaman dan `color-scheme: dark` (agar token `light-dark()` di `web.css` seperti `--ui-overlay` dan `--ui-shadow` ikut berubah). `@theme inline` menjadikan semuanya class seperti `bg-primary`, `text-danger` atau `hover:bg-muted`. Komponen hanya memakai nama-nama ini, jadi tidak perlu `dark:` di tiap class, dan warna aplikasi cukup diganti di satu file. Varian `Button` dan `Badge` memakai lima nama yang sama. Kalau butuh warna lain (misalnya `warning`), tambahkan dengan cara yang sama: isi di `:root`, lalu daftarkan di `@theme inline`. Gaya global yang kecil masuk `@layer base`.

**Dark mode.** Polanya mengikuti shadcn untuk Vite: `ThemeProvider` menyimpan pilihan tema (`light`, `dark` atau `system`) di `localStorage`, lalu memasang class `light` atau `dark` di `<html>`. Baris `@custom-variant` di `globals.css` membuat varian `dark:` Tailwind mengikuti class itu. Provider dipasang di `App.tsx`, dan tombolnya ada di `ModeToggle.tsx`. Keduanya di `src/components/` karena dipakai di seluruh aplikasi.

```tsx
// src/components/ThemeProvider.tsx
import type { ReactNode } from "react";

import { createContext, use, useEffect, useState } from "react";
import { z } from "zod";

export const THEME_STORAGE_KEY = "theme";

const themeSchema = z.enum(["light", "dark", "system"]);

type Theme = z.infer<typeof themeSchema>;

type ThemeContextValue = {
  theme: Theme;
  setTheme: (theme: Theme) => void;
};

const ThemeContext = createContext<ThemeContextValue | null>(null);

// Nilai di localStorage bisa apa saja, jadi dicek dengan zod; kalau tidak valid pakai "system"
function getStoredTheme() {
  const stored = localStorage.getItem(THEME_STORAGE_KEY);
  return themeSchema.catch("system").parse(stored);
}

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setThemeState] = useState(getStoredTheme);

  useEffect(() => {
    const systemTheme = window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light";
    const resolvedTheme = theme === "system" ? systemTheme : theme;
    const root = document.documentElement;

    root.classList.remove("light", "dark");
    root.classList.add(resolvedTheme);
  }, [theme]);

  const setTheme = (nextTheme: Theme) => {
    localStorage.setItem(THEME_STORAGE_KEY, nextTheme);
    setThemeState(nextTheme);
  };

  const value = { theme, setTheme };

  return <ThemeContext value={value}>{children}</ThemeContext>;
}

export function useTheme() {
  const context = use(ThemeContext);
  if (!context) throw new Error("useTheme harus dipakai di dalam ThemeProvider");

  return context;
}
```

`ModeToggle` memakai `Menu` dan `buttonVariants` dari `ui/`, dengan ikon dari `lucide-react` seperti di shadcn. Ikon matahari dan bulan bertukar lewat varian `dark:`, jadi tidak perlu state tambahan.

```tsx
// src/components/ModeToggle.tsx
import { cn } from "cn";
import { Moon, Sun } from "lucide-react";

import { useTheme } from "@/components/ThemeProvider";
import { buttonVariants } from "@/components/ui/Button";
import { Menu, MenuContent, MenuItem, MenuTrigger } from "@/components/ui/Menu";

export function ModeToggle() {
  const { setTheme } = useTheme();

  return (
    <Menu>
      <MenuTrigger className={cn(buttonVariants({ variant: "outline", size: "sm" }), "relative")}>
        <Sun className="size-4 scale-100 rotate-0 transition-all dark:scale-0 dark:-rotate-90" />
        <Moon className="absolute size-4 scale-0 rotate-90 transition-all dark:scale-100 dark:rotate-0" />
        <span className="sr-only">Ganti tema</span>
      </MenuTrigger>
      <MenuContent>
        <MenuItem onSelect={() => setTheme("light")} value="light">
          Terang
        </MenuItem>
        <MenuItem onSelect={() => setTheme("dark")} value="dark">
          Gelap
        </MenuItem>
        <MenuItem onSelect={() => setTheme("system")} value="system">
          Ikuti sistem
        </MenuItem>
      </MenuContent>
    </Menu>
  );
}
```

Taruh `<ModeToggle />` di layout, misalnya di header pada `RootLayout` di `__root.tsx`. Karena komponen memakai warna tema (`bg-background`, `text-muted-foreground`, dst), mode gelap ikut berganti tanpa `dark:` di tiap class. `dark:` hanya dipakai untuk hal yang memang beda di mode gelap, seperti ikon di `ModeToggle`.

**Hindari:**

- `@apply` untuk menyusun ulang class utility jadi class buatan sendiri.
- File `tailwind.config.js` di v4.
