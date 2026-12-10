# Restaurant en café

## /reservering

```text
Beste {input:Naam},
uw reservering is bevestigd:
Datum: {input:Datum}
Tijd: {input:Tijd}
Aantal personen: {input:Aantal personen}
We kijken uit naar uw komst!
```

## /herinnering

```text
Beste {input:Naam},
we herinneren u aan uw reservering morgen, {date+1:EEEE dd-MM}, om {input:Tijd}.
Kunt u toch niet komen? Laat het ons dan even weten, zodat we de tafel aan andere gasten kunnen geven.
```

## /openingstijden

```text
Onze openingstijden:
Maandag tot en met vrijdag: {input:Tijden doordeweeks}
Zaterdag en zondag: {input:Tijden in het weekend}
Gesloten op: {input:Sluitingsdag}
```

## /vol

```text
Beste {input:Naam},
op dat tijdstip zitten we helaas vol.
We kunnen u een tafel aanbieden om {input:Ander tijdstip} of u op de wachtlijst zetten. Wat heeft uw voorkeur?
```

## /allergenen

```text
Natuurlijk! Laat u ons weten welke allergieën of intoleranties er aan tafel zijn?
Ons team vertelt u graag welke gerechten geschikt zijn.
```

## /groep

```text
Voor groepen vanaf {input:Aantal personen} personen bieden we een vast menu aan.
Ik stuur u de keuzes met prijzen. Reserveer wel minimaal {menu:Termijn=48 uur;een week} van tevoren.
```

## /afhalen

```text
Beste {input:Naam},
bedankt voor uw bestelling! Deze staat over ongeveer {menu:Minuten=20;30;45} minuten klaar om af te halen.
```

## /review

```text
Hartelijk dank voor uw review, {input:Naam}! Fijn dat u het naar uw zin had bij ons. Graag tot ziens!
```

## /dicht

```text
Op {input:Datum} zijn we gesloten wegens {menu:Reden=vakantie;een verbouwing;een besloten feest}.
Bedankt voor uw begrip.
```

---
https://pineshortcut.com/nl/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
