### Podział BGP atrybutów:

1. standardowe (well-known) i niestandardowe, przy czym atrybuty standardowe muszą być rozumiane przez wszystkie implementacje protokołu BGP,
2. obowiązkowe i opcjonalne, przy czym część ze standardowych atrybutów jest obowiązkowa i musi być podana w opisie trasy (ścieżki), natomiast wszystkie atrybuty niestandardowe są opcjonalne,
3. przechodnie i nieprzechodnie, przy czym atrybut przechodni jest przekazywany do innych routerów – wszystkie atrybuty standardowe są przechodnie, natomiast atrybuty opcjonalne mogą być przechodnie (w takim przypadku router przekazuje atrybut do innych routerów sąsiednich, nawet jeżeli interpretacja protokołu BGP tego routera nie implementuje takiego atrybutu) lub nieprzechodnie (w takim przypadku router może zignorować taki atrybut).
