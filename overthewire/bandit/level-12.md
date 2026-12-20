# Bandit Level 12

## Tujuan

Password untuk level berikutnya disimpan di file `data.txt`, yang merupakan hexdump dari file yang sudah dikompresi berulang kali.

## Langkah

1. kita lakukan file data.txt terlebih dahulu. diketahui bahwa data.txt merupakan ASCII Text file. Lalu kita lakukan head data.txt untuk melihat 10 line teratas dari file tersebut tanpa perlu membuka semua isi file tersebut.

   ```bash
   file data.txt
   head data.txt
   ```

2. Diketahui pula di offset pertama, terdapat byte 1f8b.

   ```text
   00000000: 1f8b 0808 ff05 de6a 0203 6461 7461 322e  .......j..data2.
   00000010: 6269 6e00 0149 02b6 fd42 5a68 3931 4159  bin..I...BZh91AY
   ```

   Jika kita telusuri di google. magic byte 1f8b merupakan file gzip. Berarti file ini sebelumnya merupakan file gzip.
   ~ Thanks Google 🙏

   ![Screenshot hasil penelusuran Google tentang magic byte 1F 8B](images/level-12-magic-byte.png)

3. Kita lakukan beberapa langkah , kita buat directory sementara, masuk ke sana, dan copy file data.txt ke dalam directory sementara yang kita buat . Full command seperti ini :

   ```bash
   mkdir /tmp/shapak12 && cd /tmp/shapak12 && cp ~/data.txt . && ls
   ```

4. setelah itu, kita pakai command

   ```bash
   xxd -r data.txt > cihuy
   ```

   untuk me-reverse ke file biner bernama cihuy . Lalu kita ls

5. karena tadi diketahui di awal bahwa file ini file gzip. kita pakai command mv untuk ubah ekstensi nya

   ```bash
   mv cihuy cihuy.gz
   ```

   lalu kita extract pakai gzip

   ```bash
   gzip -d cihuy.gz
   ```

   setelah itu kita ls, ada file cihuy lagi. kita pakai kan command

   ```bash
   file cihuy
   ```

   untuk cek apakah file nya masih gzip atau berubah lgi

6. ternyata berubah menjadi bzip2. kita ubah lgi ekstensi nya ke .bz2

   ```bash
   mv cihuy cihuy.bz2
   ```

   lalu extract lgi tapi pakai bzip2

   ```bash
   bzip2 -d cihuy.bz2
   ```

   lalu kita ls
   ternyata balik lgi, ada cihuy
   kita pakai kan file lgi

   ```bash
   file cihuy
   ```

   ternyata balik lgi ke gzip
   kita ulang cara 5

7. kita ubah ekstensinya ke .gz

   ```bash
   mv cihuy cihuy.gz
   ```

   lalu kita extract pakai gzip

   ```bash
   gzip -d cihuy.gz
   ```

   setelah itu kita ls, ada file cihuy lagi. kita pakai kan command

   ```bash
   file cihuy
   ```

   untuk cek apakah file nya masih gzip atau berubah lgi

8. ternyata sudah ganti. cihuy sekarang merupakan file POSIX tar
   kita extract tpi dengan command yang sendikit berbeda

   ```bash
   tar xf cihuy
   ```

   lalu kita ls, ternyata ada file data5.bin
   kita pakaikan command file untuk cek file data5.bin ini file apa

   ```bash
   file data5.bin
   ```

   ternyata, masih sama, yaitu POSIX tar archive
   kita pakai command

   ```bash
   tar xf data5.bin
   ```

   lalu kita ls

9. muncul data6.bin kita pakai command file lgi

   ```bash
   file data6.bin
   ```

   dia merupakan data bzip2 , kita ubah ekstensi nya ke .bz2

   ```bash
   mv data6.bin data6.bz2
   ```

   lalu kita extract

   ```bash
   bzip2 -d data6.bz2
   ```

   lalu ls, kita dapat file data6. lalu kita

   ```bash
   file data6
   ```

   ternyata file POSIX tar archive, kita pakai command

   ```bash
   tar xf data6
   ```

   lalu kita ls, dapat data8.bin, langsung cek

   ```bash
   file data8.bin
   ```

   dia file gzip. kita ubah lgi

   ```bash
   mv data8.bin data8.gz
   ```

   lalu kita extract

   ```bash
   gzip -d data8.gz
   ```

   lalu kita ls, dapat file bernama data8. kita cek

   ```bash
   file data8
   ```

   dia merupakan ASCII Text
   lalu kita

   ```bash
   cat data8
   ```

10. Password ditemukan

## Yang kupelajari

Aku jadi tau cara reverse dari hex ke binary, dan aku belajar sabar disini 🗿🙏
