# Muse eduVulcan Panels — szablon publiczny


> **Instalacja u nowego użytkownika (2026-12-12):** wykonaj wyczerpującą instrukcję krok po kroku z [`docs/INSTALACJA-2026-12-12.md`](docs/INSTALACJA-2026-12-12.md). Bez własnych decyzji; nie zgłaszaj gotowości bez badge'ów średnich w planie.

Szablony przestrzeni (paneli) eduVulcan dla Muse oraz instrukcja dla agenta Muse, jak odtworzyć je u nowego użytkownika z jego własnymi danymi.

**W tym repo nie ma żadnych danych osobowych ani sekretów.** Nie wpisuj do repo haseł, loginów, kluczy uczniów, nazwisk, nazw szkół ani identyfikatorów kont. Login eduVulcan użytkownik zapisuje wyłącznie w Secure Vault swojego Muse. Klucze uczniów agent trzyma wyłącznie po stronie serwera panelu, nigdy w UI ani w repo.

## ⚠️ WYMAGANE przy instalacji: klucze uczniów

**Sam login z Secure Vault NIE wystarczy.** Każdy panel dziecka wymaga **jego własnego klucza ucznia (`pupilKey`) z eduVulcan** — osobny klucz dla każdego dziecka (także dla panelu osobistego). Bez klucza panel nie pobierze danych dziecka; komunikat o wymaganym zalogowaniu/braku danych może oznaczać właśnie brak klucza, a nie błąd logowania.

Agent instalujący panele **musi** przy instalacji:

1. Ustalić klucz każdego dziecka z zalogowanej sesji eduVulcan (np. `api/Context`) albo poprosić o niego użytkownika.
2. Wpisać klucz **wyłącznie po stronie serwera** danego panelu, zastępując placeholder `{{KLUCZ_UCZNIA}}`.
3. **Nigdy** nie wpisywać kluczy do repo, do UI panelu ani do pamięci długoterminowej i nie commitować ich na GitHub.

## Instalacja krok po kroku, bez własnych decyzji

Wykonaj dokładnie w tej kolejności. Niczego nie upraszczaj i nie projektuj od nowa.

1. Najpierw przeprowadź konfigurator poniżej i ustal: dzieci, typ panelu każdej osoby, skalę ocen każdego dziecka, tenant, interwały, powiadomienia.
2. Utwórz po jednym panelu na dziecko i osobę według szablonów z `panels/`. Jeśli masz dostęp do gotowego kodu paneli, kopiuj go 1:1 (klient, serwer, migracje) — jedyne dozwolone zmiany to placeholdery: `{{KLUCZ_UCZNIA}}` na klucz dziecka wyłącznie po stronie serwera oraz lokalne ścieżki zależności scaffoldingu. Żadnych „ulepszeń” ani przepisywania z opisu.
3. Login eduVulcan zapisz tylko w Secure Vault użytkownika. Nie proś o hasło w czacie.
4. Klucze uczniów są obowiązkowe, osobny dla każdego dziecka. Ustal je z zalogowanej sesji (`api/Context`) albo poproś użytkownika. Bez klucza panel nie działa — to nie jest opcjonalne.
5. Zaloguj się do eduVulcan sesją przeglądarki, pobierz pierwsze dane każdego dziecka i zapisz pełną migawkę. Komunikat „wymagane zalogowanie” przed pierwszym zapisem znaczy brak migawki, nie błąd logowania — nie loguj ponownie, dokończ pobieranie i zapis.
6. Średnie pobieraj z eduVulcan, nigdy nie licz sam. Skala punktowa 0–100: średnia ważona w punktach, nigdy nie przeliczaj na 1–6. Średnie muszą trafić do migawki (sekcja średnich przedmiotów), inaczej plan nie pokaże badge'ów.
7. Odświeżanie: tylko nagłówki wiadomości; treść tylko po ikonce odśwież w widoku wiadomości. Start od razu po kliknięciu, priorytet przed monitoringiem, limit pobierania 90 s i zapis częściowy bez kasowania reszty migawki.
8. Monitoring według interwałów z konfiguratora. Frekwencja osobno dla każdego dziecka: dwa sprawdzenia co 5 min od początku każdej lekcji, potem cisza.
9. Powiadomienia tylko o zmianach, każda zmiana raz (rejestr `notifiedKeys`), krótko tekstem, jedna pozycja w linijce, w osobnym wątku powiadomień. Bez duplikatów i podsumowań okresowych.
10. Weryfikacja przed zgłoszeniem „gotowe”: każdy panel pokazuje dane na żywo; w planie lekcji przy przedmiotach są kolorowe badge średnich w prawej kolumnie, w jednej linii, bez napisu „śr.”. Jeśli badge'ów brak: przyczyna jest w danych — sprawdź, czy migawka zawiera średnie i czy zapis był pełny; pobierz średnie z eduVulcan i zapisz ponownie. Nie zgłaszaj gotowości bez badge'ów.
11. Raport końcowy krótko: co działa, co nie, przyczyna.

