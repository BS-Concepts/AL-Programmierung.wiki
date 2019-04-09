In der `app.json `-Datei befinden sich Informationen zu der Anwendungserweiterung. Wie zum Beispiel der Name, die Versionsnummer, den ID-Bereich und die Business Central Version auf der die Erweiterung läuft.

Beispiel einer app.json Datei

![app.json Datei](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/app.json.png)

Die Angaben in dieser Datei lassen sich wie folgt kategorisieren.  
***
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
o	ID-Bereich in dem sich die Objekte befinden dürfen. Überlappende Bereiche sowie Objekte außerhalb des angegebnen Bereiches resultieren in einem Kompilierungsfehler.  
-	runtime  
o	Laufzeitversion der Anwendung auf die das Projekt ausgerichtet ist. Das Projekt kann auf Server mit der gleichen oder einer früheren Laufzeitversion veröffentlicht werden. Aktuell gibt es folgende Optionen `1.0`-Business Central April 2018 Release, `2.2`-Business Central Oktober 2018 Release (CU02), `3.0`-Business Central April 2019 Release
***
Bedingt notwendige Angaben:  
-	platform (wenn die Extension sich auf Systemtabellen bezieht)  
o	die niedrigste Version der `platform Symbol package´-Datei, die noch unterstützt wird
-	application (wenn die Extension Objekte der Basisanwendung erweitert)  
o	niedrigste unterstützte Version 
***
Notwendige Angaben für AppSource:  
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
o	URL der Website die eine kontext-sensitive Hilfe für die Objekte in der Anwendung bietet  
***
Weitere Angaben:  
-	url  
o	URL des Erweiterungpackages  
-	Dependencies  
o	Liste der Abhängigkeiten dieses Erweiterungspackages  
-	Scrennshots  
o	Relativer Pfad zu Screenshots  
-	showMyCode  
o	Standardmäßig auf "false" gestellt, bestimmt ob der Source Code eingesehen werden kann  
-	target  
o	Standardmäßig auf "Extension" gestellt (alternativ "Internal"), bestimmt auf welche APIs zugegriffen werden kann  
-	helpBaseUrl  
o	URL der Webseite, die die Hilfe für alle spezifizierten Lokalisierungen übernimmt. Überschreibt die Standard URL  
-	supportedLocales  
o	Liste der Lokalisationen die durch die Hilfefunktion unterstützt werden


***
Mehr im [Microsoft Docs Artikel](https://docs.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-json-files#Appjson)