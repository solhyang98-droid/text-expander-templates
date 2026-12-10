# Obsługa klienta

## /dziendobry

```text
Dzień dobry,
dziękujemy za wiadomość do [Firma]. Zajmiemy się sprawą i wkrótce odpowiemy.
```

## /wysylka

```text
Dzień dobry,
Państwa zamówienie zostało dziś wysłane.
Przewoźnik: {input:Przewoźnik}
Numer przesyłki: {input:Numer przesyłki}
```

## /opoznienie

```text
Dzień dobry,
niestety realizacja Państwa zamówienia się opóźni. Bardzo przepraszamy.
Powód: {menu:Powód=opóźnienie u dostawcy;duża liczba zamówień;dłuższy czas produkcji}
Przewidywana wysyłka: {date+3:EEEE, dd.MM.yyyy}. Numer przesyłki wyślemy, gdy tylko paczka zostanie nadana.
```

## /zwrotpieniedzy

```text
Zwrot pieniędzy został zlecony.
Numer zamówienia: {input:Numer zamówienia}
Kwota wróci na pierwotną metodę płatności w ciągu {menu:Czas=1–2;3–5;5–10} dni roboczych.
```

## /szczegoly

```text
Aby sprawdzić zgłoszenie, potrzebujemy jeszcze kilku informacji:
1) Numer zamówienia lub adres e-mail konta
2) Czego Państwo oczekiwali i co stało się zamiast tego
3) Zrzut ekranu, jeśli jest dostępny
```

## /zwrot

```text
Otrzymaliśmy Państwa zgłoszenie zwrotu.
Numer zamówienia: {input:Numer zamówienia}
Powód: {menu:Powód=zły rozmiar;zły kolor;uszkodzony produkt;otrzymano inny produkt}
Prosimy o zdjęcie produktu, a prześlemy etykietę zwrotną.
```

## /brak

```text
Wybrany produkt ({input:Produkt}) jest obecnie niedostępny.
Damy znać, gdy tylko wróci do sprzedaży.
```

## /dziekujemy

```text
Dzień dobry,
serdecznie dziękujemy za opinię! Państwa uwagi bardzo nam pomagają.
```

## /pogodzinach

```text
Nasze biuro obsługi klienta jest teraz nieczynne.
Odpowiadamy na wiadomości w kolejności ich otrzymania i odezwiemy się {menu:Odpowiedź=jutro rano;w najbliższy dzień roboczy}.
```

---
https://pineshortcut.com/pl/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
