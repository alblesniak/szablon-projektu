# Podręcznik laboratorium: GitHub w praktyce

Po dzisiejszych zajęciach wasz zespół ma własne repozytorium z szablonu, zadania rozpisane w Issues, działający Codespace, kartę projektu w README, stronę na GitHub Pages, zgłoszenie u prowadzącego i prowadzącego jako współpracownika repozytorium. Wszystko robimy w przeglądarce, na GitHubie.

> [!NOTE]
> **Role w parze.** Osoba A pracuje głównie w Codespaces, osoba B głównie na stronie github.com. Pracujesz w pojedynkę? Grasz obie role: zobacz [Praca w pojedynkę](#w-pojedynke).

## Plan zajęć

| # | Ćwiczenie | Kto | Czas |
|---|---|---|---|
| 1 | [Repozytorium z szablonu](01_repozytorium.md) | A, potem B | 10 min |
| 2 | [Issues: podział zadań](02_issues.md) | A | 10 min |
| 3 | [Uruchomienie Codespaces](03_codespaces.md) | oboje | 10 min |
| 4 | [Praca z notatnikami](04_notatniki.md) | A: notatnik, B: źródła | 15 min |
| 5 | [Commit i Sync](05_commit_i_sync.md) | oboje | 15 min |
| 6 | [Konflikt i jak go rozwiązać](06_konflikt.md) | oboje | 15 min |
| 7 | [Publikacja na GitHub Pages](07_github_pages.md) | B, potem A | 10 min |
| 8 | [Zgłoszenie u prowadzącego i dostęp dla prowadzącego](08_zgloszenie.md) | jedna osoba | 8 min |
| ? | [Co jeśli… Najczęstsze problemy](09_co_jesli.md) | kto utknie | |
| AI | [AI w projekcie: AGENTS.md](10_ai_w_projekcie.md) | lektura | 15 min |
| K | [Kodowanie: co w notatniku, co w Excelu](11_kodowanie_w_excelu.md) | lektura przed etapem analizy | 15 min |

Przy każdym kroku jest zrzut ekranu z zaznaczonym miejscem kliknięcia (pomarańczowa ramka, numer i podpowiedź). Na początku ćwiczeń 1, 3, 4 i 5 jest też animacja całości: kliknij **▶**, żeby ją rozwinąć.

<a id="w-pojedynke"></a>
## Praca w pojedynkę

Każde ćwiczenie da się zrobić bez pary. Grasz obie role, a zamiast drugiej osoby masz drugą kartę przeglądarki:

| Karta przeglądarki | Rola | Co tam robisz |
|---|---|---|
| 1: codespace | osoba A | notatniki, **Zatwierdź** i **Synchronizuj zmiany** |
| 2: github.com | osoba B | edycja plików ołówkiem, Issues, ustawienia repozytorium |

1. **Kroki obu osób rób po kolei**, w kolejności z ćwiczenia. Tam, gdzie kolejność ma znaczenie (ćwiczenia 5 i 6), jest ramka 👤 **Pracujesz w pojedynkę?** z dokładnymi krokami.
2. **Wszystkie Issues przypisz sobie** (**Assign yourself**). Kolumna „Pracuje w” w ćwiczeniu 2 mówi, w której karcie zrobisz zadanie.
3. **Dla Gita twoje dwie karty to dwie osoby.** Po każdej zmianie na github.com kliknij w codespace **Synchronizuj zmiany** (albo strzałki na dolnym pasku), zanim zaczniesz tam pracę. Inaczej możesz wywołać konflikt między własnymi kartami (ćwiczenie 6 pokazuje, jak wygląda konflikt).

## Zasady współpracy

1. **Przed pracą Sync, po pracy Commit i Sync.** Wtedy konflikty zdarzają się rzadko.
2. **Każde zadanie to jedno Issue z jedną osobą odpowiedzialną.**
3. **Jeden plik edytuje naraz jedna osoba.** Notatnik ma zawsze jednego właściciela.
4. **Małe commity z opisem.** Fraza `closes #numer` w opisie zamyka zadanie.
5. **Klucze API i surowe dane nigdy nie trafiają do repozytorium.**

## Słowniczek

| Pojęcie | Co to jest | Porównanie |
|---|---|---|
| Repozytorium | folder projektu z całą historią zmian | teczka projektu |
| Szablon | repozytorium, z którego robi się niezależne kopie | czysty formularz |
| Issue | zadanie lub pytanie z osobą odpowiedzialną i dyskusją | karteczka na tablicy zadań |
| Codespace | komputer w chmurze z edytorem w przeglądarce | wynajęte biurko |
| Notatnik (.ipynb) | plik z komórkami tekstu i kodu oraz ich wynikami | zeszyt laboratoryjny |
| Jądro (kernel) | program, który wykonuje kod z komórek notatnika | silnik notatnika |
| Commit | zapisana zmiana z opisem, autorem i datą | wpis do dziennika |
| Sync | wysłanie swoich commitów na GitHub i pobranie cudzych | wymiana z teczką |
| Gałąź (branch) | osobna linia zmian obok głównej wersji `main` | brudnopis obok czystopisu |
| Pull request | prośba o włączenie zmian z gałęzi do `main` | wniosek o wklejenie poprawek |
| Konflikt | dwie osoby zmieniły to samo miejsce w pliku | dwie poprawki w jednym zdaniu |
| GitHub Pages | strona internetowa zbudowana z plików w repozytorium | witryna projektu |
| Sekret | zaszyfrowana wartość, np. klucz API, dostępna w codespace | sejf |

## Copilot i przepisy na dane

Dane pobieracie według [przepisów](../przepisy/README.md): API (komentarze z YouTube) albo scraper, krok po kroku z kodem do wklejenia. Copilot w Czacie pomaga, gdy coś nie działa: wklejcie błąd i zapytajcie, co znaczy. Dla chętnych: [AI w projekcie](10_ai_w_projekcie.md) o tym, jak Copilot czyta repozytorium.

## Nazwy w VS Code: po polsku i po angielsku

VS Code w codespace bierze język z przeglądarki. Zrzuty są po polsku; jeśli masz angielski interfejs, szukaj nazwy z prawej kolumny.

| Po polsku | Po angielsku | Gdzie |
|---|---|---|
| Eksplorator | Explorer | lewy pasek, lista plików |
| Kontrola źródła | Source Control | lewy pasek, ikona rozgałęzienia |
| Zatwierdź | Commit | przycisk w Kontroli źródła |
| Synchronizuj zmiany | Sync Changes | przycisk w Kontroli źródła po commicie |
| Wybierz jądro | Select Kernel | prawy górny róg notatnika |
| Środowiska języka Python | Python Environments | lista po kliknięciu Wybierz jądro |
| Zaufaj folderowi i kontynuuj | Trust Folder & Continue | okno przy pierwszym starcie codespace |
| Czat | Chat | prawy panel z Copilotem |

## Linki

- Prezentacja z zajęć: [„Lalka” 1887–2026: projekt od podstaw](https://claude.ai/artifact/ThG9USc6EBTba2iqBGSgz8)
- Szablon: [github.com/alblesniak/szablon-projektu](https://github.com/alblesniak/szablon-projektu)
- Zgłoszenia projektów: [Issues w repozytorium szablonu](https://github.com/alblesniak/szablon-projektu/issues)
