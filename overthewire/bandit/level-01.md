# Bandit Level 1

## Tujuan

Temukan password di file bernama "-" di home directory level 1

## Langkah

1. Gunakan command ls untuk mencari file "-" yang dimaksud soal.

   ```bash
   ls
   ```

2. Setelah mengetahui bahwa file "-" berada di home directory, kita gunakan command cat untuk membaca file "-" dengan cara :

   ```bash
   cat ./-
   ```

Catatan :
- jika kita menggunakan command "cat -" seperti level 0, itu tidak berhasil karena "cat -" memiliki fungsi untuk membaca dari keyboard, jadi dia akan menunggu kita untuk mengetik.
- "./" memiliki arti "folder saat ini".  Jadi, "./-" memiliki arti yang jelas. Yaitu , file bernama "-" yang ada di folder ini. Ini membuat cat paham untuk membaca file yang mana.

3. Password ditemukan

## Yang kupelajari

Aku bisa memahami cara lain penggunaan command cat
