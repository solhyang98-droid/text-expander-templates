# Freelance e agenzie

## /preventivo

```text
Gentile {input:Nome},
grazie per la richiesta. In allegato trova il mio preventivo per {input:Progetto}, con attività, tempi e costi.
In caso di conferma posso iniziare il {date+7:dd/MM/yyyy}.
```

## /fattura

```text
Gentile {input:Nome},
in allegato la fattura n. {input:Numero fattura} di {input:Importo}.
Scadenza: {date+30:dd/MM/yyyy}. Trova le coordinate bancarie in fattura.
```

## /sollecito

```text
Gentile {input:Nome},
le segnalo che la fattura n. {input:Numero fattura}, scaduta il {input:Data di scadenza}, risulta ancora da saldare.
La ringrazio se potrà provvedere al pagamento nei prossimi giorni. Se ha già effettuato il bonifico, non tenga conto di questo messaggio.
```

## /consegna

```text
Gentile {input:Nome},
i materiali per {input:Progetto} sono pronti:
{input:Link}
Il preventivo include {menu:Revisioni=un giro di revisioni;due giri di revisioni}. Attendo il suo riscontro.
```

## /aggiornamento

```text
Gentile {input:Nome},
un breve aggiornamento su {input:Progetto}:
- Completato: {textarea:Completato}
- Prossimo passo: {input:Prossimo passo}
Siamo in linea con la consegna prevista per il {input:Data di consegna}.
```

## /brief

```text
Per prepararle un preventivo su misura mi servono:
1) Cosa le serve esattamente e a quale scopo
2) La data desiderata
3) Un budget indicativo
4) Qualche esempio che le piace
```

## /extra

```text
Questa richiesta va oltre quanto concordato. La realizzo volentieri: il costo aggiuntivo è di {input:Importo} e la consegna slitta di {input:Giorni} giorni. Per lei va bene?
```

## /assente

```text
Grazie per il messaggio. Sono fuori ufficio fino al {input:Data di rientro} compreso e le risponderò al mio rientro.
Per urgenze può chiamarmi al [Telefono].
```

## /grazie

```text
Gentile {input:Nome},
grazie per l'ottima collaborazione su {input:Progetto}! Se il risultato le è piaciuto, un suo passaparola mi farebbe molto piacere.
```

---
https://pineshortcut.com/it/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
