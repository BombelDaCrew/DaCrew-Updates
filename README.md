# DaCrew Help Desk

## DaCrew Help Desk 2.7.5 • Windows x64

**[Pobierz instalator EXE (153,7 MB)](https://github.com/BombelDaCrew/DaCrew-Updates/releases/download/v2.7.5/DaCrew-Setup-BETA-testy-2.7.5-Windows-x64.exe)**

[Instrukcja uruchomienia](https://github.com/BombelDaCrew/DaCrew-Updates/releases/download/v2.7.5/PIERWSZE-URUCHOMIENIE.txt) · [Podręcznik AI](https://github.com/BombelDaCrew/DaCrew-Updates/releases/download/v2.7.5/DaCrew-AI-Instrukcja.txt)

### Studio, misje i pilotaż magazynu
- W Studio LIVE porównaj pominięte momenty z ręcznymi shotami po transmisji. Sam wybierasz, czy zastosować proponowany próg.
- W kalkulatorze multistreamingu sprawdź enkodery H.264 i opcjonalnie zmierz upload. Test wysyła do Cloudflare do 3 MiB losowych danych. Nie uruchamia transmisji.
- W Connect otwórz DaCrew Cloud → Misje CP. Postępy są obliczane z zarejestrowanych transmisji. Wspólny dzień w ekipie nie wymaga jednoczesnego nadawania.
- W Overlay Studio zapiszesz konfigurację w profilu i sprawdzisz koszt generowania SVG. Pliki graficzne, lokalne multimedia i fonty wymagają ponownego podłączenia na drugim komputerze.
- W historii współpracy możesz złożyć propozycję zmiany warunków. Nie zmienia ona automatycznie budżetu.
- Magazyn plików jest w zamkniętym pilotażu i wymaga połączenia z serwerem. Transfery użytkowników i publiczne linki nie zostały uruchomione. Aplikacja nie wysyła automatycznie Twoich nagrań.

[Connect na DaCrew.pl](https://dacrew.pl/connect/)

### Konto DaCrew przed połączeniem platform

- **Masz dostęp z 2.4.x?** Jeśli nie masz jeszcze hasła DaCrew, [ustaw je na stronie](https://dacrew.pl/odzyskaj/?v=kod2) na tym samym adresie e-mail co wcześniejsze logowanie przez Twitch. Wpisz jednorazowy kod z najnowszej wiadomości. Zachowaj istniejące konto.
- **Pierwszy raz w DaCrew?** [Załóż konto](https://dacrew.pl/rejestracja/), potwierdź adres e-mail w tej samej przeglądarce i dokończ rejestrację. Do pełnego studia potrzebujesz aktywnej licencji i połączonego Twitcha. Kod dostępu do bety możesz wykorzystać w [Moje konto → Dostęp](https://dacrew.pl/konto/#dostep). Demo działa offline bez logowania.
- Zrób kopię profilu, zamknij DaCrew również w zasobniku i zainstaluj na tym samym koncie Windows. Zaloguj się e-mailem i hasłem DaCrew. Na prywatnym komputerze możesz zapamiętać urządzenie. Jeśli masz skonfigurowany Authenticator, zachowaj do niego dostęp.
- W zakładce **Konta** sprawdź kanał przed połączeniem. Platformy pozostają przypisane po wylogowaniu. Błędne przypisanie może zwolnić administrator. Logowanie do Connect pozostaje oddzielne.
- Etykiety menu i nagłówki kategorii są widoczne również po odsunięciu kursora. Dostęp do urządzeń i aktywacji znajdziesz na stronie swojego konta.

Aktualizacja jest ręczna. Instalator **nie ma podpisu Authenticode**. Windows może wyświetlić ostrzeżenie o nieznanym wydawcy. Nie wyłączaj zabezpieczeń. Aplikacja weryfikuje manifest podpisany kluczem DaCrew.

SHA-256 instalatora

`725eb8112947cdaab5c15843ea714e104a5cc140a11df671a3f5b0571a0f63ff`

### Transmisja i prywatność

Podczas transmisji każdy nowy SHOT, również automatyczny, zleca utworzenie publicznego klipu na Twitchu. Przed włączeniem nasłuchu sprawdź **Shoty → Reguły i skrót**. Jeśli chcesz korzystać wyłącznie z przycisków i skrótu, wybierz **Tylko ręczne → Zapisz reguły**. Wcześniejsze prywatne znaczniki nie są publikowane.

- **Shoty** łączą klipy, montaż, publikacje, Twitch i VOD. Po włączeniu nasłuchu program osobno sprawdza potwierdzenie Twitcha i zapis lokalny. Sprawdź uprawnienie `clips:edit` oraz możliwość tworzenia klipów na kanale. Do MP4 włącz bufor powtórek OBS lub archiwizację VOD. Odrzucenie lokalnej kopii nie usuwa publicznego klipu.
- **Reguły i skrót** pozwalają wybrać klawisze, komendę `!shot`, uprawnienia widzów i reakcje czatu lub streamera. Wyłączenie samych reakcji pozostawia komendy. Sprawdź czas pomijania początku transmisji.
- **Pulpit i widok kompaktowy** mają szybki dostęp do reżyserki, kontroli transmisji i głośności wybranego źródła OBS. Pilot w telefonie ma pięć zakładek. Korzystaj z niego tylko w zaufanej sieci lokalnej. HTTP nie szyfruje ruchu.
- **Społeczność** pozwala wpisać osobno pytanie i 2–5 odpowiedzi do ankiety. W **Statystyki → Transmisje live** porównasz 20 wskaźników z czasu działania studia. Część pomiarów wymaga dodatkowych uprawnień.
- **Logi i raport** zawierają pole „Co nie działa?” przed zapisem raportu JSON lub dziennika TXT. Sprawdź treść przed udostępnieniem. Raport zostaje na komputerze.
