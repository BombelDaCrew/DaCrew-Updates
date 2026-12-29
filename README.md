# DaCrew Help Desk

## DaCrew Help Desk 2.7.8 • Windows x64

**[Pobierz instalator EXE (153,8 MB)](https://github.com/BombelDaCrew/DaCrew-Updates/releases/download/v2.7.8/DaCrew-Setup-BETA-testy-2.7.8-Windows-x64.exe)**

### Studio LIVE i centrum współprac

- Sześć sekcji menu i szybkie wyszukiwanie Ctrl+K. Na pulpicie powtórka obok SHOT. Widok scen, źródeł, miksera i wyjścia korzysta z OBS.
- Zgłoszenia kampanii z potwierdzeniem decyzji, kolejnym krokiem i oddzielnymi rozmowami firmy oraz twórcy z DaCrew.
- Dobór twórców w kampaniach. Ustaw zakresy statystyk, zaznacz profile i wyślij zaproszenia. Decyzję o zgłoszeniu podejmuje twórca.
- Poprawione wejście do Control Center, licznik powiadomień, awatary w oknach rozmów i dotyk na mobilnym Decku.
- Wybór mikrofonu i próba komendy. Ulepszone wykrywanie hasła w sąsiednich fragmentach mowy.
- Logowanie Twitch i YouTube w przeglądarce systemowej. Google może wymagać ponownej zgody na przesyłanie filmów.
- Zawiera też zmiany od 2.7.6, w tym okna rozmów, porównywanie wykrywania zgonów, historię sesji i diagnostykę.

Testy automatyczne korzystały z danych syntetycznych. Przed transmisją sprawdź mikrofon, uprawnienia i połączenia z własnymi kontami.

[Connect na DaCrew.pl](https://dacrew.pl/connect/)

### Konto DaCrew przed połączeniem platform

- **Masz dostęp z 2.4.x?** Jeśli nie masz jeszcze hasła DaCrew, [ustaw je na stronie](https://dacrew.pl/odzyskaj/?v=kod2) na tym samym adresie e-mail co wcześniejsze logowanie przez Twitch. Wpisz jednorazowy kod z najnowszej wiadomości. Zachowaj istniejące konto.
- **Pierwszy raz w DaCrew?** [Załóż konto](https://dacrew.pl/rejestracja/), potwierdź adres e-mail w tej samej przeglądarce i dokończ rejestrację. Do pełnego studia potrzebujesz aktywnej licencji i połączonego Twitcha. Kod dostępu do bety możesz wykorzystać w [Moje konto → Dostęp](https://dacrew.pl/konto/#dostep). Demo działa offline bez logowania.
- Zrób kopię profilu, zamknij DaCrew również w zasobniku i zainstaluj na tym samym koncie Windows. Zaloguj się e-mailem i hasłem DaCrew. Na prywatnym komputerze możesz zapamiętać urządzenie. Jeśli masz skonfigurowany Authenticator, zachowaj do niego dostęp.
- W zakładce **Konta** sprawdź kanał przed połączeniem. Platformy pozostają przypisane po wylogowaniu. Błędne przypisanie może zwolnić administrator. Logowanie do Connect pozostaje oddzielne.
- Etykiety menu i nagłówki kategorii są widoczne również po odsunięciu kursora. Dostęp do urządzeń i aktywacji znajdziesz na stronie swojego konta.

Aktualizacja jest ręczna. Instalator **nie ma podpisu Authenticode**. Windows może wyświetlić ostrzeżenie o nieznanym wydawcy. Nie wyłączaj zabezpieczeń. Aplikacja weryfikuje manifest podpisany kluczem DaCrew.

SHA-256 instalatora

`97e22144eb9b24a60d196a21fde7c2a0076c5b4cfc27ff4affeb7b770c206c1e`

### Transmisja i prywatność

Podczas transmisji każdy nowy SHOT, również automatyczny, zleca utworzenie publicznego klipu na Twitchu. Przed włączeniem nasłuchu sprawdź **Shoty → Reguły i skrót**. Jeśli chcesz korzystać wyłącznie z przycisków i skrótu, wybierz **Tylko ręczne → Zapisz reguły**. Wcześniejsze prywatne znaczniki nie są publikowane.

- **Shoty** łączą klipy, montaż, publikacje, Twitch i VOD. Po włączeniu nasłuchu program osobno sprawdza potwierdzenie Twitcha i zapis lokalny. Sprawdź uprawnienie `clips:edit` oraz możliwość tworzenia klipów na kanale. Do MP4 włącz bufor powtórek OBS lub archiwizację VOD. Odrzucenie lokalnej kopii nie usuwa publicznego klipu.
- **Reguły i skrót** pozwalają wybrać klawisze, komendę `!shot`, uprawnienia widzów i reakcje czatu lub streamera. Wyłączenie samych reakcji pozostawia komendy. Sprawdź czas pomijania początku transmisji.
- **Pulpit i widok kompaktowy** mają szybki dostęp do reżyserki, kontroli transmisji i głośności wybranego źródła OBS. Pilot w telefonie ma pięć zakładek. Korzystaj z niego tylko w zaufanej sieci lokalnej. HTTP nie szyfruje ruchu.
- **Społeczność** pozwala wpisać osobno pytanie i 2–5 odpowiedzi do ankiety. W **Statystyki → Transmisje live** porównasz 20 wskaźników z czasu działania studia. Część pomiarów wymaga dodatkowych uprawnień.
- **Logi i raport** zawierają pole „Co nie działa?” przed zapisem raportu JSON lub dziennika TXT. Sprawdź treść przed udostępnieniem. Raport zostaje na komputerze.
