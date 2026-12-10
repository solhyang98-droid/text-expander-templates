# Serbest çalışan ve ajans

## /teklif

```text
Merhaba {input:Ad},
talebiniz için teşekkürler. {input:Proje} için iş kapsamını, takvimi ve maliyetleri içeren teklifim ektedir.
Onaylarsanız {date+7:dd.MM.yyyy} tarihinde başlayabilirim.
```

## /fatura

```text
Merhaba {input:Ad},
faturanız ektedir.
Fatura numarası: {input:Fatura numarası}
Tutar: {input:Tutar}
Son ödeme tarihi: {date+14:dd.MM.yyyy}. Banka bilgileri faturada yer alıyor.
```

## /odeme

```text
Merhaba {input:Ad},
son ödeme tarihi {input:Son ödeme tarihi} olan {input:Fatura numarası} numaralı faturanın ödemesi henüz görünmüyor.
Önümüzdeki birkaç gün içinde ödemeyi yapabilirseniz çok sevinirim. Ödemeyi zaten yaptıysanız lütfen bu mesajı dikkate almayın.
```

## /teslim

```text
Merhaba {input:Ad},
{input:Proje} çalışmaları hazır:
{input:Bağlantı}
Teklife {menu:Revizyon=bir revizyon;iki revizyon} dahil. Görüşlerinizi bekliyorum.
```

## /durum

```text
Merhaba {input:Ad},
{input:Proje} hakkında kısa bir güncelleme:
- Tamamlanan: {textarea:Tamamlanan}
- Sonraki adım: {input:Sonraki adım}
Teslim tarihi ({input:Teslim tarihi}) için plana uygun ilerliyoruz.
```

## /brief

```text
Size uygun bir teklif hazırlayabilmem için şunlara ihtiyacım var:
1) Tam olarak neye ve ne amaçla ihtiyacınız olduğu
2) İstediğiniz teslim tarihi
3) Yaklaşık bütçeniz
4) Beğendiğiniz birkaç örnek
```

## /ekis

```text
Bu istek kararlaştırdığımız kapsamın dışında. Memnuniyetle yapabilirim; ek ücret {input:Tutar} olur ve teslim {input:Gün sayısı} gün kayar. Sizin için uygun mu?
```

## /ofisdisi

```text
Mesajınız için teşekkürler. Dönüş tarihim {input:Dönüş tarihi}, o zamana kadar ofis dışındayım. Döndüğümde size yanıt vereceğim.
Acil durumlarda beni [Telefon] numarasından arayabilirsiniz.
```

## /tesekkur

```text
Merhaba {input:Ad},
{input:Proje} sürecindeki güzel iş birliği için teşekkür ederim! Memnun kaldıysanız beni başkalarına önermeniz beni çok mutlu eder.
```

---
https://pineshortcut.com/tr/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