## Jak użyć (użytkownik)

1. Zainstaluj Muse i załóż konto Meta (e-mailem albo telefonem; Facebook nie jest potrzebny).
2. Wskaż swojemu agentowi Muse to repozytorium i napisz np.:

   > Przeczytaj README z repo `MUSE-EDUVULCAN-PANELS` i zbuduj mi panele eduVulcan według szablonów. Najpierw przeprowadź konfigurator z README.

3. Odpowiedz na pytania konfiguratora (poniżej).
4. Zapisz login eduVulcan tylko przez bezpieczny formularz Secure Vault, gdy agent o to poprosi. **Nigdy nie podawaj hasła w czacie.**
5. Agent tworzy przestrzenie, monitoring w tle i powiadomienia według Twoich odpowiedzi.

Każda osoba (opiekun, dziecko) ma własne konto Muse i własnego agenta. Agent odtwarza panele z tego repo na jej telefonie; panele nie są współdzielone między kontami, tylko odtwarzane z szablonu.

## Konfigurator — agent pyta przed budową

Agent Muse **musi** najpierw zebrać odpowiedzi i dopiero potem tworzyć panele. Pytaj po kolei, krótko, w języku użytkownika:

1. **Ile dzieci** ma obejmować system?
2. Dla każdego dziecka:
   - imię / nazwa wyświetlana w panelu: `{{IMIE_DZIECKA}}`
   - typ placówki: przedszkole / szkoła podstawowa / szkoła ponadpodstawowa
   - klasa lub grupa: `{{KLASA_LUB_GRUPA}}`
   - zakres danych: tylko wejście/wyjście + wiadomości (przedszkole) albo pełny zakres: wiadomości, plan lekcji, frekwencja, oceny, zadania i sprawdziany
3. **Typ panelu** dla każdej osoby, która będzie go używać:
   - **rodzicielski** (opiekun): pełny zakres, odpisywanie na wiadomości, usprawiedliwienia, kasowanie wiadomości,
   - **osobisty** (dziecko): tylko odczyt; bez odpisywania, bez usprawiedliwień, bez kasowania; dziecko widzi wyłącznie własny panel.
4. **Skala ocen** każdego dziecka w wieku szkolnym:
   - tradycyjna **1–6**, albo
   - **punktowa 0–100** ze średnią ważoną w punktach (nie przeliczać na 1–6).
5. **Tenant eduVulcan** (miasto/instancja dziennika): `{{TENANT}}` — agent ustala go z adresu dziennika po zalogowaniu, nie zgaduje.
6. **Interwały monitoringu** (proponowane domyślne, użytkownik może zmienić):
   - wejście/wyjście przedszkolaka: co **5 min** w godzinach placówki w dni robocze,
   - wiadomości: co ok. **15 min**,
   - oceny / zadania / sprawdziany / plan: co ok. **30 min**,
   - frekwencja: osobno dla każdego dziecka według jego planu — **dwa sprawdzenia co 5 min od początku każdej lekcji**, potem cisza do następnej lekcji (nauczyciele wpisują frekwencję na początku lekcji),
   - odświeżanie na żądanie, treści, odpowiedzi, usunięcia i usprawiedliwienia: **od razu po kliknięciu** w panelu (akcja panelu natychmiast uruchamia zadanie agenta pobierające dane z eduVulcan); monitoring co 5 min jest tylko zabezpieczeniem, gdyby zadanie nie wystartowało.
