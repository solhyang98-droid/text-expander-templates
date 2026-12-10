# Service client

## /bonjour

```text
Bonjour {input:nom du client},
Merci d'avoir contacté [Entreprise]. Je m'occupe de votre demande et je reviens vers vous très rapidement.
```

## /expedie

```text
Bonjour {input:nom du client},
Votre commande a été expédiée aujourd'hui.
Transporteur : {input:transporteur}
Numéro de suivi : {input:numéro de suivi}
```

## /retard

```text
Bonjour {input:nom du client},
Nous sommes désolés : votre commande a pris du retard.
Motif : {menu:motif=retard du fournisseur;forte affluence de commandes;délai de fabrication plus long}
L'expédition est prévue le {date+3:EEEE dd/MM/yyyy}. Je vous enverrai le numéro de suivi dès le départ du colis.
```

## /remboursement

```text
Votre remboursement a été validé.
Numéro de commande : {input:numéro de commande}
Le montant sera recrédité sur votre moyen de paiement d'origine sous {menu:délai=1 à 2;3 à 5;5 à 10} jours ouvrés.
```

## /precisions

```text
Afin de traiter votre demande, j'aurais besoin de quelques précisions :
1) Votre numéro de commande ou l'adresse e-mail de votre compte
2) Ce que vous attendiez et ce qui s'est passé
3) Une capture d'écran, si possible
```

## /retour

```text
Nous avons bien reçu votre demande de retour.
Numéro de commande : {input:numéro de commande}
Motif : {menu:motif=mauvaise taille;mauvaise couleur;article endommagé;erreur d'article}
Envoyez-moi une photo de l'article et je vous transmettrai la procédure de retour.
```

## /rupture

```text
L'article demandé ({input:article}) est actuellement en rupture de stock. Veuillez nous en excuser.
Nous vous préviendrons dès son retour en stock.
```

## /merci

```text
Bonjour {input:nom du client},
Merci beaucoup d'avoir pris le temps de laisser un avis. Cela nous aide énormément.
```

## /ferme

```text
Notre service client est fermé pour aujourd'hui.
Nous traitons les messages par ordre d'arrivée et vous répondrons {menu:délai de réponse=demain matin;le prochain jour ouvré}.
```

---
https://pineshortcut.com/fr/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
