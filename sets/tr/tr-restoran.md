# Restoran ve kafe

## /rezervasyon

```text
Merhaba {input:Ad},
rezervasyonunuz onaylandı:
Tarih: {input:Tarih}
Saat: {input:Saat}
Kişi sayısı: {input:Kişi sayısı}
Sizi ağırlamaktan mutluluk duyacağız!
```

## /hatirlatma

```text
Merhaba {input:Ad},
yarınki rezervasyonunuzu hatırlatırız: {date+1:dd.MM EEEE}, saat {input:Saat}.
Gelemeyecekseniz lütfen haber verin, böylece masayı başka misafirlerimize açabiliriz.
```

## /saatler

```text
Çalışma saatlerimiz:
Pazartesi–Cuma: {input:Hafta içi saatler}
Cumartesi ve Pazar: {input:Hafta sonu saatler}
Kapalı olduğumuz gün: {input:Kapalı gün}
```

## /dolu

```text
Merhaba {input:Ad},
maalesef o saat için yerimiz dolu.
Size saat {input:Başka bir saat} için masa ayırabilir ya da sizi bekleme listesine alabiliriz. Hangisini tercih edersiniz?
```

## /alerjen

```text
Elbette! Masadaki alerji veya gıda intoleranslarını bize bildirmeniz yeterli.
Ekibimiz size uygun yemekleri memnuniyetle önerir.
```

## /grup

```text
Kalabalık gruplar için sabit menü sunuyoruz (en az {input:Kişi sayısı} kişi).
Seçenekleri fiyatlarıyla birlikte gönderiyorum. Lütfen en az {menu:Süre=48 saat;bir hafta} önceden rezervasyon yapın.
```

## /gelal

```text
Merhaba {input:Ad},
siparişiniz için teşekkürler! Yaklaşık {menu:Dakika=20;30;45} dakika içinde teslim almaya hazır olacak.
```

## /yorum

```text
Güzel yorumunuz için çok teşekkür ederiz, {input:Ad}! Bizi tercih ettiğiniz için mutluyuz. Yine bekleriz!
```

## /kapali

```text
Tarih: {input:Tarih}
Bu tarihte {menu:Neden=yıllık izin;tadilat;özel etkinlik} nedeniyle kapalıyız.
Anlayışınız için teşekkür ederiz.
```

---
https://pineshortcut.com/tr/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
