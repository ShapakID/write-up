# Bandit Level 5

## Tujuan

Password untuk level berikutnya disimpan di file di suatu tempat di dalam folder `inhere`, dengan ciri:
- bisa dibaca manusia (human-readable)
- ukuran 1033 bytes
- tidak bisa dieksekusi (not executable)

## Langkah

1. kita cek directory / file yang ada di home directory sekarang dengan memakai ls dan ditemukan folder inhere dan masuk ke directory tersebut dengan command

   ```bash
   ls
   cd inhere
   ```

2. kita lakukan ls kembali di directory inhere. dan ditemukan banyak sekali folder maybehereXX , tidak mungkin kita baca semua satu persatu. maka kita lakukan command find dengan filter size yaitu 1033c

   ```bash
   ls
   find ./* -size 1033c
   ```

3. terdapat satu file yang cocok. yaitu ./maybehere07/.file2. lalu kita cek file ./maybehere07/.file2 dengan command apakah cek nya bisa dibaca oleh manusia. dan file tersebut berua ASCII text, dan yang pasti bisa di baca manusia.

   ```bash
   file ./maybehere07/.file2
   ```

4. kita cek permissions file ./maybehere07/.file2 , dengan dan terlihat

   ```bash
   ls -l ./maybehere07/.file2
   ```

   ```text
   -rw-r----- 1 root bandit5 1033 Oct 25 13:37 ./maybehere07/.file2
   ```

file nya hanya bisa di read dan write oleh pemiliknya (root), dan hanya bisa di read oleh grup bandit5.
dan clue dari soal sudah terverifikasi semua.
- bisa dibaca manusia
- berukuran 1033 bytes
- file non executeable

5. lakukan

   ```bash
   cat ./maybehere07/.file2
   ```

6. password ditemukan

## Yang kupelajari

1. aku jadi tau cara find dengan filter tambahan
2. aku jadi tau cara melihat permission per file
