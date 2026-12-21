# Bandit Level 18

## Tujuan

Password untuk level berikutnya disimpan di file `readme` di home directory. Tapi seseorang mengubah `.bashrc` supaya kamu logout begitu login pakai SSH.

## Langkah

1. karena pada saat login lgsg keluar sendiri. maka aku menambahkan cat readme didalamnya. Kenapa tau file nya readme? ya karena sudah diberitahu soal. Full command :

   ```bash
   ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
   ```

2. password ditemukan

## Yang kupelajari

jika kita hanya melakukan login ssh biasa. maka langsung keluar dan kita tidak akan dapat menemukan passwordnya jika hanya pakai command ini saja.

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220
```

perlu tambahan cat readme di belakangnya agar pada saat login. itu langsung membaca readme nya sebelum kita benar2 keluar dari ssh bandit