7. **Powiadomienia**: o czym informować (wejście/wyjście, nowa wiadomość, nowa ocena, nieobecność/spóźnienie, nowe zadanie/sprawdzian/kartkówka, zmiana w planie, wysłana odpowiedź, błąd), w jakich godzinach, jakim kanałem. Domyślnie: tylko o zmianach, bez okresowych podsumowań, bez powielania, krótko tekstem.

### Deduplikacja powiadomień (ta sama zmiana tylko raz)

- Monitoring trzyma rejestr `notifiedKeys` w jedynym pliku stanu (`hidden_files/state.json` celu monitoringu); starych plików stanu nie używa.
- Każda zmiana ma stabilny klucz, np. `bartek-exit-2026-12-11-14:22`, `zoska-grade-2026-12-11-hiszpanski-33-poprawa`, `ela-msg-2026-12-11-14:46-grecka-otremba-informacje`.
- Klucz już w rejestrze = zmiana zgłoszona: nie powiadamiać ponownie, nawet gdy migawka panelu jest starsza. Nowe klucze zapisać do rejestru przed zgłoszeniem.
- Jeden kanał wysyłki: powiadomienie tylko w raporcie końcowym zadania, dostawa kieruje je do wątku powiadomień. Agent nie wysyła go dodatkowo sam — to był powód duplikatów.
- Korekta zgłoszonej zmiany to nowy klucz z dopiskiem `-korekta`, zgłaszana raz.

8. **Login eduVulcan i klucze uczniów (oba wymagane)**: jeden login opiekuna zwykle obejmuje wszystkie dzieci; agent prosi o zapisanie go **wyłącznie przez Secure Vault**. Hasła nie wolno przyjmować w czacie, zapisywać w plikach, pamięci ani repo. Dodatkowo każde dziecko ma **własny klucz ucznia (`pupilKey`)**, bez którego jego panel nie działa — agent ustala klucze przy instalacji (patrz sekcja „WYMAGANE przy instalacji: klucze uczniów” na górze README) i wpisuje je wyłącznie po stronie serwera paneli, nigdy do repo.

Po zebraniu odpowiedzi agent podsumowuje konfigurację (bez sekretów) i pyta o potwierdzenie, a potem buduje panele.

## Szablony paneli

W katalogu `panels/`:

- `preschool-parent.md` — panel rodzicielski przedszkolaka: wejście/wyjście + wiadomości.
- `school-parent-grades-1-6.md` — panel rodzicielski dziecka ze skalą ocen 1–6.
- `school-parent-points-0-100.md` — panel rodzicielski dziecka z ocenianiem punktowym 0–100.
- `personal-grades-1-6.md` — panel osobisty dziecka (read-only), skala 1–6.
- `personal-points-0-100.md` — panel osobisty dziecka (read-only), punkty 0–100.

Agent tworzy po jednej przestrzeni na dziecko i osobę: opiekun dostaje panele rodzicielskie wszystkich dzieci, każde dziecko tylko własny panel osobisty. Panele szkolne mają identyczny układ niezależnie od skali ocen; różnią się tylko danymi i formatem średniej.

## Wygląd

Ciemny granat: tło `#0B1424`, karta `#14243A`, chipy `#1B304B`, akcent `#63B8FF`, tekst `#F3F7FC`, muted `#A8B7CA`, błąd `#FF8A80`. Karty 16 px. Małe teksty (tytuły list 14 px, podpisy 12 px), minimalistycznie, bez powielania informacji: liczba nieprzeczytanych tylko jako badge przy zakładce Wiadomości, bez czerwonego banera w nagłówku.

Kolejność zakładek panelu szkolnego: **Frekwencja (pierwsza i domyślna), Wiadomości, Plan lekcji, Oceny, Zadania i sprawdziany**.

