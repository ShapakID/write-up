# Bandit Level 9

## Tujuan

Password untuk level berikutnya disimpan di file `data.txt`, di antara sedikit string yang bisa dibaca manusia, dan diawali beberapa tanda `=`.

## Langkah

1. seperti level sebelumnya, kita pakai 2 command, tpi sedikit berbeda, kita pakai strings dan grep. strings ini untuk mengambil format string aja yang ada di file tersebut dan diteruskan pakai pipe "|"
   full command :

   ```bash
   strings data.txt | grep =
   ```

2. password ditemukan

## Yang kupelajari

aku jadi tau bagaimana cara ambil strings aja di file yang banyak teks yg non strings
