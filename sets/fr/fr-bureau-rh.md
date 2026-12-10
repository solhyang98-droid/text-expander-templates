# Bureau et RH

## /bienvenue

```text
Bonjour {input:nom},
Bienvenue dans l'équipe ! Votre premier jour est le {input:date d'arrivée}.
Rendez-vous à {input:heure} à l'accueil. Pensez à apporter une pièce d'identité et un RIB.
```

## /entretien

```text
Bonjour {input:nom},
Merci pour votre candidature au poste de {input:poste}. Nous souhaiterions vous rencontrer le {input:date} à {input:heure} ({menu:format=dans nos locaux;en visioconférence}).
Ce créneau vous convient-il ?
```

## /conges

```text
Bonjour {input:nom},
Votre demande de congés du {input:du} au {input:au} a été {menu:statut=acceptée;refusée pour des raisons de service}.
```

## /absence

```text
Bonjour,
Je suis absent(e) jusqu'au {input:date de retour} sans accès à ma messagerie.
Pour toute demande urgente, merci de contacter {input:contact}.
```

## /compterendu

```text
Compte rendu de la réunion du {date:dd/MM/yyyy}
- Participants : {input:participants}
- Décisions : {textarea:décisions}
- Actions : {textarea:actions et responsables}
```

## /paie

```text
Votre bulletin de paie de {date:MM/yyyy} est disponible sur l'espace salarié. En cas d'erreur, merci de contacter les RH avant le {input:date limite}.
```

## /refus

```text
Bonjour {input:nom},
Nous vous remercions pour l'intérêt que vous portez au poste de {input:poste}.
Après étude attentive, nous avons retenu une autre candidature. Nous vous souhaitons pleine réussite dans vos recherches.
```

## /formation

```text
Bonjour à tous,
Une formation sur {input:sujet} aura lieu le {input:date} à {input:heure} ({input:salle ou lien}).
Merci de confirmer votre présence avant le {date+3:EEEE dd/MM}.
```

## /echeance

```text
Petit rappel : la date limite pour {input:quoi} est le {input:date limite}. Si c'est déjà fait, merci de ne pas tenir compte de ce message.
```

---
https://pineshortcut.com/fr/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
