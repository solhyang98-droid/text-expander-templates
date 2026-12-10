# Müşteri hizmetleri

## /merhaba

```text
Merhaba {input:Ad},
[Şirket] ile iletişime geçtiğiniz için teşekkür ederiz. Talebinizle hemen ilgileniyoruz, en kısa sürede size dönüş yapacağız.
```

## /kargo

```text
Merhaba {input:Ad},
siparişiniz bugün kargoya verildi.
Kargo firması: {input:Kargo firması}
Takip numarası: {input:Takip numarası}
```

## /gecikme

```text
Merhaba {input:Ad},
maalesef siparişiniz gecikecek, bunun için özür dileriz.
Neden: {menu:Neden=tedarikçiden kaynaklı gecikme;yoğun sipariş;üretim süresinin uzaması}
Tahmini kargo tarihi: {date+3:dd.MM.yyyy EEEE}. Paket yola çıkar çıkmaz takip numarasını size ileteceğiz.
```

## /paraiadesi

```text
Para iadeniz başlatıldı.
Sipariş numarası: {input:Sipariş numarası}
Tutar {menu:Süre=1-2;3-5;5-10} iş günü içinde ödemeyi yaptığınız yönteme geri yatırılacak.
```

## /bilgi

```text
Talebinizi inceleyebilmemiz için birkaç bilgiye ihtiyacımız var:
1) Sipariş numarası veya hesabınızdaki e-posta adresi
2) Ne beklediğiniz ve bunun yerine ne olduğu
3) Varsa bir ekran görüntüsü
```

## /iade

```text
İade talebinizi aldık.
Sipariş numarası: {input:Sipariş numarası}
Neden: {menu:Neden=yanlış beden;yanlış renk;hasarlı ürün;farklı ürün geldi}
Ürünün bir fotoğrafını gönderirseniz iade kargo kodunu size iletelim.
```

## /stokyok

```text
İstediğiniz ürün ({input:Ürün}) şu anda stokta yok.
Tekrar stoğa girdiğinde size haber vereceğiz.
```

## /tesekkur

```text
Merhaba {input:Ad},
değerlendirmeniz için çok teşekkür ederiz! Görüşleriniz bizim için çok değerli.
```

## /mesaidisi

```text
Müşteri hizmetlerimiz şu anda kapalı.
Tüm mesajları sırayla yanıtlıyoruz; size {menu:Yanıt=yarın sabah;bir sonraki iş günü} dönüş yapacağız.
```

---
https://pineshortcut.com/tr/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
