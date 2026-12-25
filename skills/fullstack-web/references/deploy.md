# Build dan deploy

`bun run build` menghasilkan satu folder `.output/` yang berisi frontend dan server sekaligus. Di server, PM2 menjalankan `.output/server/index.mjs` dengan Bun lewat `ecosystem.config.cjs`, satu proses saja.

```js
// ecosystem.config.cjs
module.exports = {
  apps: [
    {
      name: "my-app",
      script: ".output/server/index.mjs",
      interpreter: "bun",
      env: {
        NODE_ENV: "production",
        PORT: 3000,
      },
    },
  ],
};
```

```sh
# deploy pertama
bun install
bun run build
bun run db:migrate
pm2 start ecosystem.config.cjs
pm2 save

# deploy berikutnya
git pull
bun install
bun run build
bun run db:migrate
pm2 reload ecosystem.config.cjs
```

Rahasia seperti `DATABASE_URL` disimpan di file `.env` di folder app pada server, bukan di `ecosystem.config.cjs` dan bukan di repo. Bun membaca `.env` sendiri saat menjalankan app, jadi jalankan `pm2 start` dari folder app. Jalankan `bun run db:migrate` sebelum `pm2 reload`, supaya versi baru langsung ketemu tabel yang benar.

**Hindari:**

- Menjalankan `bun run dev` di server production. Yang dijalankan selalu hasil build di `.output/`.
- Mode cluster (`instances`, `exec_mode`) sebelum memang perlu. Satu proses sudah cukup, dan cluster dengan Bun butuh PM2 yang juga jalan di Bun.
- Menulis `DATABASE_URL` atau rahasia lain di `ecosystem.config.cjs`, karena file itu ikut di-commit.
