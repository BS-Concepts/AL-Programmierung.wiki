In der `app.json `-Datei befinden sich Informationen zu der Anwendungserweiterung. Wie zum Beispiel der Name, die Versionsnummer, den ID-Bereich und die Business Central Version auf der die Erweiterung läuft.

Beispiel einer app.json Datei

![app.json Datei](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/app.json.png)

(2) "id":
einzigartige Identifikationnummer für dieses Projekt  
(3) "name":
Name des Projektes bzw. der Erweiterung  
(4) "publisher":
Name des Projektpublishers  
(5) "Brief":
Kurzbeschreibung der Erweiterung
(6) "description":
Beschreibung der Anwendungserweiterung  
(7) "version":
Version der Anwendungserweiterung  
(14) "dependencies":
Hier steht ob das Projekt von Objekten anderer Projekte abhängig ist (auf diese zugreift).
Eingetragen wird dies durch die folgenden Werte (ID, Name, Publisher und Version) der zugegriffenen App.  
![](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/dependencies.PNG)  
(18) "idRange":
Gibt an in welchem Bereich sich die ID's der erstellten Objekte bewegen dürfen.  
(22) "runtime":
Gibt die Business Central Version an, die verwendet wird.  

Weitere Optionen:
"idRanges": Angabe verschiedener ID Bereiche  
`"idRanges": [{"from": 50100, "to":50200},{"from": 50202,"to": 50300}]`  
"showMyCode": Ermöglicht es den Source Code der Extension herunterzuladen  
"target": Extension (Standard) oder Internal (ermöglicht Zugriff auf ansonsten gesperrte APIs)
"contextSensitiveHelpUrl"

***
Mehr im [Microsoft Docs Artikel](https://docs.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-json-files#Appjson)