# Vendite e appuntamenti

## /contatto

```text
Gentile {input:Nome},
grazie per l'interesse verso [Azienda]. Mi farebbe piacere mostrarle come funziona in una breve chiamata.
Le andrebbe bene {date+2:EEEE} oppure {date+3:EEEE}?
```

## /preventivo

```text
Gentile {input:Nome},
in allegato trova il preventivo richiesto.
Servizio: {input:Servizio}
Prezzo: {input:Prezzo}
L'offerta è valida fino al {date+14:dd/MM/yyyy}.
```

## /followup

```text
Gentile {input:Nome},
volevo sapere se ha avuto modo di valutare la nostra offerta del {input:Data offerta}. Ha qualche domanda in merito?
```

## /appuntamento

```text
Gentile {input:Nome},
le confermo il nostro appuntamento:
Data: {input:Data}
Ora: {input:Ora}
Luogo o link: {input:Luogo o link}
```

## /spostare

```text
Gentile {input:Nome},
purtroppo devo spostare il nostro appuntamento. Le andrebbe bene {input:Nuova data e ora}?
```

## /riepilogo

```text
Gentile {input:Nome},
grazie per l'incontro di oggi. Ecco un breve riepilogo di quanto concordato:
{cursor}
```

## /promemoria

```text
Gentile {input:Nome},
le ricordo il nostro appuntamento di domani, {date+1:EEEE dd/MM}, alle {input:Ora}. In caso di imprevisti me lo faccia sapere.
```

## /ordine

```text
Gentile {input:Nome},
grazie per il suo ordine (n. {input:Numero ordine}). La avviseremo appena tutto sarà pronto per la spedizione.
```

## /firma

```text
Cordiali saluti
[Nome e cognome]
[Azienda]
Tel. [Telefono]
```

---
https://pineshortcut.com/it/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
