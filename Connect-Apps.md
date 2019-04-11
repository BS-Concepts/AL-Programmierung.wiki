Eine Connect App baut eine Verbindung zwischen Dynamics 365 Business Central und einer weiteren Anwendung oder Dienst auf.


Es gibt zwei Möglichkeiten sich mit den APIs zu verbinden und die Authentifizierung durchzuführen.
1. Verwendung von Azure Active Directory (AAD) basierte Authentifizierung für den common API endpoint https://api.businesscentral.dynamics.com/v1.0/api/v1.0  
2. Verwendung von Basis Authentifizierung mittels Benutzername und Passwort für den common API endpoint der die user Domain beinhaltet https://api.businesscentral.dynamics.com/v1.0/cronus.com/api/v1.0

Für die Produktion muss die erste Möglichkeit verwendet werden. Für Tests und Entwicklung kann die zweite Möglichkeit verwendet werden.

### Einrichtung der Basis Authentifizierung

1. In den Mandanten einloggen und die Benutzer aufrufen
2. Die Benutzerkarte des Nutzers, für den der Zugriff eingerichtet werden soll, aufrufen und im Feld **Webdienst-Zugriffsschlüssel** einen Schlüssel erzeugen
![WebdienstSchlüsselErzeugen]()
3. Den erzeugten Schlüssel kopieren und als Passwort für den Benutzernamen verwenden


Mit dem Benutzernamen und Passwort kann sich nun verbunden und authentifiziert werden.