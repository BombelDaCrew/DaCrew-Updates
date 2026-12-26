# DaCrew Help Desk

## DaCrew Help Desk 2.6.5 • Windows x64

**[Pobierz instalator EXE (153,7 MB)](https://github.com/BombelDaCrew/DaCrew-Updates/releases/download/v2.6.5/DaCrew-Setup-BETA-testy-2.6.5-Windows-x64.exe)**

[Instrukcja uruchomienia](https://github.com/BombelDaCrew/DaCrew-Updates/releases/download/v2.6.5/PIERWSZE-URUCHOMIENIE.txt) · [Podręcznik AI](https://github.com/BombelDaCrew/DaCrew-Updates/releases/download/v2.6.5/DaCrew-AI-Instrukcja.txt)

### Nowości w 2.6.5

- **Connect** · obserwowanie także starszych widocznych profili z potwierdzonym Twitchem, odczyt stanu po zapisie, odpowiedzi, wzmianki @nick, serca przy komentarzach i przypinanie wpisu na własnej tablicy.
- **DaCrew Passport** · własne tło, opis, gry, link, odznaki i eksport PNG. Historia powiadomień na tym urządzeniu z opcjonalnymi dźwiękami dla poszczególnych kategorii.
- **Control Center** · lista rang zespołowych w Connect pobierana z panelu. Nadanie uprawnień wymaga powiązanego konta, potwierdzenia właściciela i MFA. Statystyki infrastruktury bez danych logowania.
- **Crew Point** · serie dni, zmienny cel tygodnia, wspólny cel społeczności, odznaka za 5 godzin sezonu i planowanie weekendów z premią za zatwierdzone kwadranse.
- **Studio LIVE** · osobne pomiary strat OBS, kalkulator pasma dla kilku wyjść i dobór momentów z uwzględnieniem ocen własnych shotów po włączeniu dopasowania. Menu z kolejnością sekcji i ulubionymi.
- **YouTube** · sprawdzanie zapisanej sesji i obsługa polskich znaków w nazwie kanału. Pierwsze logowanie wykonujesz w oddzielnym oknie Chrome lub Edge.

### Konto DaCrew przed połączeniem platform

- **Masz dostęp z 2.4.x?** Jeśli nie masz jeszcze hasła DaCrew, [ustaw je na stronie](https://dacrew.pl/odzyskaj/?v=kod2) na tym samym adresie e-mail co wcześniejsze logowanie przez Twitch. Wpisz jednorazowy kod z najnowszej wiadomości. Zachowaj istniejące konto.
- **Pierwszy raz w DaCrew?** [Załóż konto](https://dacrew.pl/rejestracja/), potwierdź adres e-mail w tej samej przeglądarce i dokończ rejestrację. Do pełnego studia potrzebujesz aktywnej licencji i połączonego Twitcha. Kod dostępu do bety możesz wykorzystać w [Moje konto → Dostęp](https://dacrew.pl/konto/#dostep). Demo działa offline bez logowania.
- Zrób kopię profilu, zamknij DaCrew również w zasobniku i zainstaluj na tym samym koncie Windows. Zaloguj się e-mailem i hasłem DaCrew. Na prywatnym komputerze możesz zapamiętać urządzenie. Jeśli masz skonfigurowany Authenticator, zachowaj do niego dostęp.
- W zakładce **Konta** sprawdź kanał przed połączeniem. Platformy pozostają przypisane po wylogowaniu. Błędne przypisanie może zwolnić administrator. Logowanie do Connect pozostaje oddzielne.
- Etykiety menu i nagłówki kategorii są widoczne również po odsunięciu kursora. Dostęp do urządzeń i aktywacji znajdziesz na stronie swojego konta.

Aktualizacja jest ręczna. Instalator **nie ma podpisu Authenticode**. Windows może wyświetlić ostrzeżenie o nieznanym wydawcy. Nie wyłączaj zabezpieczeń. Aplikacja weryfikuje manifest podpisany kluczem DaCrew.

SHA-256 instalatora

`40efef88556340d3f40ff4f193a256cc1bda6ddc1582883be298f6facc7b15d2`

### Transmisja i prywatność

Podczas transmisji każdy nowy SHOT, również automatyczny, zleca utworzenie publicznego klipu na Twitchu. Przed włączeniem nasłuchu sprawdź **Shoty → Reguły i skrót**. Jeśli chcesz korzystać wyłącznie z przycisków i skrótu, wybierz **Tylko ręczne → Zapisz reguły**. Wcześniejsze prywatne znaczniki nie są publikowane.

- **Shoty** łączą klipy, montaż, publikacje, Twitch i VOD. Po włączeniu nasłuchu program osobno sprawdza potwierdzenie Twitcha i zapis lokalny. Sprawdź uprawnienie `clips:edit` oraz możliwość tworzenia klipów na kanale. Do MP4 włącz bufor powtórek OBS lub archiwizację VOD. Odrzucenie lokalnej kopii nie usuwa publicznego klipu.
- **Reguły i skrót** pozwalają wybrać klawisze, komendę `!shot`, uprawnienia widzów i reakcje czatu lub streamera. Wyłączenie samych reakcji pozostawia komendy. Sprawdź czas pomijania początku transmisji.
- **Pulpit i widok kompaktowy** mają szybki dostęp do reżyserki, kontroli transmisji i głośności wybranego źródła OBS. Pilot w telefonie ma pięć zakładek. Korzystaj z niego tylko w zaufanej sieci lokalnej. HTTP nie szyfruje ruchu.
- **Społeczność** pozwala wpisać osobno pytanie i 2–5 odpowiedzi do ankiety. W **Statystyki → Transmisje live** porównasz 20 wskaźników z czasu działania studia. Część pomiarów wymaga dodatkowych uprawnień.
- **Logi i raport** zawierają pole „Co nie działa?” przed zapisem raportu JSON lub dziennika TXT. Sprawdź treść przed udostępnieniem. Raport zostaje na komputerze.
