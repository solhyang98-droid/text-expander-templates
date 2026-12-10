# Support informatique

## /ticket

```text
Bonjour {input:nom},
Nous avons bien reçu votre demande (ticket n° {input:numéro de ticket}).
Un technicien vous répondra {menu:délai=dans la journée;sous 24 heures;le prochain jour ouvré}.
```

## /redemarrer

```text
Avant tout, pouvez-vous essayer ceci :
1) Enregistrez votre travail et redémarrez l'ordinateur
2) Vérifiez que vous êtes connecté au réseau de l'entreprise ou au VPN
3) Réessayez et dites-nous si le problème persiste
```

## /motdepasse

```text
Votre mot de passe a été réinitialisé. Vous allez recevoir un e-mail avec un lien pour en créer un nouveau.
Le lien expire dans {menu:validité=1 heure;24 heures}. Nous ne vous demanderons jamais votre mot de passe par e-mail ou par chat.
```

## /distance

```text
Pour aller plus vite, je vous propose une prise en main à distance.
Lancez {input:outil de prise en main} et communiquez-moi le code affiché. Je ne verrai votre écran que pendant la session.
```

## /resolu

```text
Bonjour {input:nom},
Votre ticket {input:numéro de ticket} est résolu.
Solution : {textarea:ce qui a été fait}
Si le problème réapparaît, répondez simplement à cet e-mail et nous le rouvrirons.
```

## /maintenance

```text
Opération de maintenance
Le {input:date}, de {input:heure de début} à {input:heure de fin}, {input:application} sera indisponible.
Pensez à enregistrer votre travail avant. Merci de votre compréhension.
```

## /incident

```text
Incident en cours : depuis {time}, {input:service} est perturbé. Nos équipes sont mobilisées.
Nous vous tiendrons informés sur ce canal.
```

## /materiel

```text
Bonjour {input:nom},
Votre nouvel ordinateur est prêt. Vous pouvez le récupérer {menu:lieu=au service informatique;à l'accueil} à partir du {date+1:EEEE dd/MM}. Apportez l'ancien poste pour le transfert de vos données.
```

## /acces

```text
Pour vous donner accès à {input:dossier ou application}, nous avons besoin de l'accord de votre responsable.
Merci de lui demander de répondre à cet e-mail pour valider.
```

---
https://pineshortcut.com/fr/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
