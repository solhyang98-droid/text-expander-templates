# Restauracja i kawiarnia

## /rezerwacja

```text
Dzień dobry,
potwierdzamy rezerwację:
Data: {input:Data}
Godzina: {input:Godzina}
Liczba osób: {input:Liczba osób}
Do zobaczenia!
```

## /przypomnienie

```text
Dzień dobry,
przypominamy o rezerwacji na jutro ({date+1:EEEE, dd.MM}) na godzinę {input:Godzina}.
Jeśli plany się zmienią, prosimy o informację, abyśmy mogli przekazać stolik innym gościom.
```

## /godziny

```text
Nasze godziny otwarcia:
Poniedziałek–piątek: {input:Godziny w tygodniu}
Sobota i niedziela: {input:Godziny w weekend}
Dzień zamknięcia: {input:Dzień zamknięcia}
```

## /brakmiejsc

```text
Dzień dobry,
niestety o tej godzinie nie mamy już wolnych miejsc.
Możemy zaproponować stolik na godzinę {input:Inna godzina} lub wpisać Państwa na listę oczekujących. Co Państwo wolą?
```

## /alergeny

```text
Oczywiście! Prosimy o informację, jakie alergie lub nietolerancje pokarmowe mają osoby przy stoliku.
Obsługa chętnie doradzi, które dania będą odpowiednie.
```

## /grupa

```text
Dla grup od {input:Liczba osób} osób przygotowujemy stałe menu.
Prześlę propozycje z cenami. Prosimy o rezerwację z co najmniej {menu:Wyprzedzenie=48-godzinnym;tygodniowym} wyprzedzeniem.
```

## /odbior

```text
Dzień dobry,
dziękujemy za zamówienie! Będzie gotowe do odbioru za około {menu:Minuty=20;30;45} minut.
```

## /opinia

```text
Serdecznie dziękujemy za opinię! Cieszymy się, że wizyta u nas była udana. Do zobaczenia!
```

## /zamkniete

```text
W dniu {input:Data} lokal będzie nieczynny z powodu {menu:Powód=urlopu;remontu;imprezy zamkniętej}.
Przepraszamy za utrudnienia.
```

---
https://pineshortcut.com/pl/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
