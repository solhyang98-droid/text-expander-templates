# Kundenservice

## /hallo

```text
Guten Tag {input:Name},
vielen Dank für Ihre Nachricht an [Firma]. Ich kümmere mich darum und melde mich in Kürze bei Ihnen.
```

## /versand

```text
Guten Tag {input:Name},
Ihre Bestellung wurde heute verschickt.
Versanddienst: {input:Versanddienst}
Sendungsnummer: {input:Sendungsnummer}
```

## /verzug

```text
Guten Tag {input:Name},
leider verzögert sich Ihre Bestellung. Das tut uns sehr leid.
Grund: {menu:Grund=Lieferverzug beim Hersteller;sehr viele Bestellungen;längere Fertigungszeit}
Voraussichtlicher Versand: {date+3:EEEE, dd.MM.yyyy}. Die Sendungsnummer schicke ich Ihnen, sobald das Paket unterwegs ist.
```

## /erstattung

```text
Ihre Erstattung wurde veranlasst.
Bestellnummer: {input:Bestellnummer}
Der Betrag wird innerhalb von {menu:Dauer=1 bis 2;3 bis 5;5 bis 10} Werktagen auf Ihr ursprüngliches Zahlungsmittel zurückgebucht.
```

## /rueckfrage

```text
Damit ich Ihr Anliegen prüfen kann, benötige ich noch ein paar Angaben:
1) Bestellnummer oder E-Mail-Adresse Ihres Kontos
2) Was Sie erwartet haben und was stattdessen passiert ist
3) Einen Screenshot, falls vorhanden
```

## /retoure

```text
Ihre Retourenanfrage haben wir erhalten.
Bestellnummer: {input:Bestellnummer}
Grund: {menu:Grund=falsche Größe;falsche Farbe;Ware beschädigt;falscher Artikel geliefert}
Schicken Sie mir bitte ein Foto des Artikels, dann sende ich Ihnen das Rücksendeetikett.
```

## /ausverkauft

```text
Der gewünschte Artikel ({input:Artikel}) ist derzeit leider ausverkauft.
Sobald er wieder verfügbar ist, geben wir Ihnen Bescheid.
```

## /danke

```text
Guten Tag {input:Name},
vielen Dank für Ihre Bewertung! Ihr Feedback hilft uns sehr.
```

## /feierabend

```text
Unser Kundenservice ist heute nicht mehr erreichbar.
Wir beantworten alle Nachrichten der Reihe nach und melden uns {menu:Antwort=morgen Vormittag;am nächsten Werktag} bei Ihnen.
```

---
https://pineshortcut.com/de/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
