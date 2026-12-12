# Historia zmian

Wszystkie wpisy po polsku. Data: 2026-12-11, o ile nie zaznaczono inaczej.
## 2026-12-12 — wyczerpująca instrukcja instalacji u nowego użytkownika

- Dodano `docs/INSTALACJA-2026-12-12.md`: instalacja krok po kroku, bez decyzji dla agenta, z fazami, procentami, obowiązkowymi kluczami uczniów, średnimi pobieranymi z eduVulcan i listą weryfikacji na żywo (w tym badge średnich w planie) przed zgłoszeniem gotowości.
- README linkuje do instrukcji na górze.


## 2026-12-11 — wersja początkowa paneli eduVulcan

- Utworzono panele rodzicielskie: panel przedszkolny (wejście/wyjście i wiadomości) oraz panele szkolne (wiadomości, plan, frekwencja, oceny, zadania i sprawdziany).
- Utworzono panele osobiste tylko do odczytu: panele osobiste dzieci, bez odpisywania, usprawiedliwień i kasowania.
- Ustalono jeden login opiekuna dla wszystkich dzieci; login wyłącznie w Secure Vault, nigdy hasło w czacie ani repo.
- Monitoring w tle niezależny od telefonu: wejście/wyjście przedszkolaka co 5 min, wiadomości co ok. 15 min, oceny/zadania/plan co ok. 30 min, kolejki paneli co 5 min.
- Frekwencja dziewczynek: dwa sprawdzenia co 5 min od początku każdej lekcji, osobno według planu każdej, potem cisza do następnej lekcji.
- Powiadomienia tylko o zmianach, krótko tekstem, bez głosówek, bez okresowych podsumowań i bez powielania.

## 2026-12-11 — wiadomości

- Odświeżanie na żądanie w skrzynce odbiorczej: lista i treści wszystkich wiadomości pobierane naraz.
- Otwarcie wiadomości pokazuje treść od razu i oznacza ją jako przeczytaną także w eduVulcan.
- Odpowiedź zwykłym przyciskiem „Wyślij”, bez dodatkowego potwierdzania; status „Wysłana” dopiero po weryfikacji w wysłanych eduVulcan.
- Dodano kasowanie wiadomości i Kosz ze statusem usunięcia oraz podglądem treści.
- Usunięto czerwony baner liczby nieprzeczytanych spod nagłówka; zostaje tylko badge przy zakładce Wiadomości.

## 2026-12-11 — frekwencja, plan i oceny

- Frekwencja jako pierwsza i domyślna zakładka; cały dzień lekcji, nieodbyte/niewpisane na szaro, małe ikony statusów.
- Statystyki frekwencji przebudowano na czytelne wiersze: każda liczba z własnym opisem i kolorową kropką.
- Średnia przedmiotu na planie lekcji jako kolorowy badge bez napisu „śr.”, wyrównany w pionie we wszystkich wierszach.
- Badge zadań na planie: sprawdzian koralowy, kartkówka żółta, zadanie miętowe.
- Kropeczki pod datą w kalendarzu planu za sprawdzian/kartkówkę/zadanie, także w kolejnych tygodniach.
- Dotknięcie dnia z kropeczką pokazuje sprawdzian/kartkówkę/zadanie nawet bez planu na ten dzień.
- Zastępstwa i zmiany w planie oznaczane fioletowym pionowym znacznikiem ⇅ pod datą; przy lekcji stara wartość przekreślona, nowa ze strzałką.
- „Nowa ocena” tylko z bieżącego tygodnia. Szczegóły ocen identyczne we wszystkich panelach szkolnych: za co, waga, data, nauczyciel.
- Skala punktowa 0–100 ze średnią ważoną w punktach, bez przeliczania na 1–6; skala tradycyjna 1–6 jako osobny wariant.
- Do średniej tylko wpisy liczbowe o wadze >0 niezastąpione poprawą; symbole np/nb/bp/+/B/C/x/Z/A poza średnią; zero punktowe wchodzi, o ile nie zastąpi go poprawa.

## 2026-12-11 — standaryzacja i repozytoria

- Panele rodzicielskie i osobiste wyrównano do jednego standardu: układ, kolejność zakładek, czcionki, badge, statystyki.
- Mniejsze teksty w całej aplikacji, wzorzec schludności panelu przedszkolnego.
- Przygotowano prywatne repo rodzinne oraz publiczne repo szablonów bez danych osobowych.
- Dodano szczegółowe README po polsku i niniejszą historię zmian do obu repozytoriów.

