# Satış ve randevular

## /tanisma

```text
Merhaba {input:Ad},
[Şirket] ile ilgilendiğiniz için teşekkürler. Kısa bir görüşmede nasıl çalıştığını size memnuniyetle gösteririm.
Sizin için hangisi uygun: {date+2:EEEE} mi, {date+3:EEEE} mi?
```

## /teklif

```text
Merhaba {input:Ad},
istediğiniz teklif ektedir.
Hizmet: {input:Hizmet}
Fiyat: {input:Fiyat}
Teklifin geçerlilik tarihi: {date+14:dd.MM.yyyy}
```

## /takip

```text
Merhaba {input:Ad},
{input:Teklif tarihi} tarihli teklifimizi inceleme fırsatınız oldu mu? Aklınıza takılan bir soru varsa memnuniyetle yanıtlarım.
```

## /randevu

```text
Merhaba {input:Ad},
randevumuzu teyit ederim:
Tarih: {input:Tarih}
Saat: {input:Saat}
Yer veya bağlantı: {input:Yer veya bağlantı}
```

## /erteleme

```text
Merhaba {input:Ad},
maalesef görüşmemizi ertelemem gerekiyor. {input:Yeni tarih ve saat} sizin için uygun olur mu?
```

## /ozet

```text
Merhaba {input:Ad},
bugünkü görüşme için teşekkür ederim. Kararlaştırdıklarımızın kısa özeti:
{cursor}
```

## /hatirlatma

```text
Merhaba {input:Ad},
yarınki görüşmemizi hatırlatmak isterim: {date+1:dd.MM EEEE}, saat {input:Saat}. Bir aksilik olursa lütfen bana haber verin.
```

## /siparis

```text
Merhaba {input:Ad},
siparişiniz için teşekkür ederiz (No: {input:Sipariş numarası}). Her şey gönderime hazır olduğunda size haber vereceğiz.
```

## /imza

```text
Saygılarımla,
[Adınız Soyadınız]
[Şirket]
Tel: [Telefon]
```

---
https://pineshortcut.com/tr/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
