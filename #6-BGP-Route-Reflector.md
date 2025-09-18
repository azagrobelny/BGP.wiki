### Co to jest Route Reflector?

Jest to [mechanizm](https://tools.ietf.org/html/rfc4456) pozwalający na drobne rozluźnienie zasady, że każdy router iBGP musi mieć zestawioną sesję z każdy routerem iBGP. W sieci nie musimy mieć full mesh iBGP. Wystarczy jedna sesja iBGP do routera działającego jako Route Reflector. Route reflector wysyła (odbija) najlepsze(best) trasy/route-y, których nauczył się z iBGP do wszystkich swoich klientów.

<img width="543" height="679" alt="obraz" src="https://github.com/user-attachments/assets/ee499506-ae11-4d2f-afed-48a5b3646ba0" />
