In der `app.json `-Datei befinden sich Informationen zu der Anwendungserweiterung. Wie zum Beispiel der Name, die Versionsnummer, den ID-Bereich und die Business Central Version auf der die Erweiterung läuft.

Beispiel einer app.json Datei

![app.json Datei](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/app.json.png)

Die Angaben in dieser Datei lassen sich wie folgt kategorisieren.
Notwendige Angaben:
-	Id  
o	Einzigartige ID der Erweiterung  
-	Name  
o	Einzigartiger Name der Erweiterung  
-	Publisher  
o	Name des Publishers  
-	Version  
o	Version des App-Packages  
-	idRange / idRanges  
-	runtime  
Die folgenden Angaben sind unter bestimmten Umständen notwendig:  
-	platform (wenn die Extension sich auf Systemtabellen bezieht)  
-	application (wenn die Extension Objekte der Basisanwendung erweitert)  
Die folgenden Angaben sind notwendig, wenn die Extension auf Appsource veröffentlicht werden soll:  
-	Brief  
o	kurze Beschreibung der Erweiterung  
-	description  
o	ausführliche Beschreibung der Erweiterung  
-	privacyStatement  
o	URL zum privacy statement der Erweiterung  
-	EULA  
o	URL zu den Lizenzbestimmungen der Erweiterung  
-	Help  
o	URL zu einer Onlinebeschreibung der Erweiterung, kenn der gleiche wie für `contextSensitiveHelpUrl` sein  
-	Logo  
o	Logo für das App-Package (relativ von dessen Stammverzeichnis aus)  
-	contextSensitiveHelpUrl  
Weitere Angaben:  
-	url  
o	URL des Erweiterungpackages  
-	Dependencies  
o	Liste der Abhängigkeiten dieses Erweiterungspackages  
-	Scrennshots  
o	Relativer Pfad zu Screenshots  
-	showMyCode  
-	target  
-	helpBaseUrl  
-	supportedLocales  


***
Mehr im [Microsoft Docs Artikel](https://docs.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-json-files#Appjson)