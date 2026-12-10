# Freelance et agence

## /proposition

```text
Bonjour {input:nom},
Merci pour votre demande. Vous trouverez ci-joint ma proposition pour {input:projet} : périmètre, planning et budget.
Si elle vous convient, je peux démarrer le {date+7:dd/MM/yyyy}.
```

## /facture

```text
Bonjour {input:nom},
Veuillez trouver ci-joint la facture n° {input:numéro de facture} d'un montant de {input:montant}.
Échéance : {date+30:dd/MM/yyyy}. Les coordonnées bancaires figurent sur la facture.
```

## /relancepaiement

```text
Bonjour {input:nom},
Sauf erreur de ma part, la facture n° {input:numéro de facture}, arrivée à échéance le {input:date d'échéance}, reste impayée.
Pourriez-vous me confirmer la date de règlement prévue ? Si le paiement a déjà été effectué, merci de ne pas tenir compte de ce message.
```

## /livraison

```text
Bonjour {input:nom},
Les livrables de {input:projet} sont disponibles ici :
{input:lien}
Le devis comprend {menu:retouches=une série de retouches;deux séries de retouches}. J'attends vos retours !
```

## /avancement

```text
Bonjour {input:nom},
Voici un point d'étape sur {input:projet} :
- Réalisé : {textarea:réalisé}
- Prochaine étape : {input:prochaine étape}
Nous sommes dans les temps pour le {input:date de livraison}.
```

## /brief

```text
Pour établir un devis, j'ai besoin de savoir :
1) Votre besoin et son objectif
2) La date limite
3) Le budget envisagé
4) Des références qui vous plaisent
```

## /supplement

```text
Cette demande sort du périmètre convenu. Je peux m'en charger moyennant un supplément de {input:montant} et {input:nombre de jours} jours de délai en plus. Cela vous convient-il ?
```

## /absence

```text
Merci pour votre message. Je suis absent(e) jusqu'au {input:date de retour} inclus et vous répondrai à mon retour.
En cas d'urgence, vous pouvez me joindre au [Téléphone].
```

## /merci

```text
Bonjour {input:nom},
Merci pour votre confiance et pour cette belle collaboration sur {input:projet} ! Si vous êtes satisfait(e), une recommandation me serait très précieuse.
```

---
https://pineshortcut.com/fr/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
