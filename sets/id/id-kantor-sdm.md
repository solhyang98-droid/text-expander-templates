# Kantor dan SDM

## /selamatdatang

```text
Halo {input:Nama},
selamat bergabung di tim! Hari pertama Anda: {input:Tanggal mulai}.
Mohon datang ke resepsionis pukul {input:Jam} dan membawa KTP serta nomor rekening bank Anda.
```

## /wawancara

```text
Halo Bapak/Ibu {input:Nama},
terima kasih atas lamaran Anda untuk posisi {input:Posisi}. Kami mengundang Anda untuk wawancara:
{input:Tanggal dan jam} ({menu:Format=di kantor kami;melalui video call})
Mohon konfirmasi kesediaan Anda.
```

## /cuti

```text
Halo {input:Nama},
pengajuan cuti Anda ({input:Mulai} – {input:Selesai}) {menu:Status=disetujui;mohon maaf belum dapat disetujui karena beban kerja}.
```

## /diluarkantor

```text
Terima kasih atas email Anda. Saya sedang tidak di kantor sampai {input:Tanggal kembali} dan tidak dapat membuka email.
Untuk hal mendesak, silakan hubungi: {input:Pengganti}
```

## /notulen

```text
Notulen rapat – {date:dd/MM/yyyy}
- Peserta: {input:Peserta}
- Keputusan: {textarea:Keputusan}
- Tugas: {textarea:Tugas dan penanggung jawab}
```

## /slipgaji

```text
Slip gaji periode {date:MM/yyyy} sudah tersedia di portal karyawan. Jika ada ketidaksesuaian, mohon laporkan ke bagian SDM paling lambat {input:Batas waktu}.
```

## /penolakan

```text
Halo Bapak/Ibu {input:Nama},
terima kasih atas minat dan waktu Anda untuk posisi {input:Posisi}.
Setelah pertimbangan yang matang, kami memutuskan untuk melanjutkan dengan kandidat lain. Semoga sukses dalam karier Anda.
```

## /pelatihan

```text
Halo semua,
Pelatihan: {input:Topik}
Tanggal dan jam: {input:Tanggal dan jam}
Tempat: {input:Ruang atau tautan}
Batas pendaftaran: {date+3:dd/MM/yyyy}
```

## /tenggat

```text
Sekadar mengingatkan: batas waktu untuk {input:Topik} adalah {input:Batas waktu}. Jika sudah selesai, mohon abaikan pesan ini.
```

---
https://pineshortcut.com/id/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
