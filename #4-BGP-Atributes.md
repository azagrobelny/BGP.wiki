### Podział BGP atrybutów:

1. Well-known mandatory – atrybuty, które muszą być wspierane przez wszystkie implementacje BGP i muszą być obecne w wymianie informacji między  sąsiadami eBGP i iBGP. 
2. Well-known discretionary – atrybuty, które muszą być wspierane przez wszystkie implementacje BGP, ale ich wymiana między sąsiadami BGP nie jest obowiązkowa.
3. Optional transitive – nie muszą być wspierane przez wszystkie implementacje BGP, ale muszę być przekazywane pomiędzy sąsiadami BGP. Nie mogą zostać usunięte.
4. Optional non-transitive – nie muszę być wspierane przez wszystkie implementacje BGP i są ignorowane oraz nie przekazywane pomiędzy sąsiadami BGP.

### Kolejność wyboru trasy
<img width="492" height="805" alt="obraz" src="https://github.com/user-attachments/assets/97eef241-77a4-47b4-9ce0-5535ff43f461" />

### Tablica routingu a wybór trasy 
<img width="814" height="513" alt="obraz" src="https://github.com/user-attachments/assets/c3ac7e72-75e1-4d1b-b8b2-93bc23f926e8" />



### WEIGHT
Parametr stosowany lokalnie przez router (najczęściej w sieciach Cisco), który określa priorytet trasy. Wyższa wartość wagi oznacza **wyższy** priorytet dla danej ścieżki.

### LOCAL_PREFERENCE 
Określa, którą trasą najlepiej opuścić lokalny system autonomiczny (AS), aby dotrzeć do celu. Wyższa wartość Local-Preference oznacza większą preferencję dla danej trasy

### AS_PATH
Lista numerów systemów autonomicznych (AS), przez które przebiega trasa do danego prefiksu. Routery wykorzystują ten atrybut do zapobiegania pętlom routingu, wybierając trasę z najkrótszą (najmniejszą liczbą AS) ścieżką

### ORIGIN
(Pochodzenie) – jest to atrybut standardowy i obowiązkowy, którego kod wynosi 1, atrybut ten określa źródło ścieżki i może przyjąć jedną z następujących wartości:
– IGP, czyli pochodzący z wewnątrz danego autonomicznego systemu (AS),
– EGP, czyli otrzymany z EGP (protokołu bramy zewnętrznej),
– niepełny (incomplete), czyli wykrycie trasy BGP nastąpiło przez redystrybucję lub routery statyczne;

### MED
Wartość metryki, która jest używana, gdy AS ma wiele punktów wyjścia do innego AS. Router preferuje trasę z niższą wartością MED



