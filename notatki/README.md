# Notatki badawcze

Tu zapisujecie to, czego nie widać w kodzie: jak czytaliście teksty, co z tego czytania wynikło i dlaczego karta kodowa i prompt wyglądają tak, a nie inaczej. Liczby są w notatnikach, decyzje w skrócie w dzienniku w [README](../README.md#dziennik-decyzji), a tu jest **wywód**, który do nich prowadzi.

Krok po kroku, od losowania próbki do kodów ręcznych: [przepis 4. Ręczna próbka: czytanie i kodowanie w Excelu](../docs/przepisy/04_reczna_probka.md).

Przykład gotowych notatek: [mikrobadanie o komentarzach pod filmem o grach i agresji](https://github.com/alblesniak/mikrobadanie-gry-agresja/tree/main/notatki) (repozytorium prywatne, dostęp przez prowadzącego).

## Pliki

| Plik | Co zawiera | Kiedy |
|---|---|---|
| `01_czytanie_probki.md` | wywód z czytania próbki: obserwacje, kategorie, czego nie zrobiliście kategorią, reguły do promptu | przed napisaniem promptu |
| `02_test_promptu.md` | drugie czytanie: niezgodności model–człowiek, kto ma rację, zmiany między wersjami promptu | po każdym teście promptu |
| `kody_reczne.md` | tabela kodów ręcznych z uwagami (wersja do obliczeń: `data/processed/kody_reczne.csv`) | przed testem promptu |

## Jak czytać: trzy przejścia

Gdzie co robić (notatnik, Excel, Markdown) i prompty do arkuszy: [Kodowanie: co w notatniku, co w Excelu](../docs/podrecznik/11_kodowanie_w_excelu.md). Zapiski i kodowanie robicie w Excelu, a tutaj piszecie wywód.


1. **Swobodne czytanie** (planujcie ok. 1,5 godziny na 100 tekstów). Czytacie po kolei, bez kategorii. Przy każdym tekście, który coś mówi, zapisujecie numer i jedno zdanie: co autor **robi** (żartuje, opowiada o sobie, przywołuje badanie, atakuje kogoś). Bez oceniania, kto ma rację.
2. **Grupowanie** (ok. 1 godzina). Łączycie podobne zapiski w grupy. Każda grupa dostaje nazwę roboczą i 2–3 numery tekstów jako przykłady. Tu powstają kandydaci na kategorie. Zapiszcie też grupy, które odrzucacie, i dlaczego: kategoria musi odpowiadać na pytanie z karty projektu, a nie tylko dobrze opisywać materiał.
3. **Kodowanie ręczne całej próbki** (ok. 2 godziny). Każdy tekst dostaje wartości ze szkicu kategorii i uwagę, jeśli coś było trudne. Trudne przypadki wypiszcie osobno: na nich zaczniecie test modelu.

Po teście promptu czytacie jeszcze raz wszystkie teksty, w których model i wy daliście różne kody, i przy każdym zapisujecie: **model się myli** (zmienić prompt), **ja się pomyliłem** (zapisać, kodów nie poprawiać) albo **obie odpowiedzi da się obronić** (definicja jest nieostra).

## Zasady zapisu

- Teksty oznaczacie numerem z pliku próbki, nigdy nickiem.
- Cytujecie krótko, tylko tyle, ile trzeba, żeby było widać, o co chodzi.
- Oddzielacie to, co jest w tekście („autor pisze, że grał w GTA”), od waszej interpretacji („to argument z własnego doświadczenia”).
- Liczby zawsze z mianownikiem: „24 z 58”, nie „dużo”.

## Ile czytać

- **Do zbudowania kategorii: zwykle 100 tekstów,** losowo ze wszystkich, nie najnowsze i nie najpopularniejsze. Zanotujcie, przy którym tekście pojawiła się ostatnia nowa kategoria. Jeśli nowe pojawiają się do samego końca, dobierzcie kolejne 50.
- **Do testu promptu:** ta sama próbka, bo macie już kody ręczne. Wynik na niej jest zawyżony, bo na tych tekstach budowaliście kategorie.
- **Do walidacji: nowa próba** (pole 6 karty projektu), kodowana ręcznie, zanim zobaczycie wynik modelu.
- **Po kodowaniu całości:** przeczytajcie wszystkie teksty z rzadkich kategorii. Model myli się w nich najczęściej, a często są najciekawsze dla pytania badawczego.
