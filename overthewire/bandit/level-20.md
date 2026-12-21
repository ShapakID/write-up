# Bandit Level 20

## Tujuan

Di home directory ada file setuid yang terhubung ke localhost di port yang kamu tentukan sebagai argumen command line. Dia lalu membaca satu baris teks dari koneksi itu dan membandingkannya dengan password level sebelumnya, bandit20. Kalau cocok, dia kasih password level berikutnya, bandit21.

## Langkah

1. disini kita akan menggunakan nc lagi, dan portnya misal ku pakai 12345. tapi sebelum itu , kita save password ke variable pw dlu agar mudah dipanggil nanti

   ```bash
   read -s pw
   ```

2. lalu kita pakai command nc

   ```bash
   echo $pw | nc -l 12345 &
   ```

   kenapa harus pakai "&" ? agar kita masih bisa ketik command lainnya tanpa perlu takut si nc nya mati / ketahan di nc

3. lalu kita execute

   ```bash
   ./suconnect 12345
   ```

4. password ditemukan

## Yang kupelajari

cara agar menjalankan nc tanpa pakai tmux (alternatif) , dengan menggunakan &

nc -l itu listen (mendengar), bedanya nc biasa dengan listen mode, kalau mode biasa, itu user yang harus connect ke port server (kalau mode biasa , kamu sebagai clientnya). Beda dengan listen mode, disini kamu harus membuka port dan menunggu ada yang komunikasi di port server itu, disini, kamu sebagai seervernya. dan suconnect sebagai clientnya untuk membaca password dari nc mode listen tadi
