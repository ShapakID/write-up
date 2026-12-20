# Bandit Level 13

## Tujuan

Password untuk level berikutnya disimpan di `/etc/bandit_pass/bandit14`, dan hanya bisa dibaca oleh user `bandit14`. Untuk level ini, kamu nggak dapat password berikutnya, tapi dapat private SSH key yang bisa dipakai untuk login ke level berikutnya.

## Langkah

1. kita cek pakai ls,  ada HINT dan ada sshkey.private disitu. kita cek HINT dulu

   ```bash
   cat HINT
   ```

   disini tertulis kalau kita nggak bisa login ke level berikutnya di terminal bandit. berarti kita harus login diluar terminal bandit. dan kita diberikan sshkey.private. ini adalah kunci masuk ke level 14.

2. karena nggak bisa login di terminal bandit langsung, kita pakai

   ```bash
   exit
   ```

   untuk keluar dari terminal bandit. lalu kita pakai scp (secure copy) ke device kita untuk menyalin sshkey.private yang ada di level 13 tadi. dengan cara

   ```bash
   scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .
   ```

   lalu, masukkan password bandit13 yang sudah kita masukkan sebelumnya

3. Setelah tercopy, masih di terminal device kita (bukan di bandit). Kita lakukan ssh tapi dengan command yang sedikit berbeda

   ```bash
   ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
   ```

   ini akan langsung masuk ke bandit14 tanpa perlu masuk password

4. setelah masuk ke bandit14. kita langsung baca isi file  /etc/bandit_pass/bandit14  yang diberi tahu olleh soal

   ```bash
   cat  /etc/bandit_pass/bandit14
   ```

5. password ditemukan

## Yang kupelajari

1. aku jadi tau penggunaan scp
2. ternyata ssh bisa langsung masuk tanpa perlu pakai password, dengan ssh.privatekey!
