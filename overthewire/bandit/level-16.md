# Bandit Level 16

## Tujuan

Password untuk level berikutnya bisa didapat dengan mengirim password level ini ke port di localhost antara 31000 sampai 32000. Cari dulu port mana yang terbuka, lalu cari mana yang memakai SSL dan mana yang tidak. Cuma satu server yang akan memberi password berikutnya, yang lain cuma mengembalikan apa pun yang kamu kirim.

## Langkah

1. masih sama dengan level sebelumnya, tapi disini port nya antara 31000 - 32000. Nggak mungkin kita cek satu per satu. Maka kita pakai nmap!

   ```bash
   nmap -p 31000-32000 localhost
   ```

   dan dapat 5 port

   ```text
   PORT      STATE SERVICE
   31046/tcp open  unknown
   31518/tcp open  unknown
   31691/tcp open  unknown
   31790/tcp open  unknown
   31960/tcp open  unknown
   ```

2. dari sini, kita bisa coba manual / cek satu persatu

   ```bash
   openssl s_client -connect localhost:port
   ```

   tapi karena aku pengen full otomatis, maka aku pakai cmd for loop

3. Di for loop ini aku akan input otomatis si password ini. Kita akan simpan ke variable pw yang nanti akan di panggil ke for loop commandnya

   ```bash
   read -s pw
   ```

   setelah itu, masukkan password bandit16

4. kita masukkan command seperti ini

   ```bash
   for p in 31046 31518 31691 31790 31960; do echo "== $p =="; echo $pw | openssl s_client -connect localhost:$p -quiet 2>/dev/null; done
   ```

   Penjelasan :
   setiap port yang kita temukan tdi, kita lakukan perulangan  untuk melakukan openssl dan memasukkan password yg tdi disimpan di variable pw. -quiet ini akan membuat terminal bersih dan 2>/dev/null akan membuang output yang error jdi tampilannya akan bersih lgi.
   Dan ternyata output nya menghasilkan seperti ini

   ```text
   == 31046 ==
   == 31518 ==
   Ini nanti password bandit16 🗿🙏
   == 31691 ==
   == 31790 ==
   Correct!
   -----BEGIN OPENSSH PRIVATE KEY-----
   ```

   kita mendapatkan openssh private key di 31790

5. lalu kita simpan output nya openssl port 31790 ke dalam file agar bisa dipakai untuk login ke bandit17

   ```bash
   echo $pw | openssl s_client -connect localhost:31790 -quiet > /tmp/inikey 2>/dev/null && cd /tmp/
   ```

   catatan : kenapa harus ke /tmp/ ?? karena bandit cuma bisa read only, kalau mau otak atik, harus ke /tmp/

6. kalau kita head si key nya, masih ada tulisan nya Correct! nyempil di situ

   ```bash
   head inikey
   ```

   ```text
   Correct!
   ```

   maka , kita akan buang si correct ini dan membuat file baru

   ```bash
   tail -n +2 inikey > keybaru
   ```

   penjelasan :
   kalau kita pakai command ini

   ```bash
   cat -n inikey | head
   ```

   ```text
        1  Correct!
        2  -----BEGIN OPENSSH PRIVATE KEY-----
   ```

   disini terlihat bahwa -----BEGIN OPENSSH PRIVATE KEY----- berada di line 2. kita tidak butuh line 1, jdi +2 di tail -n +2 ini adalah memulai line baru di line ke 2. otomatis si line 1 yang ada Correct! akan hilang di file baru bernama keybaru

7. setelah itu, kita lakukan scp seperti bandit13 sebelumnya

   ```bash
   scp -P 2220 bandit16@bandit.labs.overthewire.org:/tmp/keybaru .
   ```

8. lalu login pakai keybaru tadi

   ```bash
   ssh -i keybaru bandit17@bandit.labs.overthewire.org -p 2220
   ```

9. kita ambil password bandit17 / level 17 di /etc/bandit_pass/bandit17

   ```bash
   cat /etc/bandit_pass/bandit17
   ```

10. password ditemukan

## Yang kupelajari

1. aku jadi bisa belajar untuk membuat for loop cmd di linux
2. ternyata bisa membuat variable sementara dengan read -s namavariable
