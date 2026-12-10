# Vertrieb und Termine

## /erstkontakt

```text
Guten Tag {input:Name},
vielen Dank für Ihr Interesse an [Firma]. Gern zeige ich Ihnen in einem kurzen Gespräch, wie es funktioniert.
Passt es Ihnen am {date+2:EEEE} oder am {date+3:EEEE}?
```

## /angebot

```text
Guten Tag {input:Name},
anbei erhalten Sie das gewünschte Angebot.
Leistung: {input:Leistung}
Preis: {input:Preis}
Das Angebot ist gültig bis {date+14:dd.MM.yyyy}.
```

## /nachfassen

```text
Guten Tag {input:Name},
ich wollte kurz nachfragen, ob Sie unser Angebot vom {input:Datum des Angebots} schon prüfen konnten. Haben Sie noch Fragen dazu?
```

## /termin

```text
Guten Tag {input:Name},
hiermit bestätige ich unseren Termin:
Datum: {input:Datum}
Uhrzeit: {input:Uhrzeit}
Ort oder Link: {input:Ort oder Link}
```

## /verschieben

```text
Guten Tag {input:Name},
leider muss ich unseren Termin verschieben. Würde Ihnen {input:neuer Termin} passen?
```

## /zusammenfassung

```text
Guten Tag {input:Name},
vielen Dank für das Gespräch heute. Hier eine kurze Zusammenfassung der Vereinbarungen:
{cursor}
```

## /erinnerung

```text
Guten Tag {input:Name},
ich möchte Sie an unseren Termin morgen, {date+1:EEEE, dd.MM.}, um {input:Uhrzeit} Uhr erinnern. Falls etwas dazwischenkommt, geben Sie mir bitte kurz Bescheid.
```

## /auftrag

```text
Guten Tag {input:Name},
vielen Dank für Ihren Auftrag (Nr. {input:Auftragsnummer}). Wir melden uns, sobald alles versandbereit ist.
```

## /signatur

```text
Mit freundlichen Grüßen
[Ihr Name]
[Firma]
Tel. [Telefon]
```

---
https://pineshortcut.com/de/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
