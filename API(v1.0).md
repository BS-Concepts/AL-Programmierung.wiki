## API(v1.0) für Dynamics 365 Business Central
Dynamics 365 bietet die Möglichkeit sogenannte Connect apps zu erstellen, die eine Point-to-Point Verbindung zwischen Dynamics 365 Business Central und der Lösung oder dem Dienst eines drittanbieters aufbauen. Diese Verbindung zum Datenaustausch wird unter der Verwendung von REST API erstellt.

### Zugriff auf die APIs in Business Central ermöglichen  
1. Business Central Administration Tool öffnen
2. Im **OData Services** Tab müssen folgende Checkboxen aktiviert sein **Enable OData Services** und **Enable API Services**  
3. Überprüfen, dass die Werte für die **OData Base URL** und den **Port** korrekt eingegeben wurden und dieser für andere Nutzer des Webservices freigegeben ist.
![Administration_ODataTab](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Administration_ODataTab.PNG)
4. In Business Central **API-Einrichtung** suchen
![BC_APIEinrichtung](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/BC_APIEinrichten.PNG)
5. Hier die Aktion **APIs integrieren** auswählen. Dies startet einen Vorgang, der alle Integrationstabellen mit Einträgen für alle APIs befüllt. Dies kann einige Minuten dauern.

### Endpunkte für die APIs für Dynamics 365 Business Central On-Premises und online

**Zugriff auf den Endpunkt**  
Sobald der API Zugriff ermöglicht wurde kann mit dem Schreiben des Codes begonnen werden, der den eigenen Webdienst oder SaaS-Lösung mit Dynamics 365 Business Central kombiniert.

***
### Beispiel für eine selbst erstellte API-Schnittstelle
In dem Beispiel wird eine API-Schnittstelle für die Online Sandbox erstellt.
Hierfür wird zunächst ein neues Projekt in VS-Code geöffnet in dem eine Tabelle und eine dazugehörige Liste erstellt werden, deren Daten dann über die API-Schnittstelle ausgelesen werden sollen. (Im Beispiel wird zur Abfrage der Schnittstelle Postman verwendet)
Zusätzlich wird noch eine weitere Seite erstellt, auf der die Details für die Schnittstelle angegeben werden.


1. Erstellen der Demotabelle  
![API_DemoTabelle](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/API_DemoTabelle.PNG)  
2. Erstellen der Seite vom Typ Liste (zum Erfassen von Daten)  
![API_DemoListe](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/API_DemoListe.PNG)  
3. Erstellen der Schnittstelle  
![API_Schnittstelle](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/API_Schnittstelle.PNG)  
4. Projekt in der Sandbox veröffentlichen und Tabelle mit Daten füllen  
![API_DemoTabelle_mitDaten](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/API_DemoTabelle_mitDaten.PNG)  
5. Benutzerkarte in Business Central aufrufen und Webdienstschlüssel erstellen  
![Webdienstschlüssel erzeugen](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Webdienstschlüssel%20erzeugen.PNG)  
6. In Postman im Autorisierungstab den benutzer und dazugehörigen Schlüssel eingeben  
![PostmanAutorisierung](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/PostmanAutorisierung.PNG)  
7. Mit dem Programm Postman auf die Schnittstelle zugreifen  
![SchnittstellenAbfrage](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Schnittstellenabfrage.PNG)  
***
Business Central bietet standardmäßig folgende API-Endpunkte zur Basis-API
**Produktion**
Liste aller APIs:  
`https://api.businesscentral.dynamics.com/v1.0/<domain>/api/beta`  
Liste der Unternehmen:  
`https://api.businesscentral.dynamics.com/v1.0/<domain>/api/beta/companies`  
Liste der Artikel:  
`https://api.businesscentral.dynamics.com/v1.0/<domain>/api/beta/companies(<companyId>)/items`

**Sandbox**
Hierfür wir `<Domain>` durch `<sandbox Mandaten Id>/sandbox` ersetzt
***
Weitere Informationen hierzu gibt es in [dieser](https://docs.microsoft.com/en-us/dynamics-nav/api-reference/v1.0/endpoints-apis-for-dynamics) Microsoft Dokumentation.