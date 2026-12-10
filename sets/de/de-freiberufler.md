# Freiberufler und Agentur

## /angebot

```text
Guten Tag {input:Name},
vielen Dank für Ihre Anfrage. Anbei finden Sie mein Angebot für {input:Projekt} mit Leistungsumfang, Zeitplan und Kosten.
Bei Zusage kann ich am {date+7:dd.MM.yyyy} starten.
```

## /rechnung

```text
Guten Tag {input:Name},
anbei erhalten Sie die Rechnung Nr. {input:Rechnungsnummer} über {input:Betrag}.
Zahlbar bis {date+14:dd.MM.yyyy}. Die Bankverbindung finden Sie auf der Rechnung.
```

## /zahlungserinnerung

```text
Guten Tag {input:Name},
sicher ist es im Alltag untergegangen: Die Rechnung Nr. {input:Rechnungsnummer}, fällig am {input:Fälligkeitsdatum}, ist noch offen.
Ich wäre Ihnen dankbar, wenn Sie den Betrag in den nächsten Tagen überweisen. Sollte sich Ihre Zahlung mit dieser Nachricht überschnitten haben, betrachten Sie sie bitte als gegenstandslos.
```

## /lieferung

```text
Guten Tag {input:Name},
die Ergebnisse für {input:Projekt} stehen bereit:
{input:Link}
Im Angebot ist {menu:Korrekturen=eine Korrekturrunde;zwei Korrekturrunden} enthalten. Ich freue mich auf Ihr Feedback.
```

## /zwischenstand

```text
Guten Tag {input:Name},
hier ein kurzer Zwischenstand zu {input:Projekt}:
- Erledigt: {textarea:Erledigt}
- Nächster Schritt: {input:Nächster Schritt}
Wir liegen im Plan für den {input:Liefertermin}.
```

## /briefing

```text
Damit ich Ihnen ein passendes Angebot machen kann, brauche ich noch:
1) Was genau benötigt wird und wofür
2) Den gewünschten Termin
3) Ihr ungefähres Budget
4) Beispiele, die Ihnen gefallen
```

## /mehraufwand

```text
Dieser Wunsch geht über den vereinbarten Umfang hinaus. Ich setze ihn gern um, der Mehraufwand beträgt {input:Betrag} und verschiebt die Lieferung um {input:Tage} Tage. Passt das für Sie?
```

## /abwesend

```text
Vielen Dank für Ihre Nachricht. Ich bin bis einschließlich {input:Rückkehrdatum} nicht im Büro und antworte Ihnen danach.
In dringenden Fällen erreichen Sie mich unter [Telefon].
```

## /danke

```text
Guten Tag {input:Name},
vielen Dank für die gute Zusammenarbeit bei {input:Projekt}! Wenn Sie zufrieden waren, freue ich mich über eine Weiterempfehlung.
```

---
https://pineshortcut.com/de/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
