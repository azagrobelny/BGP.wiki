Mechanizm polegający na oznaczeniu prefiksów odpowiednim community  i rozgłoszeniu ich do naszego sąsiada BGP. Po stronie sąsiada, są skonfigurowane polityki, które wydłużą ścieżkę.

Poniżej widzisz wycinek z bazy RIPE, opisujący community wykorzystywane do remote as-path prepend w AS5617.

`remarks: communities for specific link are 5617:ab0x :`

`remarks: x=0 for "do not advertise"; x=1,2,3 for "prepend 1,2,3 times"`

`remarks:`

`remarks: for AS1299 Telia 5617:110x`

`remarks: for AS5511 OpenTransit 5617:120x`

`remarks: for AS16283 Lodman 5617:220x`

`remarks: for AS8664 ICM 5617:240x`


Gdy sąsiad AS5617 rozgłosi prefiks z community 5617:1103 to ścieżka do tego prefiksu zostanie wydłużona o 3 numery AS 5617, ale tylko dla sesji BGP do AS1299. Na pozostałych sesja nie ulegnie zmianie.
Aktualne dane o dostępnych community możesz znaleść w bazie RIR. Dla Europy i Bliskiego Wschodu jest to baza RIPE.
