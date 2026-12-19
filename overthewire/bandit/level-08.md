# Bandit Level 8

## Tujuan

Password untuk level berikutnya disimpan di file `data.txt`, dan merupakan satu-satunya baris yang hanya muncul satu kali.

## Langkah

1. kita gunakan 2 command yaitu sort dan uniq. Lalu kita sambung dengan pipe "|" . agar command sort langsung bisa di teruskan command uniq tanpa perlu kita simpan dahulu ke dalam file.
   full command seperti ini :

   ```bash
   sort data.txt | uniq -u
   ```

   catatan :
   kita sortir data.txt lalu kita teruskan langsung ke command uniq dengan parameter -u , yaitu hanya menampilkan kata yang hanya keluar sekali

2. password ditemukan

## Yang kupelajari

1. aku jadi tau cara menjalankan 2 command sekaligus tanpa harus disimpan dlu (pakai pipe)
2. aku jadi tau penggunaan sort dan uniq
