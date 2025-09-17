<img width="592" height="333" alt="obraz" src="https://github.com/user-attachments/assets/c93d96ed-f3c8-4dac-8637-6de4ed8e3743" />

**Stany sąsiectwa:**
1. Idle
2. Connect
3. Active
4. OpenSent
5. OpenConfirm
6. Established

### **IDLE**

Jest to pierwszy stan. W stanie Idle BGP odrzuca wszystkie przychodzące połączenia BGP. Oczekuje na “Start Event”. Start Event to np.: reset ustanowionej sesji lub dodanie nowej sesji. Kiedy nastąpi “Start Event” następuje przydzielenie zasobów dla sesji, resetuje się licznik ConnectRetry i jest inicjowane połączenie TCP z sąsiadem BGP. W stanie IDLE router nasłuchuje połączeń od routera sąsiedniego, który może próbować ustanowić sesję BGP. Gdy połączenie TCP zostanie ustanowione, wtedy BGP przechodzi do następnego stanu. W przypadku braku połączenia TCP, sesja pozostaje w stanie IDLE.

### **CONNECT**

W stanie CONNECT BGP czeka na zakończenie TCP three-way handshake. Kiedy TCP 3-way handshake zakończy się sukcesem, BGP przechodzi do stanu OpenSent. Gdy nie można zakończyć 3-way handshake, wtedy sesja przechodzi do stanu Active. Jeśli licznik ConnectRetry upłynie, sesja pozostanie w stanie CONNECT. Następnie licznik ConnectRetry jest resetowany i następuje kolejna próba zestawiania TCP 3-way handshake.

**Active**

W stanie Active BGP próbuje ustanowi TCP 3-way handshake. Jeśli uda się, wtedy BGP przechodzi do stanu OpenSent. Jeśli nie można zakończyć TCP 3-way handshake sesja pozostaje w stanie Active. Jeśli licznik ConnectRetry upłynie, sesja wraca do stanu CONNECT. BGP nasłuchuje połączeń od routera sąsiedniego, który może próbować ustanowić sesję BGP.

 
**OpenSent**

W stanie OpenSent BGP wysłało wiadomość Open, ale jeszcze nie ma informacji od sąsiada. Gdy wiadomość Open dojdzie, jest weryfikowana pod kątem poprawności. Gdy pojawią się błędy, jest wysyłania wiadomość Notification i sesja wraca do stanu IDLE. W stanie OpenSent jest negocjowany HOLD TIME. Wybierana jest niższa wartość.

**OpenConfirm**
W stanie OpenConfirm BGP oczekuje na wiadomości Keepalive. Gdy wiadomość Keepalive dojdzie, wtedy sesja przechodzi do ostatniego stanu Established. Resetuje się licznik HOLD TIME.

**Established**

Stan Established jest ostanin stanem i docelowym sesji BGP. W tym stanie routery wymieniają się prefiksami Za każdym razem gdy router BGP otrzyma wiadomość Keepalive lub Update, licznik HOLD TIME jest resetowany. Jeśli router BGP dostanie wiadomość Notification, przejdzie do stanu IDLE.

