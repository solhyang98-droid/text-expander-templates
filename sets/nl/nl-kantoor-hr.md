# Kantoor en HR

## /welkom

```text
Hallo {input:Naam},
welkom in het team! Je eerste werkdag is {input:Startdatum}.
Meld je om {input:Tijd} bij de receptie en neem je identiteitsbewijs en bankgegevens mee.
```

## /uitnodiging

```text
Beste {input:Naam},
bedankt voor uw sollicitatie als {input:Functie}. We nodigen u graag uit voor een gesprek:
{input:Datum en tijd} ({menu:Vorm=bij ons op kantoor;via videobellen})
Wilt u de afspraak kort bevestigen?
```

## /verlof

```text
Hallo {input:Naam},
je verlofaanvraag van {input:Van} tot en met {input:Tot} is {menu:Status=goedgekeurd;helaas afgewezen vanwege de bezetting}.
```

## /afwezig

```text
Bedankt voor uw bericht. Ik ben tot {input:Datum van terugkeer} niet op kantoor en lees mijn e-mail niet.
Voor dringende zaken kunt u terecht bij {input:Vervanger}.
```

## /notulen

```text
Notulen van het overleg van {date:dd-MM-yyyy}
- Aanwezig: {input:Aanwezigen}
- Besluiten: {textarea:Besluiten}
- Actiepunten: {textarea:Actiepunten en wie}
```

## /loonstrook

```text
Je loonstrook van {date:MM-yyyy} staat klaar in het personeelsportaal. Klopt er iets niet? Laat het HR dan uiterlijk {input:Uiterste datum} weten.
```

## /afwijzing

```text
Beste {input:Naam},
bedankt voor uw interesse in de functie van {input:Functie} en de tijd die u erin heeft gestoken.
Na zorgvuldige afweging hebben we gekozen voor een andere kandidaat. We wensen u veel succes in uw verdere loopbaan.
```

## /training

```text
Hallo allemaal,
op {input:Datum} om {input:Tijd} is er een training over {input:Onderwerp} ({input:Ruimte of link}).
Graag aanmelden vóór {date+3:EEEE dd-MM}.
```

## /deadline

```text
Korte herinnering: de deadline voor {input:Wat} is {input:Deadline}. Heb je het al gedaan? Dan kun je dit bericht negeren.
```

---
https://pineshortcut.com/nl/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
