# Restaurant und Café

## /reservierung

```text
Guten Tag {input:Name},
Ihre Reservierung ist bestätigt:
Datum: {input:Datum}
Uhrzeit: {input:Uhrzeit} Uhr
Personen: {input:Personenzahl}
Wir freuen uns auf Ihren Besuch!
```

## /erinnerung

```text
Guten Tag {input:Name},
wir erinnern Sie an Ihre Reservierung morgen, {date+1:EEEE, dd.MM.}, um {input:Uhrzeit} Uhr.
Falls Sie verhindert sind, sagen Sie bitte kurz ab, damit wir den Tisch vergeben können.
```

## /oeffnungszeiten

```text
Unsere Öffnungszeiten:
Montag bis Freitag: {input:Zeiten unter der Woche}
Samstag und Sonntag: {input:Zeiten am Wochenende}
Ruhetag: {input:Ruhetag}
```

## /ausgebucht

```text
Guten Tag {input:Name},
zu dieser Uhrzeit sind wir leider schon ausgebucht.
Wir könnten Ihnen einen Tisch um {input:andere Uhrzeit} Uhr anbieten oder Sie auf die Warteliste setzen. Was ist Ihnen lieber?
```

## /allergene

```text
Selbstverständlich! Teilen Sie uns bitte mit, welche Allergien oder Unverträglichkeiten es am Tisch gibt.
Unser Team sagt Ihnen gern, welche Gerichte geeignet sind.
```

## /gruppe

```text
Für Gruppen ab {input:Personenzahl} Personen bieten wir ein festes Menü an.
Ich schicke Ihnen die Auswahl mit Preisen. Bitte reservieren Sie mindestens {menu:Vorlauf=48 Stunden;eine Woche} im Voraus.
```

## /abholung

```text
Guten Tag {input:Name},
vielen Dank für Ihre Bestellung! Sie ist in etwa {menu:Minuten=20;30;45} Minuten abholbereit.
```

## /bewertung

```text
Herzlichen Dank für Ihre Bewertung, {input:Name}! Es freut uns sehr, dass es Ihnen bei uns gefallen hat. Bis bald!
```

## /geschlossen

```text
Am {input:Datum} bleibt unser Lokal wegen {menu:Grund=Betriebsurlaub;Renovierung;einer geschlossenen Gesellschaft} geschlossen.
Wir bitten um Ihr Verständnis.
```

---
https://pineshortcut.com/de/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
