# Magic Bytes

## Tujuan

Berekstensi sesuatu, tapi isinya jelas bukan teks. Header file mengungkap jenis aslinya.

## Langkah

1. kita download report.txt lalu kita cek file tersebut

   ```bash
   file report.txt
   ```

   ```text
   report.txt: PNG image data, 900 x 200, 8-bit/color RGB, non-interlaced
   ```

2. disini terlihat bahwa dia merupakan file png. kita ubah ekstensi nya agar berubah jadi file png

   ```bash
   mv report.txt report.png
   ```

3. kita cek isi file nya, ternyata ada teks disitu, kita bisa pakai tools yang ada di google untuk OCR, upload dan proses OCR nya
4. kita ambil teks acak tersebut yang merupakan base32. Kita langsung sama decode

   ```bash
   echo "base32nyadisini" | base32 -d
   ```

5. flag ditemukan

## Yang kupelajari

Cara mengetahui base64 dan base32 itu dari alfabetnya
- jika base64 itu ada huruf besar dan kecil, angka 0-9, plus + dan /, sering diakhiri =.
- jika base32 hanya huruf kapital dan angka 2-7 saja. tidak ada 0, 1, 8, 9
