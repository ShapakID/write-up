# Redaksi

## Tujuan

ADRIEL JOURNAL baru pindah ke CMS baru. Empat artikel di beranda terlihat beres, tetapi migrasi yang dikerjakan sambil jalan menyisakan pintu yang lupa dikunci. Tim editorial masih bisa meninjau naskah dari luar, dan tidak ada yang memeriksa lagi siapa saja yang bisa ikut meninjau. Naskah yang dicari belum pernah terbit dan tidak ada di beranda.

## Langkah

1. Kita langsung cek robots.txt karena untuk cek apa yang disembunyikan author dari mesin pencari.

   ```text
   https://chall-redaksi.meta4sec.com/robots.txt
   ```

2. Lalu di situ kita tahu bahwa website ini CMS-nya WordPress. Kita coba buka wp-json untuk mencari tahu route API-nya.

   ```text
   https://chall-redaksi.meta4sec.com/wp-json
   ```

3. Perhatikan di namespaces:

   ```json
   "namespaces": [
       "oembed/1.0",
       "adriel-arsip/v1",
       "wp/v2",
       "wp-site-health/v1",
       "wp-block-editor/v1",
       "wp-abilities/v1"
     ]
   ```

   Ada adriel-arsip. Kita coba find pakai Ctrl+F mencari tahu lebih lengkap si rute API-nya.

4. Kita menemukan rute yang menarik, yang akan membawa kita ke link ini. Kita coba buka.

   ```text
   https://chall-redaksi.meta4sec.com/wp-json/adriel-arsip/v1/naskah
   ```

5. Flag ditemukan.

## Yang kupelajari

Salah satu untuk mencari vuln di website yaitu kita lihat robots.txt. Ingat, tidak selalu robots.txt merupakan celah keamanan, tapi hanya sebagian. Pentester yang baik wajib melakukan recon bertahap.
