# Büro und Personal

## /willkommen

```text
Hallo {input:Name},
herzlich willkommen im Team! Ihr erster Arbeitstag ist der {input:Startdatum}.
Bitte kommen Sie um {input:Uhrzeit} Uhr zum Empfang und bringen Sie Ihren Ausweis sowie Ihre Bankverbindung mit.
```

## /einladung

```text
Guten Tag {input:Name},
vielen Dank für Ihre Bewerbung als {input:Position}. Gern möchten wir Sie zu einem Gespräch einladen:
{input:Datum und Uhrzeit} ({menu:Format=bei uns vor Ort;per Videocall})
Bitte bestätigen Sie uns kurz den Termin.
```

## /urlaub

```text
Hallo {input:Name},
Ihr Urlaubsantrag vom {input:von} bis {input:bis} wurde {menu:Status=genehmigt;aus betrieblichen Gründen leider abgelehnt}.
```

## /abwesend

```text
Vielen Dank für Ihre Nachricht. Ich bin bis {input:Rückkehrdatum} nicht im Büro und habe keinen Zugriff auf meine E-Mails.
In dringenden Fällen wenden Sie sich bitte an {input:Vertretung}.
```

## /protokoll

```text
Protokoll der Besprechung vom {date:dd.MM.yyyy}
- Teilnehmende: {input:Teilnehmende}
- Beschlüsse: {textarea:Beschlüsse}
- Aufgaben: {textarea:Aufgaben und Zuständige}
```

## /abrechnung

```text
Ihre Gehaltsabrechnung für {date:MM/yyyy} steht im Mitarbeiterportal bereit. Bei Unstimmigkeiten melden Sie sich bitte bis zum {input:Frist} bei der Personalabteilung.
```

## /absage

```text
Guten Tag {input:Name},
vielen Dank für Ihr Interesse an der Position als {input:Position} und die Zeit, die Sie sich genommen haben.
Nach sorgfältiger Prüfung haben wir uns für eine andere Bewerbung entschieden. Für Ihren weiteren Weg wünschen wir Ihnen alles Gute.
```

## /schulung

```text
Hallo zusammen,
am {input:Datum} um {input:Uhrzeit} Uhr findet eine Schulung zum Thema {input:Thema} statt ({input:Raum oder Link}).
Bitte melden Sie sich bis {date+3:EEEE, dd.MM.} an.
```

## /frist

```text
Kurze Erinnerung: Die Frist für {input:Was} endet am {input:Frist}. Falls Sie es bereits erledigt haben, ist diese Nachricht gegenstandslos.
```

---
https://pineshortcut.com/de/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
