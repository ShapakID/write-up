# Bandit Level 4

## Tujuan

Password untuk level berikutnya disimpan di satu-satunya file yang bisa dibaca manusia (human-readable) di dalam folder `inhere`.

## Langkah

1. kita pakai ls untuk cek folder yang ada. terdapat folder/directory inhere.

   ```bash
   ls
   ```

2. kita masuk ke folder/directory dengan menggunakan cd. command :

   ```bash
   cd inhere
   ```

3. setelah masuk ke directory inhere. sekali lagi kita gunakan command ls. disini, banyak sekali file-file yang tidak mungkin kita baca satu-persatu

   ```bash
   ls -la
   ```

4. kita cek semua tipe file dengan menggunakan :

   ```bash
   file ./*
   ```

   atau

   ```bash
   file ./-file*
   ```

catatan : * di command ini menandakan semua file akan masuk ke dalam command tersebut tanpa perlu kita input satu-persatu

5. disini terlihat bahwa file ./-file07 merupakan file ASCII text yang bisa dibaca manusia. lalu kita gunakan command untuk membaca isi file

   ```bash
   cat ./-file07
   ```

6. password ditemukan

## Yang kupelajari

1. masuk ke directory menggunakan command cd nama directory
2. cek tile file dengan command file nama file
3. jika ingin cek semua file tanpa perlu input satu-persatu, cukup dengan *. contoh `cat ./*` jka ingin baca semua file di directory tersebut atau `file ./*` untuk cek semua tipe file yang ada di directory tersebut
