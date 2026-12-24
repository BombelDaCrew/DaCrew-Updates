# DaCrew Help Desk

## DaCrew Help Desk 2.4.4 • Windows x64

**[Pobierz jeden instalator EXE (153,5 MB)](https://github.com/BombelDaCrew/DaCrew-Updates/releases/download/v2.4.4/DaCrew-Setup-BETA-testy-2.4.4-Windows-x64.exe)**

[Instrukcja uruchomienia](https://github.com/BombelDaCrew/DaCrew-Updates/releases/download/v2.4.4/PIERWSZE-URUCHOMIENIE.txt) · [Podręcznik](https://github.com/BombelDaCrew/DaCrew-Updates/releases/download/v2.4.4/DaCrew-AI-Instrukcja.txt)

### Wracaj do studia po restarcie

Zamknij DaCrew również w zasobniku. Zainstaluj aktualizację na tym samym koncie Windows. Jeżeli poprzednia wersja nie zapisała sesji, zaloguj się raz i pozostaw zaznaczone **Zaufaj temu urządzeniu**. Na wspólnym komputerze wyłącz tę opcję. Wybrany PIN nadal obowiązuje. Dostęp do panelu administracyjnego po wznowieniu wymaga potwierdzenia w aplikacji Authenticator.

- **Ustawienia → Ogólne** pozwalają wylogować się z DaCrew i zapomnieć urządzenie.
- **Socjalna → Mój profil → Wyloguj Connect** rozłącza zapamiętany czat. Connect po pierwszym połączeniu sam wznawia sesję właściwego konta.
- **Socjalna → Wszyscy użytkownicy** zawiera profile uczestników Connect. Kliknij kartę lub nick w rozmowie, żeby porównać wyniki, napisać wiadomość prywatną albo dodać znajomego.
- **Ranking miesięczny** uwzględnia średnią widownię oraz czas streamowania. Wybierz **Dołącz i udostępnij wyniki**. Klasyfikacja zaczyna się po 15 minutach pomiarów Twitcha przy aktywnym DaCrew i Connect. Możesz przeglądać 12 miesięcy. Wyłączenie udziału ukrywa wyniki i zatrzymuje pomiar.
- **Osiągnięcia** obejmują 144 cele na sześciu poziomach trudności. Zdobądź do 48 odznak i przypnij trzy do profilu.

Do pełnego studia są potrzebne aktywna licencja i powiązane konto Twitch. Bez konta możesz wybrać **Wypróbuj wersję demonstracyjną**. Dostawca logowania może wymagać ponownej autoryzacji po wygaśnięciu lub cofnięciu uprawnień.

Manifest aktualizacji jest podpisany kluczem DaCrew. Instalator nie ma podpisu Authenticode i Windows może wyświetlić ostrzeżenie.

SHA-256 instalatora

`1e3bd7cf66ad8e3c6771270c1b2a42f0c9e73d513cf1d05f09bac4262bcefa46`

### Transmisja i prywatność

Podczas transmisji każdy nowy SHOT, również automatyczny, zleca utworzenie publicznego klipu na Twitchu. Przed włączeniem nasłuchu sprawdź **Shoty → Reguły i skrót**. Jeśli chcesz korzystać wyłącznie z przycisków i skrótu, wybierz **Tylko ręczne → Zapisz reguły**. Wcześniejsze prywatne znaczniki nie są publikowane.

- **Shoty** łączą klipy, montaż, publikacje, Twitch i VOD. Po włączeniu nasłuchu program osobno sprawdza potwierdzenie Twitcha i zapis lokalny. Sprawdź uprawnienie `clips:edit` oraz możliwość tworzenia klipów na kanale. Do MP4 włącz bufor powtórek OBS lub archiwizację VOD. Odrzucenie lokalnej kopii nie usuwa publicznego klipu.
- **Reguły i skrót** pozwalają wybrać klawisze, komendę `!shot`, uprawnienia widzów i reakcje czatu lub streamera. Wyłączenie samych reakcji pozostawia komendy. Sprawdź czas pomijania początku transmisji.
- **Pulpit i widok kompaktowy** mają szybki dostęp do reżyserki, kontroli transmisji i głośności wybranego źródła OBS. Pilot w telefonie ma pięć zakładek. Korzystaj z niego tylko w zaufanej sieci lokalnej. HTTP nie szyfruje ruchu.
- **Społeczność** pozwala wpisać osobno pytanie i 2–5 odpowiedzi do ankiety. W **Statystyki → Transmisje live** porównasz 20 wskaźników z czasu działania studia. Część pomiarów wymaga dodatkowych uprawnień.
- **Logi i raport** zawierają pole „Co nie działa?” przed zapisem raportu JSON lub dziennika TXT. Sprawdź treść przed udostępnieniem. Raport zostaje na komputerze.
