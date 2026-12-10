# Layanan pelanggan

## /halo

```text
Halo Bapak/Ibu {input:Nama},
terima kasih telah menghubungi [Nama Perusahaan]. Pertanyaan Anda sedang kami proses dan akan segera kami balas.
```

## /kirim

```text
Halo Bapak/Ibu {input:Nama},
pesanan Anda sudah kami kirim hari ini.
Jasa pengiriman: {input:Jasa pengiriman}
Nomor resi: {input:Nomor resi}
```

## /terlambat

```text
Halo Bapak/Ibu {input:Nama},
mohon maaf, pengiriman pesanan Anda mengalami keterlambatan.
Alasan: {menu:Alasan=stok dari pemasok terlambat;pesanan sedang banyak;waktu produksi lebih lama}
Perkiraan tanggal pengiriman: {date+3:EEEE, dd/MM/yyyy}. Nomor resi akan kami kirimkan begitu paket dikirim.
```

## /refund

```text
Pengembalian dana Anda sudah kami proses.
Nomor pesanan: {input:Nomor pesanan}
Dana akan dikembalikan ke metode pembayaran Anda dalam {menu:Lama=1-2;3-5;5-10} hari kerja.
```

## /data

```text
Agar kami bisa segera membantu, mohon kirimkan:
1) nomor pesanan atau alamat email akun Anda
2) apa yang Anda harapkan dan apa yang terjadi
3) tangkapan layar, jika ada
```

## /retur

```text
Permintaan retur Anda sudah kami terima.
Nomor pesanan: {input:Nomor pesanan}
Alasan: {menu:Alasan=ukuran tidak sesuai;warna tidak sesuai;barang rusak;barang salah kirim}
Silakan kirim foto barangnya, lalu kami akan menginformasikan cara pengembaliannya.
```

## /stokhabis

```text
Produk yang Anda tanyakan ({input:Produk}) saat ini sedang kosong. Mohon maaf atas ketidaknyamanannya.
Kami akan segera mengabari Anda begitu stok tersedia lagi.
```

## /terimakasih

```text
Halo Bapak/Ibu {input:Nama},
terima kasih banyak atas ulasan Anda! Masukan Anda sangat berarti bagi kami.
```

## /tutup

```text
Layanan pelanggan kami sedang tutup.
Semua pesan kami balas sesuai urutan dan kami akan menghubungi Anda {menu:Balasan=besok pagi;pada hari kerja berikutnya}.
```

---
https://pineshortcut.com/id/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
