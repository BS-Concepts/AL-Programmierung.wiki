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


Weitere Informationen hierzu gibt es in [dieser](https://docs.microsoft.com/en-us/dynamics-nav/api-reference/v1.0/endpoints-apis-for-dynamics) Microsoft Dokumentation.