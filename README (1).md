**Język:** Polski · [English](README.en.md) · [中文](README.zh.md)

# Inferno Ball – aktualizacja

Gra przeglądarkowa w jednym pliku: `inferno.html`. Wystarczy otworzyć plik w przeglądarce, nie trzeba nic instalować.

## Co nowego

### 🌍 Pięć języków interfejsu
Polski, angielski, rosyjski, chiński i japoński.

- Przyciski wyboru języka (`PL`, `EN`, `RU`, `中文`, `日本語`) są na górze menu głównego.
- Przy pierwszym uruchomieniu gra wybiera język przeglądarki. Jeśli go nie obsługuje, ustawia angielski.
- Wybór języka jest zapamiętywany.
- Przetłumaczone: menu, poziomy trudności i ich opisy, sklep ze skórkami (razem z nazwami skórek), ekran końca gry, pauza, komunikat o zapisie danych i tekst sekretnego zakończenia.
- Po angielsku zostały tylko komunikaty o podłączeniu pada, wskazówki sterowania padem i panel admina.

### ⏸️ Pauza
- Klawisze **Esc** lub **P**, przycisk **⏸** w lewym górnym rogu albo przełączenie karty przeglądarki.
- W pauzie zatrzymują się muzyka, ruch rur oraz czasomierze tarczy i autopilota (wcześniej mogły się skończyć w trakcie pauzy).
- Z pauzy można wznowić grę albo wyjść do menu.

### 🏆 Baner „NOWY REKORD!”
Pojawia się na ekranie końca gry, gdy pobijesz swój najlepszy wynik.

### 🐛 Poprawki błędów
- **Menu admina nie otwiera się już w trakcie gry.** Wcześniej szybkie klikanie myszą (3 kliknięcia w 0,6 s) mogło je przypadkowo otworzyć.
- **Zapis w `localStorage` zamiast w ciasteczkach.** Chrome nie zapisuje ciasteczek dla plików otwieranych lokalnie (`file://`), więc postęp mógł się gubić. Stare zapisy z ciasteczek są nadal odczytywane, więc nic nie przepadnie.
- Tekst zgody na zapis danych dopasowano do nowego sposobu zapisu.
- Dodano czcionki zapasowe dla znaków chińskich i japońskich.

## Sterowanie

| Akcja | PC | Telefon | Pad |
|---|---|---|---|
| Machnięcie skrzydłami | Spacja / klik myszą | dotyk ekranu | przycisk A |
| Pauza | Esc / P / przycisk ⏸ | przycisk ⏸ | – |

## Klucze zapisu

Dane są w `localStorage` przeglądarki:

`flappyBest_easy`, `flappyBest_normal`, `flappyBest_hard`, `flappyTotalScore`, `flappySkin`, `flappyDifficulty`, `flappyCookieConsent`, `flappyMuted`, `flappyLang`

Resetuje je opcja „Reset saved progress” w menu admina (potrójne kliknięcie w menu lub dotknięcie czterema palcami).

## Co sprawdzić po aktualizacji

Kod przeszedł kontrolę składni, ale nie był jeszcze testowany w przeglądarce. Warto sprawdzić:

- [ ] Każdy z 5 języków w menu, sklepie i na ekranie końca gry
- [ ] Pauza: Esc, P, przycisk ⏸ i zmiana karty
- [ ] Tarcza i autopilot po wznowieniu z pauzy
- [ ] Wyjście do menu z pauzy, a potem nowa gra
- [ ] Baner „NOWY REKORD!”
- [ ] Zapis wyniku i skórki po odświeżeniu strony
- [ ] Szybkie klikanie w trakcie gry (menu admina nie powinno się otworzyć)
- [ ] Osobny rekord dla każdego poziomu trudności (zmień poziom w menu i zagraj)
- [ ] Obrót telefonu lub zmiana rozmiaru okna w trakcie gry

## Znane braki i plany

- Tłumaczenie komunikatów o podłączeniu pada i wskazówek sterowania padem
- Przycisk „Exit” nadal nie zamyka karty (przeglądarki blokują `window.close()`)

## Wersja 2 – poziomy i nowe skórki

### 🎚️ 5 poziomów (liczone z wyniku w jednym biegu)

| Poziom | Od punktów | Motyw |
|---|---|---|
| 1 | 0 | Dzień – niebieskie niebo, zielone rury |
| 2 | 50 | Zachód słońca – pomarańczowe niebo, piaskowa ziemia, miedziane rury |
| 3 | 150 | Noc – gwiazdy, księżyc, turkusowe rury |
| 4 | 300 | Kosmos – fioletowa mgławica, planeta, neonowe rury |
| 5 | 500 | Piekło – lawa i boss-orzeł; zakończenie gry przy 700 pkt |

