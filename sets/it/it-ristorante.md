# Ristorante e bar

## /prenotazione

```text
Gentile {input:Nome},
la sua prenotazione è confermata:
Data: {input:Data}
Ora: {input:Ora}
Persone: {input:Numero di persone}
La aspettiamo!
```

## /promemoria

```text
Gentile {input:Nome},
le ricordiamo la sua prenotazione di domani, {date+1:EEEE dd/MM}, alle {input:Ora}.
Se non potesse venire, ci avvisi così da liberare il tavolo.
```

## /orari

```text
I nostri orari:
Dal lunedì al venerdì: {input:Orari feriali}
Sabato e domenica: {input:Orari del fine settimana}
Giorno di chiusura: {input:Giorno di chiusura}
```

## /completo

```text
Gentile {input:Nome},
a quell'ora purtroppo siamo al completo.
Possiamo proporle un tavolo alle {input:Altro orario} oppure inserirla in lista d'attesa. Cosa preferisce?
```

## /allergeni

```text
Certamente! Ci indichi le allergie o intolleranze presenti al tavolo.
Il nostro staff le consiglierà volentieri i piatti adatti.
```

## /gruppi

```text
Per gruppi da {input:Numero di persone} persone in su proponiamo un menù fisso.
Le invio le proposte con i prezzi. La preghiamo di prenotare con almeno {menu:Anticipo=48 ore;una settimana} di anticipo.
```

## /asporto

```text
Gentile {input:Nome},
grazie per l'ordine! Sarà pronto per il ritiro tra circa {menu:Minuti=20;30;45} minuti.
```

## /recensione

```text
Grazie di cuore per la recensione, {input:Nome}! Siamo felici che la sua esperienza da noi sia stata piacevole. A presto!
```

## /chiusura

```text
Il {input:Data} il locale resterà chiuso per {menu:Motivo=ferie;lavori di ristrutturazione;un evento privato}.
Ci scusiamo per il disagio.
```

---
https://pineshortcut.com/it/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
