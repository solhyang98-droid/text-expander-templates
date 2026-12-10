# Verkoop en afspraken

## /kennismaking

```text
Beste {input:Naam},
bedankt voor uw interesse in [Bedrijf]. Ik laat u graag in een kort gesprek zien hoe het werkt.
Komt {date+2:EEEE} of {date+3:EEEE} u uit?
```

## /offerte

```text
Beste {input:Naam},
in de bijlage vindt u de gevraagde offerte.
Dienst: {input:Dienst}
Prijs: {input:Prijs}
De offerte is geldig tot {date+14:dd-MM-yyyy}.
```

## /opvolging

```text
Beste {input:Naam},
ik was benieuwd of u al naar onze offerte van {input:Datum offerte} heeft kunnen kijken. Heeft u er nog vragen over?
```

## /afspraak

```text
Beste {input:Naam},
hierbij bevestig ik onze afspraak:
Datum: {input:Datum}
Tijd: {input:Tijd}
Locatie of link: {input:Locatie of link}
```

## /verzetten

```text
Beste {input:Naam},
helaas moet ik onze afspraak verzetten. Zou {input:Nieuwe datum en tijd} u schikken?
```

## /samenvatting

```text
Beste {input:Naam},
bedankt voor het gesprek van vandaag. Hierbij een korte samenvatting van wat we hebben afgesproken:
{cursor}
```

## /herinnering

```text
Beste {input:Naam},
graag herinner ik u aan onze afspraak morgen, {date+1:EEEE dd-MM}, om {input:Tijd}. Komt er iets tussen, laat het me dan even weten.
```

## /opdracht

```text
Beste {input:Naam},
hartelijk dank voor uw opdracht (nr. {input:Ordernummer}). We laten het u weten zodra alles klaar is voor verzending.
```

## /handtekening

```text
Met vriendelijke groet,
[Uw naam]
[Bedrijf]
Tel. [Telefoon]
```

---
https://pineshortcut.com/nl/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