Przy wejściu na nowy poziom pojawia się baner „POZIOM N – nazwa” (przetłumaczony na 5 języków), a grafika zmienia się od razu. Po zakończeniu biegu menu wraca do motywu poziomu 1.

### 🎨 Nowe skórki (25 razem)
Dodano 11 nowych: Lime (130 pkt), Teal (150), **Shadow – czarna kulka (167)**, Sunset (200), Crimson (250), Navy (300), Mint (400), Lava (500), Bronze (650), Emerald (800) i Galaxy (1100). Skórki odblokowuje suma punktów ze wszystkich biegów.

### 🛠️ Poprawki
- Brakujący przecinek po skórce Diamond powodował błąd składni, więc dodana skórka nie mogła się załadować. Naprawione.
- Druga skórka miała to samo `id: 'black'` co pierwsza, więc wybór jednej zaznaczał obie. Teraz ma osobne `id: 'shadow'`.
- Sklep ze skórkami przewija się, gdy skórek jest więcej, niż mieści ekran.
- Menu admina: przycisk „Jump to next level / ending” do szybkiego testowania poziomów.

## Wersja 3 – power-upy, odliczanie i HUD

- **🧲 Magnes (12 s):** monety w promieniu ok. 190 px lecą do ptaka.
- **🐢 Spowolnienie (8 s):** cała gra zwalnia do ok. 55% prędkości, a ekran dostaje fioletową poświatę.
- **×2 Mnożnik (15 s):** wszystkie monety dają podwójne punkty.
- Nowe power-upy pojawiają się od 5 punktów, każdy z szansą 3% na monetę (tarcza 5%, autopilot 4%). Ponowne zebranie odnawia czas.
- **Ikony na ekranie:** pod wynikiem widać aktywne power-upy (tarcza, autopilot, magnes, spowolnienie, ×2) z paskiem pozostałego czasu. Zastępują dawny tekst „Autopilot: 30s”.
- **Odliczanie 3-2-1-GO!** przed każdym biegiem (przetłumaczone na 5 języków). W czasie odliczania ptak stoi w miejscu.

## Wersja 4 – pad, Exit i trwały zapis

- **Pauza na padzie:** przycisk **Start/Options** pauzuje grę, **A** wznawia, **B** wraca do menu. Dawny ukryty skrót „podwójne Start = +198 pkt” został usunięty (do testów służy menu admina).
- **Exit** przenosi na stronę Google (`https://www.google.com`).
- **Trwały zapis postępu:** wynik, skórki i ustawienia są zapisywane jednocześnie w `localStorage` i w pliku cookie ważnym ok. roku (przeglądarki ograniczają cookies do ok. 400 dni, a każdy zapis odnawia termin). Przy każdym uruchomieniu gra odtwarza brakującą kopię z tej, która ocalała, i prosi przeglądarkę o ochronę danych przed automatycznym usunięciem. Tekst zgody zaktualizowano we wszystkich 5 językach.
- Uwaga: Chrome nie zapisuje cookies dla plików otwieranych lokalnie (`file://`). Tam działa tylko `localStorage`; podwójny zapis działa, gdy gra jest wgrana na stronę (http/https).

## Wersja 5 – poziom 5, boss i prawdziwe zakończenie

- **Poziom 5 „Piekło” (od 500 pkt):** czerwono-czarne niebo, kamienne rury z lawą i lawowa ziemia.
- **Boss – wielki orzeł 🦅:** pojawia się co kilka sekund. Najpierw miga ostrzeżenie ⚠ na wysokości, z której nadleci, potem orzeł przelatuje przez ekran. Tarcza pochłania jedno uderzenie, a autopilot orła ignoruje.
- **Prawdziwe zakończenie przy 700 pkt** (koniec poziomu 5). Dawny żart „Czekaj na aktualizacje...” zastąpiły gratulacje, przetłumaczone na 5 języków.
- **Nagroda:** skórka **Phoenix** (26. skórka, odblokowywana po ukończeniu gry).
- Menu admina: przycisk „Jump to next level / ending” przeskakuje też do poziomu 5 i do zakończenia.

## Licencja

Ten projekt jest udostępniany na licencji **MIT**. Pełny tekst jest w pliku `LICENSE.md`, a informacja na początku `inferno.html`. Możesz swobodnie używać, kopiować, zmieniać i rozpowszechniać grę, także komercyjnie, pod warunkiem zachowania informacji o prawach autorskich i tekstu licencji. Gra jest dostarczana bez jakiejkolwiek gwarancji.

