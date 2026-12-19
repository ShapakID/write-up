# Bandit Level 3

## Tujuan

Password untuk level berikutnya disimpan di file tersembunyi di dalam folder `inhere`.

## Langkah

1. Gunakan ls untuk cek apa yang ada di home directory

   ```bash
   ls
   ```

2. terdapat folder inhere, kita pakai cd inhere untuk masuk ke folder/directory inhere

   ```bash
   cd inhere
   ```

3. kita gunakan ls lagi . tetapi disini kosong. kita pakai command find

   ```bash
   ls
   find
   ```

4. ditemukan file tersembunyi. bernama ./...Hiding-From-You. kita pakai cat ./...Hiding-From-You untuk ambil password nya

   ```bash
   cat ./...Hiding-From-You
   ```

5. password ditemukan

## Yang kupelajari

File yang namanya diawali titik itu tersembunyi / hidden, ls biasa jadi nggak kelihatan, jadi pakai find / `ls -la` buat menampilkan file tersembunyi itu
