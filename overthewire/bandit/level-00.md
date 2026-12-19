# Bandit Level 0

## Tujuan

Mencari password di file bername "readme" yang terdapat pada home directory bandit0

## Langkah

1. Login level 0 menggunakan ssh. dengan username , password, port, dan host yg sudah disediakan berikut command yang digunakan :

   ```bash
   ssh bandit0@bandit.labs.overthewire.org -p 2220
   ```

   dengan password : bandit0

2. gunakan command ls untuk melihat file/directory yang ada di bandit0 dan ditemukan file bernama "readme".

   ```bash
   ls
   ```

3. gunakan command cat untuk membaca isi file "readme" dengan cara :

   ```bash
   cat readme
   ```

4. password ditemukan

## Yang kupelajari

Aku jadi tau bagaimana cara untuk

1. cara melihat file / folder yang tersedia di directory saat ini dengan command linux "ls"
2. membaca sebuah file dengan command linux dengan "cat"
