# Klantenservice

## /hallo

```text
Beste {input:Naam},
bedankt voor uw bericht aan [Bedrijf]. We gaan er direct mee aan de slag en nemen zo snel mogelijk contact met u op.
```

## /verzonden

```text
Beste {input:Naam},
uw bestelling is vandaag verzonden.
Vervoerder: {input:Vervoerder}
Track-and-tracecode: {input:Track-and-tracecode}
```

## /vertraging

```text
Beste {input:Naam},
helaas is uw bestelling vertraagd. Onze excuses daarvoor.
Reden: {menu:Reden=vertraging bij de leverancier;grote drukte;langere productietijd}
Verwachte verzenddatum: {date+3:EEEE dd-MM-yyyy}. Zodra het pakket onderweg is, sturen we u de track-and-tracecode.
```

## /terugbetaling

```text
Uw terugbetaling is in gang gezet.
Bestelnummer: {input:Bestelnummer}
Het bedrag staat binnen {menu:Termijn=1 tot 2;3 tot 5;5 tot 10} werkdagen terug op uw oorspronkelijke betaalmethode.
```

## /gegevens

```text
Om uw vraag goed te bekijken, hebben we nog een paar gegevens nodig:
1) Uw bestelnummer of het e-mailadres van uw account
2) Wat u verwachtte en wat er in plaats daarvan gebeurde
3) Een screenshot, als u die heeft
```

## /retour

```text
We hebben uw retourverzoek ontvangen.
Bestelnummer: {input:Bestelnummer}
Reden: {menu:Reden=verkeerde maat;verkeerde kleur;beschadigd artikel;verkeerd artikel ontvangen}
Stuurt u ons een foto van het artikel? Dan sturen we u het retourlabel.
```

## /uitverkocht

```text
Het gevraagde artikel ({input:Artikel}) is op dit moment helaas uitverkocht.
Zodra het weer op voorraad is, laten we het u weten.
```

## /bedankt

```text
Beste {input:Naam},
hartelijk dank voor uw review! Uw feedback helpt ons enorm.
```

## /gesloten

```text
Onze klantenservice is op dit moment gesloten.
We beantwoorden alle berichten op volgorde en reageren {menu:Reactie=morgenochtend;op de eerstvolgende werkdag}.
```

---
https://pineshortcut.com/nl/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