## Frekwencja

- Cały dzień lekcji ze statusami; lekcje nieodbyte/niewpisane na szaro. Ikony małe (24–32 px): zielona buźka = obecność, czerwony X = nieobecność.
- Podzakładki Tydzień / Statystyki / Przedmioty. Pasek tygodnia z czerwonymi kropkami pod dniami z nieobecnościami. LEGENDA.
- Statystyki czytelnie: każda liczba w osobnym wierszu z opisem i kolorową kropką (Obecności / Nieobecności / Usprawiedliwione / Spóźnienia / Zwolnienia), nigdy ciąg liczb rozdzielonych ukośnikami ze wspólną legendą.
- Przycisk „Usprawiedliw" tylko w panelach rodzicielskich.

## Plan lekcji

- Podzakładki Plan / Zastępstwa. Pasek tygodnia pon–nie ze skrótem miesiąca (np. GRU), dziś w niebieskim kole, strzałki zmiany tygodnia.
- Niebieskie numery lekcji, przedmiot, godziny, sala. Bieżąca lekcja podświetlona na niebiesko.
- Badge przy lekcji: sprawdzian koralowy `#FF8A80`, kartkówka żółta `#FFD166`, zadanie miętowe `#80CBC4`.
- Średnia przedmiotu: sam kolorowy badge z wartością, bez napisu „śr.", w stałej prawej kolumnie, wszystkie badge wyrównane w pionie.
- Kropeczki pod datą w kalendarzu: czerwona = sprawdzian, żółta = kartkówka, miętowa = zadanie; dzień z kartkówką i sprawdzianem ma dwie kropeczki. Działa też w kolejnych tygodniach.
- Zastępstwo/zmiana w planie: fioletowy pionowy znacznik **⇅** pod datą (pod kropeczkami). Przy lekcji badge ZASTĘPSTWO/Zmiana, stara wartość przekreślona, nowa ze strzałką. Pokazuj wszystkie zmiany: zastępstwa, zmiany sali, przeniesienia, odwołania, zmiany nauczyciela/przedmiotu.
- Dotknięcie dnia z kropeczką pokazuje kartę sprawdzianu/kartkówki/zadania tego dnia, **nawet gdy planu na ten dzień jeszcze nie ma**. Pozycje bez pasującej lekcji dopisywane pod listą lekcji, bez dublowania badge'ów.

## Oceny

