# Bandit Level 11

## Tujuan

Password untuk level berikutnya disimpan di file `data.txt`, yang isinya teks yang sudah dirotasi 13 posisi (ROT13).

## Langkah

1. Konsep dari soal ini, semua huruf dipindah / dirotasi Ke huruf ke 13 . Maksud dari soalnya seperti ini. A dipindah ke huruf ke 13 . yaitu N, begitu juga dengan B, yaitu O. Dan seterusnya. Jika di visualisasikan akan seperti ini :

   ```text
   Awal    : A B C D ... M N O P ... Z
   Rotasi : N O P Q ... Z A B C ... M
   ```

   Maka , kita gunakan 2 command yang dihubungkan dengan pipe. yaitu cat dan tr, cat untuk membaca semua isi file data.txt dan tr itu adalah translate. maksudnya, untuk mengganti karakter satu-satu dari set asal ke set tujuan berdasarkan posisi, seperti contoh dua baris diatas.

2. lalu kita susun full command seperti ini :

   ```bash
   cat data.txt | tr "A-Za-z" "N-ZA-Mn-za-m"
   ```

   Catatan :
   - command tr memiliki format pemakaian seperti ini :
     tr "set awal" "set tujuan"

   > Kenapa harus A-Za-z ?
   >
   > Maksud dari bagian ini adalah kita set huruf awal - akhir itu a sampai z dan kita ambil / set a sampai z ini dari yang kecil dan yang besar

   > Kenapa harus "N-ZA-Mn-za-m" ?
   >
   > Maksud dari bagian ini adalah kita set huruf tujuan yang dirotasi / dipindah. Kenapa harus dipisah N-Z dan A-M? kenapa nggak langsung N-M? Karena command tr tidak paham konsep muter/berputar seperti apa yang dipikirkan manusia. Command tr hanya paham jika setelah huruf Z adalah jalan buntu. Maka kita buatkan jalur lagi, Setelah Z itu A-M untuk meneruskan sisa nya yang belum ter set. Dan juga kita ambil semua huruf besar dan kecilnya

3. Password ditemukan

## Yang kupelajari

Aku jadi tahu bagaimana penggunaan tr!