## Wersja 6 – orły wg trudności, autopilot, wydajność

- **Autopilot:** po jego zakończeniu piłka ma jeszcze **5 sekund**, w których przelatuje przez rury i inne przeszkody (miga, a na ekranie jest ikona 👻 z paskiem czasu).
- **Poziom łatwy:** orły się nie pojawiają (także boss na poziomie 5).
- **Poziom średni:** orły nurkują **z góry na dół, między rurami**, a nie przez rury. Przed nurkowaniem miga ostrzeżenie ⚠. Dotyczy to też bossa.
- **Poziom trudny:** bez zmian.
- **Stare zapisy działają dalej:** nazwy kluczy i identyfikatory skórek się nie zmieniły. Gra tylko sprawdza poprawność liczb i dopisuje wersję zapisu, więc uszkodzona wartość nie zablokuje dostępu.
- **Dopasowanie do urządzenia:** gra sprawdza pamięć, rdzenie, wersję systemu i ustawienie ograniczenia ruchu, wybiera jakość grafiki (wysoka, średnia, niska), a w trakcie gry mierzy FPS i w razie potrzeby obniża jakość. Na małych ekranach (np. iPhone 4s) szczeliny w rurach są odpowiednio mniejsze. Dodano zapasowe style dla starszych przeglądarek.
- **Ciemne skórki** (Black, Shadow, Navy) mają cienki jasny obrys, żeby były widoczne na ciemnych poziomach.
- Gra nazywa się teraz **Inferno Ball**.

## Wersja 7 – tempo gry, szybszy start, nagroda za ukończenie

- **+1 punkt za każdą przeleconą rurę** (oprócz punktów za monety). Progi poziomów to teraz **50 / 150 / 300 / 500**, a zakończenie gry jest przy **700 punktach**. Trudność (szerokość szczelin i prędkość rur) rośnie wolniej w stosunku do punktów, więc tempo wzrostu trudności w czasie jest podobne jak wcześniej. Progi skórek zostały bez zmian, żeby nikt nie stracił odblokowanych skórek.
- **Szybszy start:** logo trwa 1,4 s, a ekran wykrywania urządzenia pojawia się tylko przy pierwszym uruchomieniu (kolejne starty: ok. 1,5 s do menu).
- **Menu admina jest ukryte:** otwiera się tylko, gdy do adresu gry dopiszesz `?admin=1` (w aplikacji na Windows: uruchom ją ze zmienną środowiskową `INFERNO_ADMIN=1`).
- **Phoenix to nagroda za ukończenie gry.** Do tego czasu w sklepie widać „Ukończ grę”. Kto miał Phoenixa już wcześniej (suma ≥ 1400 pkt), zachowuje go.
- **Wskazówka dla nowego gracza:** przy pierwszym biegu pojawia się krótki napis, jak machać skrzydłami (spacja/kliknięcie, dotyk albo A). Znika po pierwszym machnięciu i nie wraca.

## Wersja 8 – tłumaczenia, rekordy per trudność, poprawki

- **Więcej tłumaczeń:** ekran wykrywania urządzenia, przewodnik po podłączeniu pada i ekran „utracono kontroler” w zakończeniu są teraz w 5 językach.
- **Osobny rekord dla każdego poziomu trudności** (łatwy / normalny / trudny). Dotychczasowy rekord zostaje przypisany do poziomu wybranego przy ostatniej grze. Nowe klucze zapisu: `flappyBest_easy`, `flappyBest_normal`, `flappyBest_hard`.
- **Zmiana rozmiaru okna i obrót telefonu:** pozycja ptaka jest korygowana, więc nie wypada poza planszę.
- **Punkty zapisują się na bieżąco i zawsze się sumują:** każdy zdobyty punkt trafia od razu do łącznej sumy (która odblokowuje skórki), niezależnie od tego, czy bieg skończył się przegraną, wyjściem do menu z pauzy, zamknięciem karty czy ukończeniem gry. Wcześniej punkty z biegu przerwanego przez wyjście do menu przepadały. Okienko „NOWY REKORD!” działa jak dotąd.
- **Zapisane punkty widać w trakcie gry:** pod wynikiem biegu jest wskaźnik „Suma punktów” (stare punkty plus bieżący bieg), który rośnie na bieżąco.
- **Dokumentacja:** nazwy plików i gry ujednolicono (`inferno.html`, Inferno Ball). W README.html naprawiono linki między językami i usunięto zdublowaną sekcję licencji.
