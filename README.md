# DaCrew Help Desk

## DaCrew Help Desk 2.4.1 • Windows x64

**[Pobierz jeden instalator EXE (153,5 MB)](https://github.com/BombelDaCrew/DaCrew-Updates/releases/download/v2.4.1/DaCrew-Setup-BETA-testy-2.4.1-Windows-x64.exe)**

[Instrukcja uruchomienia](https://github.com/BombelDaCrew/DaCrew-Updates/releases/download/v2.4.1/PIERWSZE-URUCHOMIENIE.txt) · [Podręcznik](https://github.com/BombelDaCrew/DaCrew-Updates/releases/download/v2.4.1/DaCrew-AI-Instrukcja.txt)

**Poprawka logowania.** W wersji 2.4.0 ekran startowy nie reagował na kliknięcia. Zamknij DaCrew i uruchom instalator 2.4.1 na tym samym koncie Windows. Nie odinstalowuj programu. Po aktualizacji wybierz „Zaloguj przez Twitch”.

Jeśli nie masz aktywnej licencji, poproś o zaproszenie na [Twitchu Bombel_DaCrew](https://www.twitch.tv/Bombel_DaCrew). Stare kody sprzed wersji 2.4.0 nie działają.

### Aktywacja przez Twitch

Zamknij program również w zasobniku. Zachowaj kopię swojego profilu. Zainstaluj aktualizację na tym samym koncie Windows.
1. Wybierz „Zaloguj przez Twitch”. Dokończ logowanie w domyślnej przeglądarce. Użyj tego samego konta w DaCrew i w Connect. Potwierdzenie uprawnień do obsługi transmisji w zakładce Konta jest osobnym krokiem.
2. Przy pierwszej aktywacji użytkownik wkleja jednorazowy klucz DC-… otrzymany prywatnie od twórcy. Kody i przepustki z poprzednich wydań przestały działać w tej wersji. Twórcę znajdziesz na twitch.tv/Bombel_DaCrew. Nie wysyłaj kluczy w raporcie ani na czacie.
3. Na swoim komputerze możesz zaznaczyć „Zaufaj temu urządzeniu” i ustawić własny czterocyfrowy PIN. Pięć błędnych prób usuwa lokalną sesję. Przy problemach zaloguj się ponownie przez Twitch. „Wyloguj i zapomnij urządzenie” usuwa zapamiętane logowanie, nie zwalnia miejsca w licencji.
4. Na zaufanym urządzeniu, gdy serwer jest niedostępny, podpisane potwierdzenie działa maksymalnie 48 godzin od ostatniej weryfikacji, do końca ważności licencji. Funkcje transmisji wymagają połączenia z Twitch. Blokada online działa przy następnej kontroli, zwykle w ciągu czterech minut. Po cofnięciu licencji program się zamknie.
5. Supabase weryfikuje tożsamość Twitch. Rejestr licencji obejmuje ID użytkownika, nazwę, uprawnienia, losowy identyfikator instalacji oraz czas aktywacji i kontroli. Historia zdarzeń jest czyszczona przy logowaniu po 90 dniach. Aktywacja nie wysyła nagrań ani zawartości czatu.
6. Właściciel loguje się przez Twitch i potwierdza drugi składnik przy użyciu aplikacji uwierzytelniającej. Pierwszą konfigurację wykonaj poza transmisją. Po połączeniu Connect otwórz Panel administracyjny → Klucze i sesje. Wpisz nazwę i najlepiej liczbowe ID Twitch, wybierz typ, liczbę godzin i urządzeń. Nowy klucz jest widoczny przez 90 sekund. Przekaż go odbiorcy prywatnie. Bez wskazania ID pierwsze konto używające klucza uzyska licencję.

Manifest aktualizacji jest podpisany kluczem DaCrew. Instalator nie ma podpisu Authenticode i Windows może wyświetlić ostrzeżenie.

SHA-256 instalatora

`57930ec807ea3159e15a649c83970d11c9f8996a668b66d5438dc58943580243`

### Transmisja i prywatność

Podczas transmisji każdy nowy SHOT, również automatyczny, zleca utworzenie publicznego klipu na Twitchu. Przed włączeniem nasłuchu sprawdź **Shoty → Reguły i skrót**. Jeśli chcesz korzystać wyłącznie z przycisków i skrótu, wybierz **Tylko ręczne → Zapisz reguły**. Wcześniejsze prywatne znaczniki nie są publikowane.

- **Shoty** łączą klipy, montaż, publikacje, Twitch i VOD. Po włączeniu nasłuchu program osobno sprawdza potwierdzenie Twitcha i zapis lokalny. Sprawdź uprawnienie `clips:edit` oraz możliwość tworzenia klipów na kanale. Do MP4 włącz bufor powtórek OBS lub archiwizację VOD. Odrzucenie lokalnej kopii nie usuwa publicznego klipu.
- **Reguły i skrót** pozwalają wybrać klawisze, komendę `!shot`, uprawnienia widzów i reakcje czatu lub streamera. Wyłączenie samych reakcji pozostawia komendy. Sprawdź czas pomijania początku transmisji.
- **Pulpit i widok kompaktowy** mają szybki dostęp do reżyserki, kontroli transmisji i głośności wybranego źródła OBS. Pilot w telefonie ma pięć zakładek. Korzystaj z niego tylko w zaufanej sieci lokalnej. HTTP nie szyfruje ruchu.
- **Społeczność** pozwala wpisać osobno pytanie i 2–5 odpowiedzi do ankiety. W **Statystyki → Transmisje live** porównasz 20 wskaźników z czasu działania studia. Część pomiarów wymaga dodatkowych uprawnień.
- **Logi i raport** zawierają pole „Co nie działa?” przed zapisem raportu JSON lub dziennika TXT. Sprawdź treść przed udostępnieniem. Raport zostaje na komputerze.