- Odświeżanie na żądanie działa od razu po kliknięciu (zadanie agenta z akcji panelu), nie co 5 min.

## 2026-12-11 — priorytet odświeżania na żądanie

- Przyczyna opóźnień: jedna wspólna przeglądarka — żądanie odświeżenia czekało w kolejce za rutynowym zadaniem monitoringu.
- Monitoring zaczyna przebieg od kolejek na żądanie; przy oczekującym żądaniu obsługuje tylko je i pomija rutynę.
- Rutyna tylko dla sprawdzeń po terminie, jedno krótkie zadanie przeglądarki, ponowne sprawdzenie kolejek przed kolejnym krokiem.
- Zadania na żądanie oznaczone PRIORYTET; panel pokazuje „W kolejce” vs „Pobieram z eduVulcan…”.

## 2026-12-11 — odświeżanie przyrostowe
- Wszystkie profile: porównanie z migawką, tylko nowe/zmienione dane.
- Wiadomości z treścią nieotwierane ponownie.
- Średnie pobierane z eduVulcan, nie liczone przez agenta.

## 2026-12-11 — ujednolicony status odświeżania
- Wszystkie panele szkolne identyczne, jeden wzorzec.
- „Pobrano: data godzina” i „ostatnia aktualizacja” w każdym panelu.
- Status w jednej kolumnie, bez rozjeżdżania na dwie kolumny.

## 2026-12-11 — status odświeżania 1:1, max 2 linie

- Panele szkolne rodzicielskie i osobiste ujednolicone 1:1: ten sam przycisk tekstowy „↻ Odśwież” (nie sama ikona), ten sam wiersz „Pobrano: DD.MM.RRRR GG:MM” w jednej linii.
- Status odświeżania skrócony do max 2 krótkich linii; usunięte akapity wyjaśniające („Tylko nagłówki…”, „Widok odświeży się sam”, „Zadanie priorytetowe czeka…”).

## 2026-12-11 — szybkie nagłówki, cel <30 s

- Diagnoza: klikanie po widokach UI sekcja po sekcji + kolejka jednej przeglądarki + pobieranie wszystkich sekcji mimo samych nagłówków.
- Szybka ścieżka: API w zalogowanej sesji, wywołania równolegle, pomijanie sekcji świeżych <30 min, jeden zapis migawki.

## 2026-12-11 — kolejka, pomiary, zapis częściowy, brak mrugania

- Kolejka odświeżania: single-flight dedupe, stany w kolejce/w trakcie/wykonane/częściowe/błąd, pierwszeństwo na żądanie przed monitoringiem.
- Pomiary etapów kolejka/pobieranie/zapis/łącznie liczone w kodzie i pokazywane w statusie; linia czasów zawijana, nieucięta.
- Zapis częściowy po limicie pobierania: scalanie sekcji bez kasowania reszty.
- Odświeżanie pobiera tylko nagłówki wiadomości; treść po ikonce odśwież w widoku wiadomości. Średnie tylko z eduVulcan.
- Badge średniej w jednej linii (nowrap). Brak mrugania: stała wysokość statusu, poprzednie dane zostają, zakładka bez resetu.
- Szablony zanonimizowane: bez danych osobowych, haseł i kluczy.

## 2026-12-11 — deduplikacja powiadomień

- Naprawiono duplikaty powiadomień w wątku „Powiadomienia eduVulcan”: rejestr `notifiedKeys` ze stabilnymi kluczami zmian w jedynym pliku stanu monitoringu, zapis klucza przed zgłoszeniem, jeden kanał wysyłki (raport końcowy zadania, bez dodatkowej wysyłki przez agenta).
- Starsza migawka panelu nie oznacza już „nowej” zmiany; decyduje brak klucza w rejestrze.

## 2026-12-12 — instalacja krok po kroku

- Dodano do README sekcję „Instalacja krok po kroku, bez własnych decyzji”: konfigurator, kopiowanie kodu 1:1, klucze uczniów obowiązkowe, średnie tylko z eduVulcan do migawki.
- Obowiązkowa weryfikacja badge'ów średnich w planie lekcji przed zgłoszeniem gotowości; brak badge'ów = brak średnich w migawce.
