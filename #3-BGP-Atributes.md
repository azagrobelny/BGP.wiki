### Podział BGP atrybutów:

1. standardowe (well-known) i niestandardowe, przy czym atrybuty standardowe muszą być rozumiane przez wszystkie implementacje protokołu BGP,
2. obowiązkowe i opcjonalne, przy czym część ze standardowych atrybutów jest obowiązkowa i musi być podana w opisie trasy (ścieżki), natomiast wszystkie atrybuty niestandardowe są opcjonalne,
3. przechodnie i nieprzechodnie, przy czym atrybut przechodni jest przekazywany do innych routerów – wszystkie atrybuty standardowe są przechodnie, natomiast atrybuty opcjonalne mogą być przechodnie (w takim przypadku router przekazuje atrybut do innych routerów sąsiednich, nawet jeżeli interpretacja protokołu BGP tego routera nie implementuje takiego atrybutu) lub nieprzechodnie (w takim przypadku router może zignorować taki atrybut).

### Kolejność wyboru najlepszej trasy BGP w Cisco
1. Najwyższy WEIGHT – lokalny dla routera Cisco, nie propagowany dalej.
2. Najwyższy LOCAL_PREFERENCE – propagowany w obrębie AS.
3. Trasa ogłoszona lokalnie – przez network lub redistribute.
4. Najkrótszy AS_PATH – mniej AS-ów w ścieżce.
5. Najniższy ORIGIN – preferencja: IGP < EGP < Incomplete.
6. Najniższy MED (Multi Exit Discriminator) – tylko między sąsiadami w tym samym AS.
7. Preferuj eBGP nad iBGP – trasy z zewnątrz są bardziej preferowane.
8. Najniższy koszt IGP do NEXT_HOP – czyli najbliższy next-hop.
9. Jeśli włączony BGP Multipath – zainstaluj wiele tras.
10. Starsza ścieżka – trasa otrzymana wcześniej.
11. Najniższy router ID – identyfikator routera BGP.
12. Najniższy adres IP sąsiada – jeśli router ID jest taki sam.


### WEIGHT
Parametr stosowany lokalnie przez router (najczęściej w sieciach Cisco), który określa priorytet trasy. Wyższa wartość wagi oznacza **wyższy **priorytet dla danej ścieżki.

### LOCAL_PREFERENCE 
Określa, którą trasą najlepiej opuścić lokalny system autonomiczny (AS), aby dotrzeć do celu. **Wyższa **wartość Local-Preference oznacza większą preferencję dla danej trasy

### AS_PATH
Lista numerów systemów autonomicznych (AS), przez które przebiega trasa do danego prefiksu. Routery wykorzystują ten atrybut do zapobiegania pętlom routingu, wybierając trasę z najkrótszą (**najmniejszą **liczbą AS) ścieżką

### ORIGIN
(Pochodzenie) – jest to atrybut standardowy i obowiązkowy, którego kod wynosi 1, atrybut ten określa źródło ścieżki i może przyjąć jedną z następujących wartości:
– IGP, czyli pochodzący z wewnątrz danego autonomicznego systemu (AS),
– EGP, czyli otrzymany z EGP (protokołu bramy zewnętrznej),
– niepełny (incomplete), czyli wykrycie trasy BGP nastąpiło przez redystrybucję lub routery statyczne;

### MED
Wartość metryki, która jest używana, gdy AS ma wiele punktów wyjścia do innego AS. Router preferuje trasę z **niższą **wartością MED


