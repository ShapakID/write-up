# AgentSmith

## Tujuan

Server web REDLIMIT dipindai oleh seseorang. Admin curiga penyerang meninggalkan pesan di salah satu request. Periksa log akses berikut dan temukan pesannya!

## Langkah

1. kita download access.log
2. kita cek si file nya ini bentuk apa

   ```bash
   file access.log
   ```

   dia berupa ASCII text
3. sebelum cek isinya, kita lihat . file nya ini ada berapa line

   ```bash
   wc -l access.log
   ```

   ada 3000 line
4. kita coba pakai head untuk cek isi nya

   ```bash
   head -n 5 access.log
   ```

   ```text
   182.52.114.230 - - [20/Sep/2026:00:00:21 +0700] "GET /api/v1/status HTTP/1.1" 404 27765 "-" "python-requests/2.31.0"
   182.251.225.62 - - [20/Sep/2026:00:00:58 +0700] "GET / HTTP/1.1" 404 7457 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/128.0.0.0 Safari/537.36"
   ```

5. Dari head ini, terlihat formatnya yaitu IP, waktu, request, status, User-agent. Nah karena judul soalnya AgentSmith, jadi yang dicurigai adalah bagian User-Agent ini. Lalu kita ambil semua user agent menggunakan cut, lalu kita hitung pakai sort + uniq -c

   ```bash
   cut access.log -d'"' -f6 | sort | uniq -c
   ```

6. Hasil nya yang normal nya ada 400 an , sedangkan ada satu yang acak, kemungkinan adalah base64 . lalu kita coba decode

   ```bash
   echo "1niMiS4LNyaB4sE64" | base64 -d
   ```

7. flag ditemukan

## Yang kupelajari

1. cara penggunaan di cut. -d ini delimiter, maksudnya pemisalnya, '"' itu mengambil " untuk yang dipisah nya. lalu -f ini field , maksudnya potongan keberapa yang diambil
2. penggunaan uniq -c ini bertujuan untuk melihat berapa kali useragent nya keluar.
