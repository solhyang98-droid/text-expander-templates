# Assistenza clienti

## /ciao

```text
Gentile {input:Nome},
grazie per aver contattato [Azienda]. Ci occupiamo subito della sua richiesta e le risponderemo al più presto.
```

## /spedizione

```text
Gentile {input:Nome},
il suo ordine è stato spedito oggi.
Corriere: {input:Corriere}
Numero di tracciamento: {input:Numero di tracciamento}
```

## /ritardo

```text
Gentile {input:Nome},
purtroppo il suo ordine è in ritardo e ce ne scusiamo.
Motivo: {menu:Motivo=ritardo del fornitore;numero elevato di ordini;tempi di produzione più lunghi}
Spedizione prevista: {date+3:EEEE dd/MM/yyyy}. Le invieremo il numero di tracciamento appena il pacco sarà partito.
```

## /rimborso

```text
Il rimborso è stato avviato.
Numero ordine: {input:Numero ordine}
L'importo verrà riaccreditato sul metodo di pagamento originale entro {menu:Tempi=1-2;3-5;5-10} giorni lavorativi.
```

## /dettagli

```text
Per verificare la sua richiesta ci servono ancora alcune informazioni:
1) Numero d'ordine o indirizzo e-mail dell'account
2) Cosa si aspettava e cosa è successo invece
3) Uno screenshot, se disponibile
```

## /reso

```text
Abbiamo ricevuto la sua richiesta di reso.
Numero ordine: {input:Numero ordine}
Motivo: {menu:Motivo=taglia sbagliata;colore sbagliato;articolo danneggiato;articolo diverso da quello ordinato}
Ci invii una foto dell'articolo e le manderemo l'etichetta per il reso.
```

## /esaurito

```text
L'articolo richiesto ({input:Articolo}) al momento è esaurito.
Le scriveremo appena sarà di nuovo disponibile.
```

## /grazie

```text
Gentile {input:Nome},
grazie mille per la sua recensione! Il suo parere per noi è prezioso.
```

## /chiuso

```text
Il nostro servizio clienti al momento è chiuso.
Rispondiamo ai messaggi in ordine di arrivo e la ricontatteremo {menu:Risposta=domani mattina;il prossimo giorno lavorativo}.
```

---
https://pineshortcut.com/it/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
