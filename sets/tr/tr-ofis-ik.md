# Ofis ve insan kaynakları

## /hosgeldiniz

```text
Merhaba {input:Ad},
ekibe hoş geldiniz! İlk iş gününüz: {input:Başlangıç tarihi}.
Saat {input:Saat} gibi resepsiyona gelmenizi rica ederiz; kimlik kartınızı ve IBAN bilginizi yanınızda getirin lütfen.
```

## /mulakat

```text
Merhaba {input:Ad},
{input:Pozisyon} pozisyonu için yaptığınız başvuru için teşekkür ederiz. Sizi bir görüşmeye davet etmek isteriz:
{input:Tarih ve saat} ({menu:Şekil=ofisimizde;görüntülü görüşmeyle})
Uygunluğunuzu kısaca teyit edebilir misiniz?
```

## /izin

```text
Merhaba {input:Ad},
izin talebiniz ({input:Başlangıç} – {input:Bitiş}) {menu:Durum=onaylandı;iş yoğunluğu nedeniyle maalesef onaylanmadı}.
```

## /ofisdisi

```text
Mesajınız için teşekkürler. Dönüş tarihim {input:Dönüş tarihi}, o zamana kadar ofis dışındayım ve e-postalarıma erişimim yok.
Acil konular için iletişim: {input:Yerime bakan kişi}
```

## /toplanti

```text
Toplantı notu – {date:dd.MM.yyyy}
- Katılımcılar: {input:Katılımcılar}
- Kararlar: {textarea:Kararlar}
- Görevler: {textarea:Görevler ve sorumlular}
```

## /bordro

```text
{date:MM.yyyy} dönemine ait bordronuz çalışan portalında. Bir tutarsızlık görürseniz lütfen İK birimine bildirin (son tarih: {input:Son tarih}).
```

## /olumsuz

```text
Merhaba {input:Ad},
{input:Pozisyon} pozisyonuna gösterdiğiniz ilgi ve ayırdığınız zaman için teşekkür ederiz.
Detaylı bir değerlendirmenin ardından başka bir adayla ilerlemeye karar verdik. Kariyerinizde başarılar dileriz.
```

## /egitim

```text
Herkese merhaba,
Eğitim: {input:Konu}
Tarih ve saat: {input:Tarih ve saat}
Yer: {input:Salon veya bağlantı}
Son kayıt tarihi: {date+3:dd.MM.yyyy}
```

## /sontarih

```text
Kısa bir hatırlatma: {input:Konu} için son tarih {input:Son tarih}. İşlemi tamamladıysanız bu mesajı dikkate almayın.
```

---
https://pineshortcut.com/tr/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
