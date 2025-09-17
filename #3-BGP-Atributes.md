### Podział BGP atrybutów:

1. standardowe (well-known) i niestandardowe, przy czym atrybuty standardowe muszą być rozumiane przez wszystkie implementacje protokołu BGP,
2. obowiązkowe i opcjonalne, przy czym część ze standardowych atrybutów jest obowiązkowa i musi być podana w opisie trasy (ścieżki), natomiast wszystkie atrybuty niestandardowe są opcjonalne,
3. przechodnie i nieprzechodnie, przy czym atrybut przechodni jest przekazywany do innych routerów – wszystkie atrybuty standardowe są przechodnie, natomiast atrybuty opcjonalne mogą być przechodnie (w takim przypadku router przekazuje atrybut do innych routerów sąsiednich, nawet jeżeli interpretacja protokołu BGP tego routera nie implementuje takiego atrybutu) lub nieprzechodnie (w takim przypadku router może zignorować taki atrybut).

Kolejność wyboru najlepszej trasy BGP w Cisco

1. Kolejność wyboru najlepszej trasy BGP w Cisco
2. Najwyższy WEIGHT – lokalny dla routera Cisco, nie propagowany dalej.
3. Najwyższy LOCAL_PREFERENCE – propagowany w obrębie AS.
4. Trasa ogłoszona lokalnie – przez network lub redistribute.
5. Najkrótszy AS_PATH – mniej AS-ów w ścieżce.
6. Najniższy ORIGIN – preferencja: IGP < EGP < Incomplete.
7. Najniższy MED (Multi Exit Discriminator) – tylko między sąsiadami w tym samym AS.
8. Preferuj eBGP nad iBGP – trasy z zewnątrz są bardziej preferowane.
9. Najniższy koszt IGP do NEXT_HOP – czyli najbliższy next-hop.
10. Jeśli włączony BGP Multipath – zainstaluj wiele tras.
11. Starsza ścieżka – trasa otrzymana wcześniej.
12. Najniższy router ID – identyfikator routera BGP.
13. Najniższy adres IP sąsiada – jeśli router ID jest taki sam.