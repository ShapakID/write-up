# BrokenHeader

## Tujuan

File gambar yang header-nya rusak. Perbaiki magic bytes-nya supaya bisa dibuka.

## Langkah

1. kita download dulu filenya dan kita cek file nya

   ```bash
   file corrupted.png
   ```

   ```text
   Error                           : File format error
   ```

2. disini error. kita coba untuk lihat hex byte per byte.

   ```bash
   xxd corrupted.png | head -n 2
   ```

   ```text
   00000000: 0000 0000 0d0a 1a0a 0000 000d 4948 4452  ............IHDR
   00000010: 0000 0326 0000 031f 0802 0000 00ac 2054  ...&.......... T
   ```

3. disini harusnya di di offset 0 (00000000) harusnya ada magic byte nya. tapi di sini malah 0000 0000. maka kita akan ubah bagian ini dengan cara

   ```bash
   ( printf '\x89\x50\x4e\x47'; tail -c +5 corrupted.png ) > bener.png
   ```

4. lalu kita coba ambil flag nya

   ```bash
   tesseract bener.png stdout
   ```

5. flag ditemukan

## Yang kupelajari

penggunaan printf dapat digunakan untuk mengubah magic byte file . dengan

```bash
( printf '\x89\x50\x4e\x47'; tail -c +5 corrupted.png ) > bener.png
```
