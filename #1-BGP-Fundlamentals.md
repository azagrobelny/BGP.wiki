* Protokół BGP (Border Gateway Protocol) jest zewnętrznym protokołem trasowania
* Obecna wersja 4
* Używa tcp-179 do komunikacji
* Opisany w RFC 1771 i RFC 4271
* Routery pracujące na protokole BGP wymieniają pełną tablicę trasowania jedynie podczas początkowej sesji BGP (każdy router posiada swoją własną tablicę BGP), a każda zmiana topologii sieci powoduje wysłanie zawiadomienia o aktualizacji.
* każdy zestaw tras routingu przesyłany protokołem BGP jest opisywany zestawem atrybutów. Atrybuty przesyłane są w komunikatach aktualizacyjnych (UPDATE)