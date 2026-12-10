# Kodowanie: co w notatniku, co w Excelu

Ten rozdział mówi, **gdzie** robicie każdy krok od próbki do wyników. Zasada jest jedna:

> **Notatnik z Copilotem służy do generowania i liczenia.** Czytanie, zapiski i kodowanie ręczne robicie w **Excelu**. Wnioski z czytania zapisujecie w pliku Markdown w `notatki/`.

Notatnik dobrze losuje, przelicza i rysuje, ale źle się w nim czyta 100 tekstów. W Excelu tekst się zawija, można filtrować i sortować, a lista rozwijana pilnuje, żeby wpisać tylko dozwoloną wartość.

## Mapa kroków

| Krok | Gdzie | Co powstaje |
|---|---|---|
| 1. Pobranie tekstów | notatnik (przepisy w `docs/przepisy/`) | `data/processed/<teksty>.csv` |
| 2. Próbka do czytania i **arkusz do czytania** | notatnik: prompt A | `data/raw/arkusze/czytanie.xlsx` |
| 3. Czytanie i zapiski | **Excel** | kolumny `zapiska` i `grupa` w arkuszu |
| 4. Wywód: co z czytania wynika | edytor w codespace | `notatki/01_czytanie_probki.md` |
| 5. Karta kodowa v1 | edytor w codespace (Copilot może pomóc w szkicu) | `prompts/karta_kodowa_v1.md` |
| 6. **Arkusz kodowania** z kolumnami z karty | notatnik: prompt B | `data/raw/arkusze/kodowanie_v1.xlsx` |
| 7. Kodowanie ręczne | **Excel** | wypełniony arkusz |
| 8. Kody z Excela do CSV | notatnik: prompt C | `data/processed/kody_reczne.csv` |
| 9. Test promptu i kodowanie całości | notatnik (API) | `data/processed/test_v1.csv`, `kodowanie_v….csv` |
| 10. Przegląd niezgodności | notatnik generuje arkusz (prompt D), czytacie w **Excelu** | `notatki/02_test_promptu.md` |
| 11. Walidacja na nowej próbie | jak kroki 6–8, potem notatnik liczy zgodność | `data/processed/kody_walidacja.csv` |
| 12. Wykresy | notatnik | `docs/wykresy/*.html` |

**Kolumny do kodowania powstają dopiero w kroku 6.** Najpierw trzeba wiedzieć, co kodować (kroki 3–5), a dopiero potem robi się arkusz z listami wartości. Każda nowa wersja karty (v2, v3…) to nowy arkusz.

## Excel i codespace: jak przenosić pliki

Codespace nie ma Excela. Plik przenosicie tak:

- **Z codespace na komputer:** w Eksploratorze prawy przycisk na pliku `.xlsx` → **Pobierz** (*Download*).
- **Z komputera do codespace:** przeciągnijcie plik z komputera na folder `data/raw/arkusze/` w Eksploratorze. Plik o tej samej nazwie zostanie zastąpiony.
- Bez Excela: Arkusze Google albo LibreOffice. Listy rozwijane też działają.

**Arkusze trzymamy w `data/raw/arkusze/`,** czyli poza repozytorium, bo są w nich pełne teksty. Do repozytorium trafiają tylko kody (`id` i wartości pól) w `data/processed/`. To one są wynikiem, nie plik Excela.

**W parze:** każda osoba koduje **swoją kopię** arkusza (`kodowanie_v1_A.xlsx`, `kodowanie_v1_B.xlsx`), bez zaglądania do drugiej. Potem notatnik porówna obie kopie.

## Jak robić notatki

Notatki mają dwa miejsca i dwa zadania:

1. **Zapiski przy tekście, w Excelu** (krok 3). W kolumnie `zapiska` jedno zdanie: co autor **robi** (żartuje, opowiada o sobie, przywołuje badanie…). Przy drugim przejściu w kolumnie `grupa` wpisujecie nazwę roboczą grupy. Potem sortujecie i filtrujecie po `grupa` i liczycie.
2. **Wywód, w Markdownie** (krok 4): `notatki/01_czytanie_probki.md`. Jakie grupy wyszły i ile ich jest, czego **nie** zrobiliście kategorią i dlaczego, jak obserwacje przekładają się na reguły promptu. Zasady i przykład: [`notatki/README.md`](../../notatki/README.md).

Excel to brudnopis, Markdown to argument. Kto przeczyta tylko `notatki/`, ma zrozumieć, skąd wzięły się kategorie.

## Prompty dla Copilota

