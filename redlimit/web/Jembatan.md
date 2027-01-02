# Jembatan

## Tujuan

RedPay, dashboard bank digital. Halaman `/admin` dijaga middleware: tanpa header auth internal yang benar, kamu dilempar ke `/wrong`. Middleware-nya satu-satunya lapisan otorisasi di sana.

## Langkah

1. Pertama aku buka halaman dashboard bank, lalu ke `/admin`. Hasilnya `307 Temporary Redirect`, aku dilempar ke `/wrong`. Ini kucek dulu buat pembanding. Kalau nanti hasilnya berubah dari `307` jadi `200`, berarti header yang kutambah `x-middleware-subrequest` ngaruh.
2. Aku pakai Caido Replay. Kalau di Replay, pas mau edit-edit header bisa berulang kali. Kalau Intercept cuma sekali. Di soal ini kepakai karena aku coba nilai 1x dulu, nggak ngaruh, terus kuganti jadi 5x.
3. Di HTTP History aku menemukan `_next`. Itu tanda targetnya pakai Next.js. `_next` itu bukan celahnya, tapi petunjuk kalau target pakai Next.js, jadi aku tahu header apa yang rentan.
4. Di Replay aku tambahkan header `x-middleware-subrequest: middleware`, nggak ngaruh. Hasilnya tetap status `307`, karena hitungannya baru 1x.
5. Jadi, biar ngaruh, tulis `middleware`-nya 5x:

   ```http
   x-middleware-subrequest: middleware:middleware:middleware:middleware:middleware
   ```

   Hasilnya status `200`, karena hitungannya sudah 5x.
6. Di halaman `/admin` aku menemukan flag, lalu kusubmit dan hasilnya berhasil. Flag tidak kutulis di sini.

## Yang kupelajari

- Header itu penghitung putaran middleware. Kalau hitungannya kurang dari 5, maka akan dicek oleh auth, lalu gagal, lalu terlempar ke `/wrong`. Kalau sudah 5, sistem akan langsung skip auth dan langsung direct ke `/admin`.
- Ini CVE-2025-29927, celah Next.js yang bug-nya di header internal yang dipercaya walau dikirim dari luar, alias dari kitanya.
- Jujur kemarin aku nggak tahu yang `_next` itu mau diapakan.
