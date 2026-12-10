# Freelancer dan agensi

## /penawaran

```text
Halo Bapak/Ibu {input:Nama},
terima kasih atas permintaannya. Terlampir penawaran saya untuk {input:Proyek}, berisi lingkup pekerjaan, jadwal, dan biaya.
Jika disetujui, saya bisa mulai pada {date+7:dd/MM/yyyy}.
```

## /invoice

```text
Halo Bapak/Ibu {input:Nama},
terlampir invoice Anda.
Nomor invoice: {input:Nomor invoice}
Jumlah: {input:Jumlah}
Jatuh tempo: {date+14:dd/MM/yyyy}. Informasi rekening tercantum di invoice.
```

## /tagihan

```text
Halo Bapak/Ibu {input:Nama},
pembayaran untuk invoice nomor {input:Nomor invoice} (jatuh tempo {input:Jatuh tempo}) belum kami terima.
Mohon pembayarannya dapat dilakukan dalam beberapa hari ke depan. Jika sudah dibayar, mohon abaikan pesan ini.
```

## /hasil

```text
Halo Bapak/Ibu {input:Nama},
hasil pekerjaan untuk {input:Proyek} sudah siap:
{input:Tautan}
Penawaran sudah termasuk {menu:Revisi=satu kali revisi;dua kali revisi}. Saya tunggu masukannya.
```

## /progres

```text
Halo Bapak/Ibu {input:Nama},
berikut kabar singkat tentang {input:Proyek}:
- Sudah selesai: {textarea:Sudah selesai}
- Langkah berikutnya: {input:Langkah berikutnya}
Pekerjaan berjalan sesuai rencana untuk tenggat {input:Tenggat}.
```

## /brief

```text
Agar bisa memberi penawaran yang tepat, saya perlu tahu:
1) apa tepatnya yang dibutuhkan dan untuk apa
2) tenggat yang diinginkan
3) perkiraan anggaran
4) beberapa contoh yang Anda sukai
```

## /tambahan

```text
Permintaan ini di luar lingkup yang sudah kita sepakati. Saya bisa mengerjakannya dengan biaya tambahan {input:Jumlah}, dan tenggat bergeser {input:Jumlah hari} hari. Apakah Anda setuju?
```

## /cuti

```text
Terima kasih atas pesannya. Saya sedang tidak di kantor sampai {input:Tanggal kembali} dan akan membalas setelah kembali.
Untuk hal mendesak, silakan hubungi [Telepon].
```

## /terimakasih

```text
Halo Bapak/Ibu {input:Nama},
terima kasih atas kerja sama yang baik dalam {input:Proyek}! Jika Anda puas, saya akan sangat senang bila Anda merekomendasikan saya kepada rekan Anda.
```

---
https://pineshortcut.com/id/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
