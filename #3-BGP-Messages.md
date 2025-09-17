Wiadomości BGP
1. Open
2. Update message
3. Notification message
4. Keepalive message

### Open
Gdy zostanie nawiązane połączenie TCP natychmiast jest obie strony przyszłej sesji BGP wysyłają Open message. Wiadomość Open zawiera informacje na temat konfiguracji i możliwości routera wysyłającego wiadomość Open. Gdy router BGP wynegocjuje parametry sesji, wysyła w odpowiedzi wiadomość keepalive i zaczyna wysyłać kopie tablicy BGP.

W wiadomości Open znajdziemy:
* Version – wersja protokołu BGP, obecnie jest to wersja nr 4.
* My AS – Numer AS routera wysyłającego wiadomość Open
* Hold time – maksymalna liczba sekund kiedy sesja może być w stanie Idle zanim zostanie zerwana z powodu timeout. Wybierany jest najmniejszy czas. Minimalna wartość Hold time to 3 sekundy. Wartość 0 oznacza, że sesja nigdy się nie zakończy.
* Identifier –  identyfikator routera nadającego wiadomość Open. Jest to adres IP. Identyfikator jest taki sam dla wszystkich sesji BGP na routerze.
* Par len – a właściwie parameter length. Jest to pole opcjonalne. Wykorzystywane jest do negocjacji autentykacji i innych możliwości związanych z multiprotocol.

### Update message
Wiadomość Update router wysyła gdy nastąpi zmiana w tablicy BGP.
Update message zawiera:

* UR length – unfeasile length, określa wielkość pola withdrawn routes.
* Withdrawn routes – pole zawiera wszystkie prefiksy, które już nie są osiągalne, a zostały wcześniej ogłoszone.
* Path attributes – pole zawiera atrybuty prefiksu tj.: Origin, AS path, Next hop, MED, Local preference i inne.
* NLRI – Network Layer Reachability Information – jest to lista prefiksów.

### Notification message
Wiadomość Notification jest wysyłana gdy powstanie błąd lub nieprawidłowe działanie. Po wysłaniu wiadomości Notification, połączenie TCP jest zrywane.

### Keepalive message
Służy do utrzymywania aktywnej sesji BGP między dwoma sąsiadującymi routerami. Nie zawiera żadnych informacji o trasach — jej jedynym celem jest potwierdzenie, że druga strona nadal działa i połączenie jest aktywne
Domyślne wartości timerów w BGP (np. Cisco IOS):
* Hold Time: 180 sekund
* Keepalive Interval: 60 sekund