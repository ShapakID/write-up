# Bandit Level 17

## Tujuan

Ada 2 file di home directory: `passwords.old` dan `passwords.new`. Password untuk level berikutnya adalah satu-satunya baris yang berubah di antara keduanya.

## Langkah

1. untuk mengetahui perbedaan antara password lama dengan yang baru, kita gunakan command diff dengan format seperti ini

   ```bash
   diff passwords.old passwords.new
   ```

   catatan :
   tanda < menandakan itu password lama
   sedangkan > merupakan password baru

2. password ditemukan

## Yang kupelajari

diff digunakan untuk mengetahui perbandingan antara file satu dengan file lainnya. Di level ini, formatnya seperti ini :

```bash
diff pw.lama pw.baru
```

lalu akan ada line yang terlihat jika ada perbedaan didalamnya

```text
42c42
< wayaw
---
> cihuy
```

maksudnya disini, line yang berubah itu line 42.
lalu line 42 sebelumnya itu wayaw, berubah jadi cihuy di file baru
