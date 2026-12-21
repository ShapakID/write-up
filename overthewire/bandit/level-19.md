# Bandit Level 19

## Tujuan

Di home directory ada file setuid yang jalan sebagai user bandit20. Pakai file itu buat baca password di `/etc/bandit_pass/bandit20`.

## Langkah

1. disini kita disediakan file yang executeable . jika kita pakai ls -l, maka muncul ini

   ```text
   -rwsr-x--- 1 bandit20 bandit19 14880 Oct 25 13:37 bandit20-do
   ```

   yang berarti ini miliknya bandit20
   kita coba jalankan dengan

   ```bash
   ./bandit20-do
   ```

   muncul

   ```text
   Run a command as another user.
     Example: ./bandit20-do whoami
   ```

2. saat kita coba ini

   ```bash
   ./bandit20-do whoami
   ```

   muncul

   ```text
   bandit20
   ```

   intinya, file ini bertindak sebagai bandit20
   langsung kita eksekusi untuk cat passwordnya

   ```bash
   ./bandit20-do cat /etc/bandit_pass/bandit20
   ```

3. passwoord ditemukan

## Yang kupelajari

cara menggunakan file executeable di linux, tinggal

```bash
./namafile
```

tapi pastikan dulu pada saat kita ls -l , dia harus ada x nya, menandakan bahwa dia bisa di execute di terminal

nah, di pada saat kita ls -l
di file bandit20-do , permission nya dia -rwsr-x. harusnya x berada di posisi ketiga, yaitu di s, (rwx). s disini adalah setuid, maksudnya, programnya jalan dengan atas nama bandit20. Jika cuma rwx biasa, programnya nanti atas nama bandi19, bukan bandit20
