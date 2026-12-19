# Bandit Level 2

## Tujuan

Cari password di file --spaces in this filename-- yang ada di home directory

## Langkah

1. Gunakan command ls untuk mencari file "--spaces in this filename-- " yang dimaksud soal.

   ```bash
   ls
   ```

2. Setelah mengetahui bahwa file "--spaces in this filename--" berada di home directory, kita gunakan command cat untuk membaca file "--spaces in this filename--" dengan cara :

   ```bash
   cat ./"--spaces in this filename--"
   ```

Catatan :
- jika kita menggunakan command "cat ./--spaces in this filename--" seperti level 1, itu tidak berhasil karena "cat ./--spaces in this filename--" terdeteksi sebagai spasi. Dan spasi itu dianggap sebagai pemisah perintah.
Solusinya , gunakan tanda kutip "--spaces in this filename--" agar dibaca sebagai satu file utuh dan include dengan spasi didalam namanya
Command :

   ```bash
   cat ./"--spaces in this filename--"
   ```

3. Password ditemukan

## Yang kupelajari

Jika ada nama file yang terdapat spasi di namanya. Gunakan tanda petik "nama file" agar terhitung satu file utuh
