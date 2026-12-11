# Przepis 4. Ręczna próbka: czytanie i kodowanie w Excelu

**Kiedy:** macie już pobrane teksty (przepisy 1–3), a nie macie jeszcze kategorii ani promptu. Zanim model cokolwiek zakoduje, sami czytacie próbkę i ustalacie, co w ogóle kodować.
**Wynik:** arkusz z zapiskami, wywód w `notatki/01_czytanie_probki.md`, karta kodowa v1 w `prompts/` i kody ręczne 100 tekstów w `data/processed/kody_reczne.csv`.
**Czas:** ok. 4,5 godziny na 100 tekstów: 1,5 h czytania, 1 h grupowania, 2 h kodowania.

> [!NOTE]
> **Przykład w tym przepisie:** mikrobadanie prowadzącego, czyli 1270 komentarzy pobranych przez API spod filmu na YouTube o tym, czy brutalne gry powodują agresję. Pytanie badawcze: *jak komentujący uzasadniają swoje stanowisko wobec tezy, że gry powodują agresję?* Liczby i cytaty poniżej pochodzą z prawdziwego czytania z 10.12.2026. Całe notatki: [repozytorium mikrobadania](https://github.com/alblesniak/mikrobadanie-gry-agresja/tree/main/notatki) (prywatne, dostęp przez prowadzącego).

**Gdzie co robicie** (więcej: [Kodowanie: co w notatniku, co w Excelu](../podrecznik/11_kodowanie_w_excelu.md)):

| Czynność | Gdzie |
|---|---|
| losowanie próbki, tworzenie arkuszy, przenoszenie kodów do CSV | notatnik z Copilotem |
| czytanie, zapiski, grupowanie, kodowanie | **Excel** (albo Arkusze Google, LibreOffice) |
| wywód i karta kodowa | pliki Markdown w codespace |

## Krok po kroku

**Krok 1. Próbka do czytania (notatnik).** Wylosujcie 100 tekstów **ze wszystkich**, łącznie z odpowiedziami, z ustalonym `random_state`, żeby losowanie dało się powtórzyć. Użyjcie promptu A z [rozdziału 11](../podrecznik/11_kodowanie_w_excelu.md#prompt-a-arkusz-do-czytania-krok-2). Powstanie `data/processed/probka_czytanie.csv` i arkusz `data/raw/arkusze/czytanie.xlsx` z pustymi kolumnami `zapiska` i `grupa`.

> W mikrobadaniu pierwsza próbka to było 100 **najnowszych** komentarzy, bo tak je domyślnie zwraca API. Nie było w niej ani jednej odpowiedzi, a odpowiedzi to 401 z 1270 komentarzy. Druga próbka była już losowa: 69 komentarzy głównych i 31 odpowiedzi. Zasadę doboru zapiszcie w dzienniku decyzji w `README.md`.

**Krok 2. Arkusz na komputer.** W Eksploratorze codespace kliknijcie prawym przyciskiem `czytanie.xlsx` → **Pobierz**. Otwórzcie plik w Excelu. Tekst powinien się zawijać, a pierwszy wiersz ma filtr. W parze: każda osoba pracuje na swojej kopii.

**Krok 3. Pierwsze przejście: zapiski (Excel, ok. 1,5 h).** Czytajcie po kolei. W kolumnie `zapiska` jedno zdanie: co autor **robi**. Nie kategoria, tylko czynność. Nie oceniajcie, kto ma rację. Przykłady z mikrobadania:

| nr | tekst (skrócony) | zapiska |
|---|---|---|
| 7 | grał w GTA i Mortal Kombat, „a jednak” jest buddystą | opowiada o sobie; gry rozładowują stres |
| 12 | po grze strzela z łuku do gołębi, „no cap” | udaje, że się przyznaje; znaczy: bzdura |
| 29 | badanie z filmu „bez sensu”, za dużo czynników | podważa badania, ale winna gospodarka |
| 38 | politycy wywołują więcej agresji niż gry | odbija piłeczkę na polityków |
| 85 | gry mogą powodować agresję, ale tylko z innymi czynnikami | ani za, ani przeciw |

Przy tekstach, które nic nie wnoszą (podziękowania, „XD”, prośby o kolejny odcinek), wystarczy „nie na temat”. Odpowiedzi czytajcie razem z kolumną `tekst_nadrzedny`.

**Krok 4. Drugie przejście: grupy (Excel, ok. 1 h).** Przejrzyjcie zapiski i w kolumnie `grupa` wpiszcie nazwę roboczą (np. `udawane_przyznanie`, `wlasne_doswiadczenie`, `nie_na_temat`). Potem **filtrujcie po kolumnie `grupa` i liczcie**: liczbę wierszy widać na pasku stanu, a całość pokaże tabela przestawna (**Wstaw → Tabela przestawna**, `grupa` do wierszy i do wartości).

W mikrobadaniu z grup wyszło między innymi:
- tylko **58 na 100** komentarzy dotyczy gier i agresji. Reszta to prośby o odcinki, uwagi o filmie, polityka, memy. Stąd pierwsze pole: `temat`;
- 45 z 56 komentarzy ze stanowiskiem odrzuca tezę. Samo stanowisko niewiele mówi, ciekawsze jest uzasadnienie. Stąd pole `podstawa`: własne doświadczenie, analogia historyczna, obserwacja innych, badania, autorytet;
- ironia w 32 na 100, najczęściej jako **udawane przyznanie się** („po grze w X robię Y”). Dosłownie to poparcie tezy, naprawdę jej wyśmianie. Tu model najłatwiej się pomyli;
- trzy grupy **odrzucone**, choć wyraźne: „gry rozładowują stres”, „odróżniam fikcję od rzeczywistości” i emocje autora. Opisują treść argumentu, a nie odpowiadają na pytanie badawcze.

Zasada: **kategoria musi odpowiadać na pytanie z karty projektu,** a nie tylko dobrze opisywać materiał.

**Krok 5. Wywód (Markdown).** Arkusz to brudnopis. Wnioski zapiszcie w `notatki/01_czytanie_probki.md`, tak żeby osoba, która nie widziała arkusza, zrozumiała, skąd wzięły się kategorie:
1. dlaczego ta próbka i jak dobrana;
2. kilka do kilkunastu zapisków jako przykłady (numer, krótki cytat, zapiska);
3. grupy z liczbami, zawsze z mianownikiem („24 z 58”, nie „dużo”);
4. czego nie zrobiliście kategorią i dlaczego;
5. ile przeczytaliście i czy to wystarczy (niżej: „Ile czytać”);
6. tabela: obserwacja → reguła w prompcie;
7. 5 trudnych przypadków do pierwszego testu modelu.

Wzór i zasady zapisu: [`notatki/README.md`](../../notatki/README.md).

**Krok 6. Karta kodowa v1 (Markdown).** Z grup powstają pola i dozwolone wartości, każda z definicją i przykładem: `prompts/karta_kodowa_v1.md` (szablon: `prompts/karta_kodowa_szablon.md`). Każda reguła ma źródło w czytaniu, np.:

| Obserwacja z czytania | Reguła w karcie |
|---|---|
| udawane przyznanie się (12, 16, 55) | najpierw oceń ironię, potem stanowisko według intencji, a nie dosłownego sensu |
| 13 z 31 odpowiedzi niezrozumiałych bez wątku | odpowiedź koduj razem z komentarzem nadrzędnym, ale oceniaj tylko odpowiedź |
| uzasadnienie jest tylko tam, gdzie jest stanowisko | gdy `stanowisko = brak`, to `podstawa = brak` |

**Krok 7. Arkusz kodowania i kodowanie (notatnik, potem Excel, ok. 2 h).** Dopiero teraz wiadomo, jakie kolumny ma mieć arkusz. Prompt B z [rozdziału 11](../podrecznik/11_kodowanie_w_excelu.md#prompt-b-arkusz-kodowania-z-listami-rozwijanymi-krok-6) czyta waszą kartę i tworzy `kodowanie_v1.xlsx`: kolumna na każde pole z listą rozwijaną dozwolonych wartości i kolumna `uwagi`. Zanim go uruchomicie, sprawdźcie słownik pól, który Copilot wypisze, z kartą. Pobierzcie arkusz i zakodujcie wszystkie 100 tekstów. Trudne przypadki opiszcie w `uwagi`. W parze każda osoba koduje osobno, bez zaglądania do drugiej.

**Krok 8. Kody do repozytorium (notatnik).** Wgrajcie wypełniony arkusz z powrotem do `data/raw/arkusze/` (przeciągnięcie na folder w Eksploratorze) i uruchomcie prompt C z [rozdziału 11](../podrecznik/11_kodowanie_w_excelu.md#prompt-c-kody-z-excela-do-csv-krok-8). Notatnik wypisze puste i błędne wartości, a potem zapisze `data/processed/kody_reczne.csv`: same `id` i kody, bez tekstów. Zróbcie commit **przed** pierwszym testem modelu. Od tej chwili kodów ręcznych nie poprawiacie, nawet gdy model okaże się mieć rację: błędy zapisujecie w notatkach.

## Ile czytać

- **100 tekstów do zbudowania kategorii** wystarczy, jeśli pod koniec nie pojawia się nic nowego. W mikrobadaniu ostatnia nowa wartość pojawiła się w 66. komentarzu, a w kolejnych 34 były już tylko nowe przykłady. Jeśli nowe rodzaje pojawiają się do końca setki, dobierzcie kolejne 50.
- **Losowo, ze wszystkich tekstów,** a nie najnowsze ani najpopularniejsze.
- Ta sama setka posłuży do **testu promptu** (przepis na test: kolejny etap). Do **walidacji** potrzebna będzie nowa próba 50 tekstów, kodowana ręcznie, zanim zobaczycie wynik modelu.

## Po tym przepisie powinniście mieć

- `data/processed/probka_czytanie.csv` (100 wierszy) i `data/processed/kody_reczne.csv` (100 wierszy, bez tekstów), oba w repozytorium;
- `notatki/01_czytanie_probki.md` z wywodem i `prompts/karta_kodowa_v1.md`;
- wpisy w dzienniku decyzji: zasada doboru próbki i lista kategorii;
- arkusze `.xlsx` w `data/raw/arkusze/`, poza repozytorium (są w nich pełne teksty).

**Typowe kłopoty:**

| Objaw | Co znaczy | Co zrobić |
|---|---|---|
| `ModuleNotFoundError: No module named 'openpyxl'` | biblioteka nie jest zainstalowana w codespace | w terminalu: `pip install openpyxl` |
| lista rozwijana nie przyjmuje wartości, którą chcecie wpisać | tej wartości nie ma w karcie | nie wpisujcie jej obok listy; zapiszcie w `uwagi`, a jeśli to częste, zmieńcie kartę (v2) i wygenerujcie nowy arkusz |
| prompt C wypisuje puste pola | pominięte wiersze | uzupełnijcie w Excelu i wgrajcie plik jeszcze raz |
| plik w Eksploratorze jest szary | jest w `data/raw/`, poza repozytorium | tak ma być |
| w arkuszu krzaki zamiast polskich znaków | otworzyliście CSV, a nie `.xlsx` | otwierajcie arkusz `.xlsx` z notatnika; CSV z Excela zapisujcie jako **CSV UTF-8** |

<a id="zakaz-programow"></a>
## Gdy serwis zabrania programów: teksty przepisane ręcznie (Filmweb, Reddit)

Czasem nawet pobranie tekstów trzeba zrobić ręcznie. Regulamin Filmwebu (punkt 8 d) zabrania botów. Reddit w `robots.txt` blokuje wszystkie programy (`Disallow: /`), a dostęp do jego API wymaga wniosku i zgody. Czytać i notować jak zwykły użytkownik wolno.

> [!NOTE]
> W badaniach naukowych, za zgodą prowadzącego, można w określonych warunkach użyć scrapera mimo zakazu w regulaminie: [przepis 3, wyjątek naukowy](03_scraping.md#wyjatek-naukowy). Bez tej zgody obowiązuje droga ręczna.

> [!IMPORTANT]
> **To wyjątek, nie wzór.** W projekcie pracujemy na dużych zbiorach: z gotowych plików, z API albo ze scrapingu tam, gdzie regulamin na to pozwala. Ręczne przepisywanie robicie tylko wtedy, gdy serwis zabrania programów, a [wyjątek naukowy](03_scraping.md#wyjatek-naukowy) nie ma zastosowania. Nie omijamy zakazu na własną rękę, żeby mieć więcej tekstów. Jeśli możecie, dołóżcie drugie źródło z API (np. YouTube), które da duży zbiór.

1. **Karta źródła:** gotowa dla [Filmwebu](../../prompts/karty/lalka_recepcja_filmweb.md) albo [Reddita](../../prompts/karty/lalka_recepcja_reddit.md); skopiujcie ją jako `prompts/karta_zrodla_v1.md`.
2. **Zasada doboru przed otwarciem strony,** zapisana w dzienniku, np. „10 najnowszych i 10 najwyżej ocenianych opinii pod serialem, bez opinii krótszych niż 10 słów” albo „komentarze najwyższego poziomu z 3 wątków, sortowanie Najlepsze, po 8–10 z wątku”.
3. **Tabela w Excelu** z nagłówkami `id,tekst,id_autora,ocena,data_publikacji,url,zrodlo,data_pobrania`. Zamiast nicka od razu `autor_001`, `autor_002`… (ten sam nick, ten sam numer). Słownik `nick → autor_001`, jeśli jest potrzebny, tylko w `data/raw/slownik_autorow.csv`.
4. **Zapis jako CSV UTF-8** i przeciągnięcie do `data/raw/` w codespace.
5. **Kontrola w notatniku,** np. promptem dla Copilota:

```text
Napisz komórki, które wczytują ../data/raw/filmweb_opinie.csv (kolumny: id, tekst, id_autora, ocena,
data_publikacji, url, zrodlo, data_pobrania), sprawdzają puste teksty, duplikaty i czy id_autora
ma postać autor_001, a potem zapisują tabelę do ../data/processed/teksty.csv.
```

Dalej czytanie i kodowanie jak w krokach 1–8 wyżej: przy małej liczbie tekstów czytacie wszystkie.

<details>
<summary>▶ Kod wzorcowy kontroli (sprawdzony na przykładowej tabeli 26.11.2026)</summary>

```python
# --- komórka 1: parametry ---
import pathlib
import pandas as pd

PLIK = pathlib.Path("../data/raw/filmweb_opinie.csv")   # wasz plik z przepisanymi tekstami
KOLUMNY = ["id", "tekst", "id_autora", "ocena", "data_publikacji", "url", "zrodlo", "data_pobrania"]
```

```python
# --- komórka 2: wczytanie i kontrola ---
teksty = pd.read_csv(PLIK, dtype=str, keep_default_na=False)
print("Wczytano", len(teksty), "wierszy,", len(teksty.columns), "kolumn")
brakujace = [k for k in KOLUMNY if k not in teksty.columns]
print("Brakujące kolumny:", brakujace or "brak")

teksty["tekst"] = teksty["tekst"].str.strip()
teksty["liczba_slow"] = teksty["tekst"].str.split().str.len()
puste = (teksty["tekst"] == "").sum()
print("Puste teksty:", puste)
print("Duplikaty tekstów:", teksty["tekst"].duplicated().sum())
print("Autorów:", teksty["id_autora"].nunique())

# Kontrola pseudonimizacji: każdy autor ma postać autor_001
zle = teksty[~teksty["id_autora"].str.fullmatch(r"autor_\d{3}")]
print("Wiersze bez identyfikatora autor_NNN:", len(zle))

pd.set_option("display.max_colwidth", 60)
teksty[["id", "id_autora", "data_publikacji", "liczba_slow", "tekst"]].head()
```

```python
# --- komórka 3: zapis do data/processed, tylko gdy kontrola jest czysta ---
if len(zle) == 0 and puste == 0:
    wynik = pathlib.Path("../data/processed/teksty.csv")
    teksty.to_csv(wynik, index=False)
    print("Zapisano", wynik, "|", len(teksty), "tekstów")
else:
    print("❌ Najpierw popraw plik w data/raw/: puste teksty albo nicki zamiast identyfikatorów.")
```

</details>

## Prawo i etyka

- **Arkusze z pełnymi tekstami zostają w `data/raw/`.** Do repozytorium i na stronę trafiają kody, dane zbiorcze i krótkie cytaty bez nicków.
- **Nie wklejajcie tekstów z arkusza do czatu AI „do zakodowania”.** Kodowanie modelem idzie przez notatnik i API, z zapisaną wersją promptu i nazwą modelu.
- **Regulamin ma pierwszeństwo przed `robots.txt`.** Gdy regulamin zabrania botów, nie używamy programów ani rozszerzeń do przeglądarki, które pobierają strony za nas, chyba że obejmuje nas [wyjątek naukowy](03_scraping.md#wyjatek-naukowy).
- **Reddit i model językowy:** zanim wyślecie teksty z Reddita do modelu, przeczytajcie [Public Content Policy](https://support.reddithelp.com/hc/en-us/articles/26410290525844-Public-Content-Policy) i zapiszcie decyzję w dzienniku.

To nie jest porada prawna. Wątpliwości: Issue z oznaczeniem prowadzącego.

[← Przepis 3](03_scraping.md) · [Przepisy](README.md) · [Kodowanie w Excelu →](../podrecznik/11_kodowanie_w_excelu.md)