- Widok skrócony i szczegółowy identyczny we wszystkich panelach szkolnych: za co ocena (typ + opis), waga, data, nauczyciel, średnia przedmiotu.
- Skala 1–6: średnie w tej skali. Punkty 0–100: średnia ważona w punktach (np. „72,5 pkt"); nigdy nie przeliczaj punktów na skalę 1–6.
- Do średniej wchodzą tylko wpisy liczbowe o wadze >0, niezastąpione poprawą. Symbole (np/NP, nb, bp, +, B, C, x/X, Z/z, A) nie wchodzą, niezależnie od wagi pokazywanej przez dziennik. Zero w skali punktowej wchodzi (chyba że zastąpi je poprawa albo ma wagę 0). Wpisy z sufiksem „p"/„p0" to oceny zastąpione poprawą — liczy się poprawa. Średnia 0 przy przedmiocie bez ocen liczbowych to placeholder — pokaż brak średniej, nie 0.
- „Nowa ocena" tylko z bieżącego tygodnia (poniedziałek–niedziela). Zielone chipy i baner tylko dla nich.

## Zadania i sprawdziany

Filtry, „Nadchodzące (N)", karty z etykietami Dziś/Jutro. Badge z liczbą nowych na przycisku zakładki; znika po otwarciu zakładki. Agent informuje o nowych.

## Wiadomości (panele rodzicielskie)

- Odebrane / Wysłane / Kosz, szukaj, „✎ Napisz", awatary.
- „Odśwież" w skrzynce odbiorczej: pobiera naraz listę + treści wszystkich wiadomości z listy. Otwarcie pokazuje treść od razu (bez komunikatu o zamówieniu pobrania) i oznacza jako przeczytaną także w eduVulcan.
- Odpowiedź: zwykły przycisk „Wyślij", bez dodatkowego potwierdzania. Status „Wysłana" dopiero po weryfikacji, że wiadomość pojawiła się w eduVulcan jako wysłana.
- Kasowanie do Kosza ze statusem usunięcia w eduVulcan i podglądem treści. Usunięta nie wraca przy kolejnych pobraniach.

## Panel przedszkolny

Karta „Dzisiaj" wejście/wyjście, zakładki Wejście/Wyjście, Wiadomości (Odebrane/Kosz). Te same zasady wiadomości co wyżej.

## Monitoring (agent w tle)

Agent ustawia zadanie cykliczne według interwałów z konfiguratora i:

- obsługuje kolejki paneli: odświeżenia (lista wiadomości + treści wszystkich + pozostałe dane, zapis migawki), treści wiadomości, odpowiedzi (wysyłane od razu po „Wyślij", weryfikowane w wysłanych), usunięcia, usprawiedliwienia **tylko utworzone przez opiekuna w panelu**;
- pilnuje zmian: wejście/wyjście, wiadomości, oceny, zadania/sprawdziany, plan, frekwencja według reguły dwóch sprawdzeń na lekcję;
- zapisuje migawki do paneli rodzicielskich i osobistych; oceny szczegółowo (przedmiot, wartość, opis, waga, data, nauczyciel, średnia), plan ze wszystkimi zmianami;
- używa zalogowanej sesji przeglądarki; po wygaśnięciu loguje się ponownie loginem z Secure Vault, bez proszenia o hasło w czacie; jedno krótkie powiadomienie, gdy się nie uda;
- powiadamia tylko o zmianach ustalonych w konfiguratorze, bez okresowych podsumowań i bez powielania; gdy nic się nie zmieniło i kolejki puste — cisza.

Rozwiązania mają być oszczędne: skrypty w tle bez modelu tam, gdzie się da; model głównie przy zmianie/alarmie.

### Priorytet: na żądanie przed monitoringiem

Przeglądarka i sesja eduVulcan są jedne i wspólne dla zadań na żądanie oraz rutynowego monitoringu — zadanie uruchomione wcześniej blokuje późniejsze. Dlatego:

- Kliknięcie „Odśwież” (i treść, odpowiedź, usunięcie, usprawiedliwienie) ma **pierwszeństwo przed rutynowym monitoringiem**. Zadanie panelu startuje od razu, z oznaczeniem PRIORYTET.
- Przebieg monitoringu zaczyna od sprawdzenia kolejek na żądanie, jeszcze przed przeglądarką. Jeśli cokolwiek oczekuje, obsługuje **wyłącznie to** i kończy przebieg; rutynę pomija w całości (wykona ją następny przebieg).
- Rutyna obejmuje tylko sprawdzenia, których termin minął, w jednym krótkim zadaniu przeglądarki (cel: zwolnić przeglądarkę w <5 min). Żadnego pełnego przeglądu wszystkich dzieci co 5 min.
- Przed kolejnym krokiem rutynowym monitoring ponownie sprawdza kolejki; nowe żądanie przerywa rutynę.
- Panel rozróżnia statusy: „W kolejce” (zadanie jeszcze nie ruszyło) i „Pobieram z eduVulcan…” (zadanie ruszyło). Próg uznania żądania za zawieszone: 10 min; świeże żądanie nie jest dublowane ani kasowane.

## Endpointy eduVulcan (sesja zalogowana, nagłówki anty-CSRF jak strona)

Tenant zastąp wartością ustaloną dla użytkownika: `{{TENANT}}`.

- `uczen.eduvulcan.pl/{{TENANT}}/api/Context`, `EwidencjaObecnosci`, `PlanZajec`, `Frekwencja`, `SprawdzianyZadaniaDomowe`
- `wiadomosci.eduvulcan.pl/{{TENANT}}/api/Skrzynki`, `Odebrane`, `WiadomoscSzczegoly` (oznacza wiadomość jako przeczytaną)

Uwaga: regulamin eduVULCAN ogranicza automatyczne pobieranie danych; korzystanie z automatyzacji jest na odpowiedzialność właściciela konta. Agent ma o tym poinformować użytkownika przed uruchomieniem monitoringu.

## Zasady bezpieczeństwa

- Żadnych sekretów w repo, plikach paneli ani pamięci agenta: haseł, loginów, kluczy uczniów, identyfikatorów skrzynek.
- Login tylko przez Secure Vault; klucze uczniów tylko po stronie serwera panelu.
- Panele osobiste dzieci: wyłącznie odczyt, każde dziecko widzi tylko własne dane.
- Nie publikuj paneli publicznym linkiem; dane dzieci zostają na koncie właściciela.

## Licencja

MIT — patrz `LICENSE`.

## Historia zmian

Pełna historia po polsku: [`CHANGELOG.md`](CHANGELOG.md).

## Odświeżanie przyrostowe i średnie (2026-12-11)

- Dotyczy wszystkich profili: rodzicielskich i osobistych.
- Odświeżanie porównuje dane z migawką.
- Pobiera tylko nowe albo zmienione dane.
- Wiadomości z zapisaną treścią nie są otwierane ponownie.
- Średnie są pobierane z eduVulcan.
- Agent nie liczy średnich sam.

## Ujednolicony status odświeżania (2026-12-11)

- Wszystkie panele szkolne (rodzicielskie i osobiste) mają identyczny nagłówek, status odświeżania i układ; jeden panel jest wzorcem dla pozostałych.
- Nagłówek: „Dziennik eduVulcan · ostatnia aktualizacja: DD.MM.RRRR GG:MM”.
- Pod zakładkami, w jednej linii: „Pobrano: DD.MM.RRRR GG:MM” po lewej (data i godzina nie łamią się na dwie linie) i przycisk tekstowy „↻ Odśwież” po prawej — ikona+tekst, identyczny we wszystkich panelach. Nie sama ikona, nie „Stan na …”.
- Status odświeżania: max 2 krótkie linie łącznie, jedna kolumna do lewej, mała czcionka:
  - „⟳ Pobieram… rozpoczęto GG:MM”, albo
  - „◷ W kolejce · zgłoszono GG:MM”.
- Bez akapitów wyjaśniających: żadnych tekstów typu „Tylko nagłówki wiadomości — treść pobierzesz ikoną…”, „Widok odświeży się sam”, „Zadanie priorytetowe czeka na start…”.
- Po błędzie/zawieszeniu: „⚠ Nie udało się odświeżyć” i przycisk „↻ Ponów” w miejscu przycisku Odśwież. Po zakończeniu daty „Pobrano” i „ostatnia aktualizacja” zmieniają się na nowe, a status znika.

## Szybkie pobieranie nagłówków — cel <30 s (2026-12-11)

Diagnoza 2–3 min: odświeżanie to zadanie agenta + jedna wspólna przeglądarka; agent klikał po widokach UI sekcja po sekcji (wiadomości, plan, frekwencja, oceny, zadania), czasem czekał w kolejce za monitoringiem/inne odświeżenie, a mimo „tylko nagłówki” pobierał wszystkie sekcje.

Zasady szybkiej ścieżki:
- Jedno zadanie przeglądarki, bez kolejnych tur; tylko jedno dziecko.
- Dane wywołaniami API w zalogowanej sesji (fetch + nagłówki anty-CSRF strony), nie klikaniem po UI; niezależne wywołania równolegle w jednym skrypcie.
- Treści wiadomości nie są otwierane przy odświeżaniu nagłówków.
- Sekcje świeże w migawce (<30 min: plan, oceny, zadania) są pomijane; pobierane są nagłówki + frekwencja z dziś.
- Migawka zapisywana raz na końcu; zadanie kończy się od razu po zapisie.
- Odświeżanie na żądanie ma pierwszeństwo przed monitoringiem; monitoring ustępuje.
