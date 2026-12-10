# AI w projekcie: zasady (AGENTS.md)

**Po co ten rozdział:** żeby wiedzieć, co dzieje się „pod spodem”, kiedy piszecie w Czacie Copilota, i świadomie przyjmować albo odrzucać jego zmiany. To lektura na 15 minut, bez zadań na klawiaturze.

## Dwie role AI w projekcie

Ta sama technologia pełni w waszym projekcie dwie bardzo różne role.

| | Asystent | Koder w badaniu |
|---|---|---|
| Co robi | pomaga pisać kod, szukać informacji, rozumieć błędy | czyta teksty i przypisuje im kategorie z karty kodowej, z cytatem-dowodem |
| Gdzie | Czat w codespace, prompty z przepisów i z Issues | notatnik, API modelu językowego, `prompts/karta_kodowa…` |
| Typowy błąd | wymyśla parametry, adresy i limity | błędy systematyczne, np. myli ironię z pochwałą |
| Jak się bronimy | sprawdzamy w dokumentacji i na małej próbce | walidacja: próba kodowana ręcznie, bez patrzenia na wynik modelu |

Błędy asystenta zwykle widać od razu: kod nie działa albo dokumentacja mówi co innego. Błędy kodera stają się danymi w waszym badaniu i łatwo ich nie zauważyć. Dlatego koder wymaga karty kodowej, cytatu-dowodu i walidacji (pole 6 karty projektu).

> [!IMPORTANT]
> Przy was zostaje: pytanie badawcze, kategorie, interpretacja i ocena wyników.

## Kto decyduje na każdym etapie

| Etap | Wy | AI |
|---|---|---|
| Pytanie badawcze | formułujecie i uzasadniacie | nie bierze udziału |
| Źródło | wybieracie, czytacie regulamin | szkic karty źródła |
| Próbka | oglądacie i akceptujecie | kod pobrania według przepisu |
| Karta kodowa | definiujecie kategorie | pomaga sformułować prompt |
| Kodowanie | kodujecie ręcznie próbę do walidacji | koder: kategorie i cytaty |
| Wykres | wybieracie pytanie i formę | kod wykresu |
| Interpretacja | piszecie wnioski i granice | pomaga zredagować, nie stawia tezy |

Każdą decyzję zapisujecie w dzienniku decyzji w `README.md`. Ten dziennik to wasza metodologia: bez niego wyników nie da się powtórzyć ani obronić.

## Co widzi model

Model językowy nie pamięta waszego projektu. Każda rozmowa zaczyna się od zera, a model widzi tylko to, co dostanie w **kontekście**, czyli w tekście wysłanym razem z waszym pytaniem. W tym szablonie do kontekstu trafiają:

| Co | Kiedy |
|---|---|
| wasza prośba | zawsze |
| `AGENTS.md`, czyli zasady projektu | zawsze, przy każdym pytaniu |
| otwarte pliki, np. notatnik | gdy są widoczne w edytorze |

Wniosek praktyczny: **czego nie ma w kontekście, tego model nie wie.** Jeśli ma znać regulamin serwisu albo decyzję sprzed tygodnia, musi to być zapisane w pliku (karta źródła, dziennik decyzji) albo w waszej prośbie.

> [!TIP]
> Listę plików instrukcji, które VS Code wykrył w repozytorium, zobaczycie w Czacie: ikona **Otwórz dostosowania** (*Open Customizations*) → **Instrukcje**. W tym szablonie są tam trzy pliki: `AGENTS.md`, `CLAUDE.md` i `.github/copilot-instructions.md`.

## AGENTS.md: zasady projektu

`AGENTS.md` leży w głównym folderze repozytorium. To zwykły tekst po polsku, który opisuje, jak asystent AI ma pracować w waszym projekcie: po polsku i małymi krokami, z kluczami tylko z sekretów, z danymi pobieranymi w kolejności plik → API → scraping i z pseudonimizacją nicków.

- **Kto go czyta:** GitHub Copilot i Codex czytają `AGENTS.md` bezpośrednio. Claude czyta `CLAUDE.md`, który w tym szablonie tylko importuje `AGENTS.md`. Plik `.github/copilot-instructions.md` też odsyła do `AGENTS.md`, na wypadek gdyby któryś tryb Copilota go pominął. Zasady są więc w jednym miejscu.
- **Czy można go zmieniać:** tak, to wasza metoda pracy z AI. Jeśli dopisujecie zasadę (np. „wykresy zawsze w tych samych kolorach kategorii”), zapiszcie zmianę w dzienniku decyzji.
- **Czego tam nie wpisywać:** kluczy, haseł, danych osobowych. Plik jest publiczny razem z repozytorium.

## Gdy asystent prosi o zgodę

Asystent może zaproponować uruchomienie polecenia w terminalu, np. skryptu, który pobierze stronę z dokumentacją. Zobaczycie wtedy okno **Uruchomić polecenie…? Zezwalaj / Pomiń**.

- Przeczytajcie polecenie, zanim klikniecie. Nie rozumiecie go? Kliknijcie **Pomiń** i zapytajcie w Czacie, co to polecenie robi.
- **Pomiń** wybierajcie zawsze, gdy polecenie usuwa pliki, robi commit lub push, instaluje nieznane pakiety albo wysyła wasze dane na zewnątrz.
- Odmowa niczego nie psuje: asystent odpowie bez tego kroku.

## Gdy Copilot sam zmienia notatnik

Copilot w Czacie często nie podaje kodu do wklejenia, tylko **sam zmienia komórki** w otwartym notatniku (tryb agenta). Dodane linie są podświetlone na zielono, usunięte na czerwono, a przy zmianach są przyciski **Zachowaj** i **Cofnij**.

- Najpierw przeczytajcie wyjaśnienie w Czacie i podświetlone zmiany, potem klikajcie **Zachowaj**.
- **Cofnij** wybierajcie, gdy nie rozumiecie zmiany albo Copilot zmienił coś, o co nie prosiliście.
- Sprawdzajcie dane, które Copilot sam dopisał: adresy, nazwy plików, liczby. W teście prowadzącego Copilot, poproszony o „listę kilku filmów”, sam wstawił film z przykładu w przepisie zamiast filmów zespołu.

## Copilot, Codex, Claude: ten sam przepis

| Asystent | Firma | Gdzie działa | Czyta zasady z |
|---|---|---|---|
| GitHub Copilot | GitHub (Microsoft) | VS Code, Codespaces, github.com | `AGENTS.md` |
| Codex | OpenAI | terminal, edytor, aplikacja | `AGENTS.md` |
| Claude Code | Anthropic | terminal, edytor, aplikacja | `CLAUDE.md`, który odsyła do `AGENTS.md` |

Wiedza o projekcie mieszka w repozytorium, a nie w narzędziu. Zmienicie asystenta albo skończy się wam limit, a zasady zostaną te same: wtedy możecie skopiować treść `AGENTS.md` razem z promptem do dowolnego czatu AI ([Co jeśli…](09_co_jesli.md)). Plany, ceny i modele zmieniają się co kilka miesięcy, więc sprawdzajcie aktualną dokumentację.

[← Co jeśli…](09_co_jesli.md) · [Spis treści](README.md) · [Kodowanie w Excelu →](11_kodowanie_w_excelu.md) · [Przepisy na dane →](../przepisy/README.md)
