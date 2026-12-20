# Bandit Level 15

## Tujuan

Password untuk level berikutnya bisa didapat dengan mengirim password level ini ke port 30001 di localhost, memakai enkripsi SSL.

## Langkah

1. berbeda dengan level 14, di level 15 ini dia memakai enkripsi SSL. Jadi kita tidak bisa memakai nc, kita pakai openssl dengan full command seperti ini :

   ```bash
   openssl s_client -connect localhost:30001
   ```

2. setelah itu, sama seperti di level 14, masukkan password . Tapi kali ini password level 15.
3. Password ditemukan

## Yang kupelajari

kurang lebih sama seperti nc. jika server memakai enkripsi SSL. pakai openssl
