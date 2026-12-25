# Tanggal dan waktu dengan date-fns

Semua pemformatan, parsing, perbandingan, dan perhitungan tanggal/waktu memakai `date-fns` dengan locale bahasa Indonesia dari `date-fns/locale`. Jangan menambah library tanggal lain seperti `moment`, `dayjs`, atau `luxon`.

## Helper format

Kalau format yang sama dipakai di beberapa tempat, taruh fungsi kecilnya di `src/utils/date.ts` agar konsisten di seluruh aplikasi.

```ts
// src/utils/date.ts
import { format, formatDistanceToNow } from "date-fns";
import { id } from "date-fns/locale";

export function formatDate(date: Date) {
  return format(date, "d MMM yyyy", { locale: id });
}

export function formatDateTime(date: Date) {
  return format(date, "d MMM yyyy, HH:mm", { locale: id });
}

export function formatRelativeTime(date: Date) {
  return formatDistanceToNow(date, { addSuffix: true, locale: id });
}
```

Kalau proyek memakai bahasa selain Indonesia, ganti `id` dengan locale yang sesuai dari `date-fns/locale`.

## Perhitungan, perbandingan, dan parsing

Panggil fungsi `date-fns` langsung di tempat pemakaian (semuanya immutable, mengembalikan `Date` baru):

```ts
import { addDays, endOfDay, isAfter, parseISO, startOfDay } from "date-fns";

const start = startOfDay(parseISO("2026-12-26"));
const deadline = endOfDay(addDays(start, 7));
const isOverdue = isAfter(new Date(), deadline);
```

- **Database & API:** Prisma 8 menyimpan timestamp di PostgreSQL sebagai `timestamptz` (UTC) dan membacanya sebagai `Date`, dan oRPC menyerialisasikan `Date` langsung antar server dan client.
- **Validasi zod:** pakai `z.coerce.date()` untuk input tanggal berupa `Date`, atau `z.iso.date()` / `z.iso.datetime()` kalau input berupa string ISO lalu ubah dengan `parseISO()`.
- **Input di UI:** pakai `DatePicker`, `DateInput`, `Calendar`, atau `TimeInput` dari `@ui-sdk/react` (lihat [components.md](components.md)).
- **Zona waktu eksplisit:** di browser, `format()` memakai zona waktu lokal user. Kalau server perlu memformat atau menghitung rentang hari di zona waktu tetap (misalnya `Asia/Jakarta` untuk laporan harian), pasang `@date-fns/tz` dan bungkus dengan `new TZDate(date, "Asia/Jakarta")`.

**Hindari:**

- Memasang `moment`, `dayjs`, atau `luxon` di samping `date-fns`.
- Menghitung selisih atau menambah hari secara manual dengan milidetik (`24 * 60 * 60 * 1000`). Pakai `addDays`, `subDays`, `differenceInDays`, dsb.
- Memutasi objek `Date` langsung (`date.setDate(...)`, `date.setHours(...)`). Fungsi `date-fns` selalu mengembalikan `Date` baru.
- Memakai `new Date("2026-12-26")` untuk parsing string tanggal (rawan geser hari karena dianggap UTC). Pakai `parseISO()` atau `parse()`.
- Menulis `toLocaleDateString` / `Intl.DateTimeFormat` berulang di komponen halaman; pakai helper `date-fns` di `src/utils/date.ts` supaya format konsisten.
