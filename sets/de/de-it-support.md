# IT-Support

## /ticket

```text
Hallo {input:Name},
wir haben Ihr Ticket {input:Ticketnummer} erhalten.
Jemand aus dem IT-Team meldet sich {menu:Zeitraum=noch heute;innerhalb von 24 Stunden;am nächsten Werktag} bei Ihnen.
```

## /neustart

```text
Bitte probieren Sie zuerst Folgendes:
1) Offene Dateien speichern und den Rechner neu starten
2) Prüfen, ob Sie mit dem Firmennetz oder dem VPN verbunden sind
3) Es erneut versuchen und uns Bescheid geben, falls das Problem bleibt
```

## /passwort

```text
Ihr Passwort wurde zurückgesetzt. Sie erhalten gleich eine E-Mail mit einem Link, um ein neues festzulegen.
Der Link ist {menu:Gültigkeit=1 Stunde;24 Stunden} gültig. Wir fragen Sie niemals per E-Mail oder Chat nach Ihrem Passwort.
```

## /fernwartung

```text
Am schnellsten geht es per Fernwartung.
Bitte starten Sie {input:Fernwartungsprogramm} und nennen Sie mir die angezeigte Nummer. Ich sehe Ihren Bildschirm nur während der Sitzung.
```

## /erledigt

```text
Hallo {input:Name},
Ihr Ticket {input:Ticketnummer} ist erledigt.
Lösung: {textarea:Was gemacht wurde}
Falls das Problem wieder auftritt, antworten Sie einfach auf diese E-Mail.
```

## /wartung

```text
Wartungshinweis
Am {input:Datum} ist {input:System} von {input:Beginn} bis {input:Ende} Uhr nicht erreichbar.
Bitte speichern Sie vorher Ihre Arbeit. Danke für Ihr Verständnis.
```

## /stoerung

```text
Aktuelle Störung: Seit {time} Uhr ist {input:Dienst} nur eingeschränkt erreichbar. Wir arbeiten an einer Lösung.
Updates folgen in diesem Kanal.
```

## /neuesgeraet

```text
Hallo {input:Name},
Ihr neues Gerät ist eingerichtet und kann ab {date+1:EEEE, dd.MM.} {menu:Ort=in der IT-Abteilung;am Empfang} abgeholt werden. Bitte bringen Sie das alte Gerät mit, damit wir Ihre Daten übertragen können.
```

## /berechtigung

```text
Für den Zugriff auf {input:Ordner oder Anwendung} benötigen wir die Freigabe Ihrer Führungskraft.
Bitte lassen Sie diese kurz auf diese E-Mail antworten.
```

---
https://pineshortcut.com/de/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
