# Penjualan dan janji temu

## /perkenalan

```text
Halo Bapak/Ibu {input:Nama},
terima kasih atas minat Anda pada [Nama Perusahaan]. Dengan senang hati saya tunjukkan cara kerjanya dalam panggilan singkat.
Mana yang lebih cocok: {date+2:EEEE, dd/MM} atau {date+3:EEEE, dd/MM}?
```

## /penawaran

```text
Halo Bapak/Ibu {input:Nama},
terlampir penawaran yang Anda minta.
Layanan: {input:Layanan}
Harga: {input:Harga}
Penawaran berlaku hingga {date+14:dd/MM/yyyy}.
```

## /tindaklanjut

```text
Halo Bapak/Ibu {input:Nama},
apakah Anda sudah sempat melihat penawaran kami tertanggal {input:Tanggal penawaran}? Jika ada pertanyaan, dengan senang hati saya bantu.
```

## /janji

```text
Halo Bapak/Ibu {input:Nama},
saya konfirmasi jadwal pertemuan kita:
Tanggal: {input:Tanggal}
Jam: {input:Jam}
Tempat atau tautan: {input:Tempat atau tautan}
```

## /jadwalulang

```text
Halo Bapak/Ibu {input:Nama},
mohon maaf, saya perlu menjadwalkan ulang pertemuan kita. Apakah {input:Tanggal dan jam baru} cocok untuk Anda?
```

## /ringkasan

```text
Halo Bapak/Ibu {input:Nama},
terima kasih atas pertemuan hari ini. Berikut ringkasan singkat hal yang kita sepakati:
{cursor}
```

## /pengingat

```text
Halo Bapak/Ibu {input:Nama},
sekadar mengingatkan pertemuan kita besok, {date+1:EEEE, dd/MM}, pukul {input:Jam}. Jika ada perubahan, mohon kabari saya.
```

## /pesanan

```text
Halo Bapak/Ibu {input:Nama},
terima kasih atas pesanan Anda (No. {input:Nomor pesanan}). Kami akan mengabari Anda begitu semuanya siap dikirim.
```

## /tandatangan

```text
Salam hormat,
[Nama Anda]
[Nama Perusahaan]
Telp: [Telepon]
```

---
https://pineshortcut.com/id/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
