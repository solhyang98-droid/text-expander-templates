# Restaurant et café

## /reservation

```text
Bonjour {input:nom},
Votre réservation est confirmée :
Date : {input:date}
Heure : {input:heure}
Nombre de couverts : {input:nombre de personnes}
Au plaisir de vous accueillir !
```

## /rappel

```text
Bonjour {input:nom},
Nous vous rappelons votre réservation de demain, {date+1:EEEE dd/MM}, à {input:heure}.
En cas d'empêchement, merci de nous prévenir afin que nous puissions libérer la table.
```

## /horaires

```text
Nos horaires :
En semaine : {input:horaires en semaine}
Le week-end : {input:horaires du week-end}
Jour de fermeture : {input:jour de fermeture}
```

## /complet

```text
Bonjour {input:nom},
Nous sommes malheureusement complets à cette heure-là.
Nous pouvons vous proposer une table à {input:autre horaire} ou vous inscrire sur la liste d'attente. Que préférez-vous ?
```

## /allergies

```text
Bien sûr ! Indiquez-nous les allergies ou intolérances de chaque convive, nous transmettrons l'information en cuisine.
L'équipe vous conseillera les plats adaptés.
```

## /groupe

```text
Pour les groupes de plus de {input:nombre} personnes, nous proposons un menu unique.
Je vous envoie les formules et les tarifs. La réservation doit être faite au moins {menu:délai=48 heures;une semaine} à l'avance.
```

## /emporter

```text
Bonjour {input:nom},
Merci pour votre commande ! Elle sera prête dans environ {menu:minutes=20;30;45} minutes.
```

## /avis

```text
Merci beaucoup pour votre avis, {input:nom} ! Nous sommes ravis que vous ayez passé un bon moment. À très bientôt !
```

## /fermeture

```text
Le {input:date}, l'établissement sera exceptionnellement fermé pour {menu:motif=congés annuels;travaux;privatisation}.
Merci de votre compréhension.
```

---
https://pineshortcut.com/fr/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
