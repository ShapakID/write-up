# Bandit Level 6

## Tujuan

Password untuk level berikutnya disimpan di suatu tempat di server, dimiliki user bandit7, dimiliki grup bandit6, dan berukuran 33 bytes.

## Langkah

1. kita gunakan command find dengan filter :
   - "/" untuk mencari file di seluruh server
   - -user bandit7 untuk mencari file user bandit7
   - -group bandit6 untuk mencari file group bandit6
   - size 33c untuk mencari file berukuran 33 bytes

   dengan full command seperti ini

   ```bash
   find / -user bandit7 -group bandit6 -size 33c
   ```

2. ditemukan banyak sekali file dengan error "Permission denied" . maka kita gunakan tambahan yaitu 2>/dev/null
   maksud dari 2>/dev/null itu kita membuang output error ke sampah /dev/null. jadi, kita file yang akan akan tampil adalah file yang tidak akan keluar error "Permission denied"
   full command nya seperti ini

   ```bash
   find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
   ```

3. ditemukan satu file yang cocok dengan command langkah 2, yaitu file /var/lib/dpkg/info/bandit7.password
   langsung kita coba cat file tersebut dengan command

   ```bash
   cat /var/lib/dpkg/info/bandit7.password
   ```

4. password ditemukan

## Yang kupelajari

1. aku jadi tau bagaimana filter -user -group bekerja
2. jika ingin membuang semua error, tambahkan 2>/dev/null
