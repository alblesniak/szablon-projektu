# Przepisy: skąd wziąć dane

Przepis to tutorial: krok po kroku, z kodem do wklejenia do notatnika i z wynikiem, który powinien się pokazać.

## Na laboratorium: wybierzcie jedną drogę

| Droga | Tutorial | Co pobieracie | Co potrzeba |
|---|---|---|---|
| przed API | [0. Klucze API i sekrety](00_klucze_api.md) | klucz YouTube albo klucz do modelu językowego jako sekret w Codespaces | konto Google (YouTube) albo klucz od prowadzącego |
| **API** | [2. Komentarze z YouTube](02_youtube.md) | komentarze pod filmem o „Lalce” | klucz API ([przepis 0](00_klucze_api.md), ok. 10 minut) |
| **Scraper** | [3. Piszemy scraper](03_scraping.md) | cytaty ze strony do ćwiczeń, potem dowolna strona | nic, tylko notatnik |
| rozgrzewka | [1. API bez klucza](01_api_bez_klucza.md) | tekst „Lalki” z Wolnych Lektur | nic |

Na koniec: karta projektu (pola 1–4 w `README.md`), **Zatwierdź** i **Synchronizuj zmiany**.

**Po pobraniu:** [4. Ręczna próbka: czytanie i kodowanie w Excelu](04_reczna_probka.md). Czytacie 100 tekstów, ustalacie kategorie i kodujecie je ręcznie, zanim napiszecie prompt.

## Cztery drogi do danych

| Droga | Kiedy | Przykład | Przepis |
|---|---|---|---|
| **Gotowy plik lub eksport** | serwis udostępnia pliki do pobrania | Wolne Lektury: TXT, EPUB | [1. API bez klucza](01_api_bez_klucza.md) |
| **Oficjalne API** | serwis ma interfejs dla programów; czasem trzeba założyć klucz | YouTube Data API | [2. Komentarze z YouTube](02_youtube.md) |
| **Scraping** | dane są tylko na stronach WWW, a regulamin i `robots.txt` na to pozwalają | strony bez zakazu botów | [3. Scraping strony](03_scraping.md) |
| **Teksty przepisane ręcznie** | API jest niedostępne, a regulamin albo `robots.txt` zabrania programów | Filmweb, Reddit | [4. Ręczna próbka, na końcu](04_reczna_probka.md#zakaz-programow) |

Zawsze wybierajcie drogę **najwyżej** w tabeli. API jest stabilniejsze i bezpieczniejsze prawnie niż scraping, a gotowy plik jest prostszy niż API. Ręczne przepisywanie jest ostatnie i tylko wtedy, gdy serwis zabrania programów: w projekcie pracujemy na dużych zbiorach.

```mermaid
flowchart TD
    A["Czego potrzebuję?<br/>(karta projektu, pole 3)"] --> B{"Jest gotowy plik<br/>albo eksport?"}
    B -- tak --> P["Pobierz plik<br/>(przepis 1)"]
    B -- nie --> C{"Jest oficjalne API?"}
    C -- tak --> D{"Trzeba klucza?"}
    D -- nie --> E["API bez klucza<br/>(przepis 1)"]
    D -- tak --> F["Klucz + sekret w Codespaces<br/>(przepis 0), potem przepis 2"]
    C -- nie --> G{"robots.txt i regulamin<br/>pozwalają?"}
    G -- tak --> H{"Tekst jest w HTML strony?"}
    H -- tak --> I["Scraping<br/>(przepis 3)"]
    H -- "nie, ładuje go JavaScript" --> J["Porozmawiaj z prowadzącym<br/>albo zmień źródło"]
    G -- nie --> K["Teksty przepisane ręcznie<br/>(przepis 4, na końcu)"]
```

## Rytm pracy: plan → próbka → sprawdzenie → skala

1. **Plan.** Ustalcie, co pobieracie, skąd i ile (karta projektu, pole 3).
2. **Próbka.** Kod z przepisu (albo od Copilota) wklejacie do notatnika, uruchamiacie i oglądacie wynik oczami: czy to są te teksty, czy polskie znaki są czytelne, czy nie ma pustych wierszy.
3. **Sprawdzenie.** Porównajcie wynik z sekcją „Powinno się pokazać” w przepisie. Błąd? Wklejcie go do Czatu Copilota i zapytajcie, co znaczy.
4. **Skala.** Dopiero gdy próbka jest dobra, zwiększacie limit. Decyzję i datę pobrania zapisujecie w dzienniku decyzji w `README.md`.

Każdy przepis prowadzi krok po kroku, ze zrzutem ekranu przy każdym kroku i z wynikiem, który powinniście zobaczyć. Na końcu ma **kod wzorcowy** (ukryty pod ▶). Zajrzyjcie do niego, gdy wasz kod nie działa albo chcecie porównać rozwiązania.

## Prawo i etyka: przed pierwszym pobraniem

- **Regulamin serwisu**: czy pozwala na automatyczne pobieranie? Cytat i link wpiszcie do karty źródła.
- **`robots.txt`**: plik pod adresem `https://serwis/robots.txt` mówi, których ścieżek programy nie powinny odwiedzać.
- **Dane osobowe**: nicki i nazwiska prywatnych osób zamieniamy na identyfikatory (notatnik `01_pobranie`, krok 1C), a na stronę trafiają tylko krótkie cytaty bez nicków.
- **Prawa autorskie**: ustawa o prawie autorskim przewiduje wyjątki dla eksploracji tekstów i danych (art. 26² i 26³), ale nie znoszą one regulaminów ani ochrony danych osobowych. Publikujemy wyniki i krótkie cytaty, nie całe teksty.
- **Zabezpieczenia**: nie omijamy logowania, CAPTCHA, paywalli ani blokad. Jeśli serwis odpowiada błędem 403 albo 429, przerywamy i szukamy innej drogi.
- **Przechowywanie**: surowe dane zostają w `data/raw/` (poza repozytorium). Niektóre API ograniczają czas przechowywania danych, np. YouTube.

W razie wątpliwości: zapiszcie pytanie w Issue i oznaczcie prowadzącego.
