# Restoran dan kafe

## /reservasi

```text
Halo Bapak/Ibu {input:Nama},
reservasi Anda sudah kami konfirmasi:
Tanggal: {input:Tanggal}
Jam: {input:Jam}
Jumlah tamu: {input:Jumlah tamu}
Kami tunggu kedatangan Anda!
```

## /pengingat

```text
Halo Bapak/Ibu {input:Nama},
kami ingin mengingatkan reservasi Anda besok, {date+1:EEEE, dd/MM}, pukul {input:Jam}.
Jika berhalangan hadir, mohon kabari kami agar meja bisa kami tawarkan kepada tamu lain.
```

## /jambuka

```text
Jam buka kami:
Senin–Jumat: {input:Jam hari kerja}
Sabtu dan Minggu: {input:Jam akhir pekan}
Hari libur: {input:Hari libur}
```

## /penuh

```text
Halo Bapak/Ibu {input:Nama},
mohon maaf, untuk jam tersebut kami sudah penuh.
Kami bisa menyiapkan meja pada pukul {input:Jam lain} atau memasukkan Anda ke daftar tunggu. Mana yang Anda pilih?
```

## /alergi

```text
Tentu! Cukup beri tahu kami jika ada alergi atau pantangan makanan.
Staf kami akan dengan senang hati merekomendasikan menu yang sesuai.
```

## /rombongan

```text
Untuk rombongan (minimal {input:Jumlah tamu} orang) kami menyediakan menu paket.
Berikut pilihan beserta harganya. Mohon lakukan reservasi paling lambat {menu:Waktu=48 jam;satu minggu} sebelumnya.
```

## /ambil

```text
Halo Bapak/Ibu {input:Nama},
terima kasih atas pesanan Anda! Pesanan bisa diambil dalam sekitar {menu:Menit=20;30;45} menit.
```

## /ulasan

```text
Terima kasih banyak atas ulasannya, {input:Nama}! Kami senang Anda menikmati kunjungan Anda. Sampai jumpa lagi!
```

## /libur

```text
Tanggal: {input:Tanggal}
Pada tanggal tersebut kami tutup karena {menu:Alasan=libur;renovasi;acara privat}.
Terima kasih atas pengertiannya.
```

---
https://pineshortcut.com/id/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