Prompty są ogólne: nazwy pól i wartości Copilot weźmie z waszej karty kodowej. Przed uruchomieniem sprawdźcie, czy kolumny w arkuszu zgadzają się z kartą. Arkusze zapisuje biblioteka `openpyxl` (jest w `requirements.txt`).

### Prompt A: arkusz do czytania (krok 2)

```text
Utwórz notatnik notebooks/arkusz_czytanie.ipynb. Każda czynność w osobnej komórce, komentarze po polsku.
1. Wczytaj ../data/processed/<NAZWA_PLIKU>.csv i wylosuj 100 wierszy z random_state=42.
2. Dodaj kolumnę nr od 1 do 100. Jeśli są odpowiedzi pod innymi tekstami, dodaj kolumnę tekst_nadrzedny
   (tekst nadrzędny szukaj we WSZYSTKICH wierszach, nie tylko w próbce).
3. Zapisz ../data/processed/probka_czytanie.csv (nr, id, tekst i ewentualnie tekst_nadrzedny).
4. Zapisz ten sam zestaw do ../data/raw/arkusze/czytanie.xlsx z dwiema pustymi kolumnami: zapiska i grupa.
   Użyj openpyxl: zawijanie tekstu, szerokość kolumny tekst 80, zablokowany pierwszy wiersz, filtr w nagłówku.
Nie zmieniaj innych plików.
```

### Prompt B: arkusz kodowania z listami rozwijanymi (krok 6)

```text
Utwórz notatnik notebooks/arkusz_kodowanie.ipynb. Każda czynność w osobnej komórce, komentarze po polsku.
1. Przeczytaj prompts/karta_kodowa_v1.md i wypisz w słowniku POLA: nazwa pola -> lista dozwolonych wartości.
   Pokaż ten słownik, żebym mógł go sprawdzić z kartą, zanim pójdziesz dalej.
2. Wczytaj ../data/processed/probka_czytanie.csv.
3. Zapisz ../data/raw/arkusze/kodowanie_v1.xlsx: kolumny nr, id, tekst (i tekst_nadrzedny, jeśli jest),
   potem po jednej pustej kolumnie na każde pole z POLA, na końcu kolumna uwagi.
   W każdej kolumnie pola lista rozwijana z dozwolonymi wartościami (openpyxl DataValidation, błąd przy innej wartości).
   Zawijanie tekstu, szerokość kolumny tekst 80, zablokowany pierwszy wiersz.
4. Drugi arkusz „karta”: pole, wartość, definicja (z karty kodowej).
Nie zmieniaj innych plików.
```

### Prompt C: kody z Excela do CSV (krok 8)

```text
W notatniku notebooks/arkusz_kodowanie.ipynb dodaj komórki na końcu:
1. Wczytaj ../data/raw/arkusze/kodowanie_v1.xlsx (pierwszy arkusz).
2. Wypisz wiersze, w których któreś pole z POLA jest puste albo ma wartość spoza listy. Niczego nie poprawiaj.
3. Zapisz do ../data/processed/kody_reczne.csv tylko kolumny id, pola z POLA i koder (wartość: "A"), bez tekstów.
Nie zmieniaj innych plików.
```

### Prompt D: arkusz niezgodności (krok 10)

```text
W notatniku testu promptu dodaj komórkę, która zapisze ../data/raw/arkusze/niezgodnosci_v1.xlsx:
wiersze, w których model i kody ręczne różnią się w którymkolwiek polu; kolumny nr, tekst, a dla każdego pola
<pole>_reczne i <pole>_model; na końcu kolumna kto_ma_racje z listą rozwijaną: model / my / sporne,
i kolumna uwagi. Zawijanie tekstu, zablokowany pierwszy wiersz. Nie zmieniaj innych plików.
```

W kolumnie `kto_ma_racje` wpisujecie: **model** (zmieniamy prompt), **my** (błąd w kodach ręcznych: zapisujemy go, ale kodów nie poprawiamy) albo **sporne** (definicja jest nieostra). Liczby z tej kolumny idą do `notatki/02_test_promptu.md`.

## Czego nie robić

- **Nie kodujcie ręcznie w notatniku ani w pliku CSV.** W CSV łatwo przesunąć przecinek i zepsuć cały wiersz, a lista rozwijana w Excelu pilnuje wartości.
- **Nie poprawiajcie kodów ręcznych po zobaczeniu wyniku modelu.** Błędy zapisujcie w notatkach. Inaczej porównanie z modelem traci sens.
- **Nie wklejajcie tekstów z arkusza do czatu AI „do zakodowania”.** Kodowanie modelem idzie przez notatnik i API, z zapisaną wersją promptu i nazwą modelu.

[← AI w projekcie](10_ai_w_projekcie.md) · [Spis treści](README.md)
