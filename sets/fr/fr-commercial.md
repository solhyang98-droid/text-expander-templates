# Commercial et rendez-vous

## /contact

```text
Bonjour {input:nom},
Merci pour l'intérêt que vous portez à [Entreprise]. Je serais ravi(e) de vous présenter notre solution lors d'un court échange.
Seriez-vous disponible {date+2:EEEE} ou {date+3:EEEE} ?
```

## /devis

```text
Bonjour {input:nom},
Veuillez trouver ci-joint le devis demandé.
Prestation : {input:prestation}
Montant : {input:montant}
Ce devis est valable jusqu'au {date+30:dd/MM/yyyy}.
```

## /relance

```text
Bonjour {input:nom},
Je me permets de revenir vers vous au sujet du devis envoyé le {input:date d'envoi}. Avez-vous eu l'occasion de le consulter ? Je reste à votre disposition pour toute question.
```

## /rdv

```text
Bonjour {input:nom},
Je vous confirme notre rendez-vous :
Date : {input:date}
Heure : {input:heure}
Lieu ou lien : {input:lieu ou lien}
```

## /report

```text
Bonjour {input:nom},
Un imprévu m'oblige à décaler notre rendez-vous, veuillez m'en excuser. Seriez-vous disponible le {input:nouvelle date et heure} ?
```

## /recap

```text
Bonjour {input:nom},
Merci pour notre échange d'aujourd'hui. Voici un bref récapitulatif de ce que nous avons convenu :
{cursor}
```

## /rappel

```text
Bonjour {input:nom},
Petit rappel de notre rendez-vous demain, {date+1:EEEE dd/MM}, à {input:heure}. N'hésitez pas à me prévenir en cas d'empêchement.
```

## /commande

```text
Bonjour {input:nom},
Nous avons bien reçu votre commande n° {input:numéro de commande}. Merci de votre confiance.
Nous vous tiendrons informé(e) dès qu'elle sera prête à être expédiée.
```

## /signature

```text
Bien cordialement,
[Votre nom]
[Entreprise]
Tél. : [Téléphone]
```

---
https://pineshortcut.com/fr/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
