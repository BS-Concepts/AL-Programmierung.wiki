In der `app.json `-Datei befinden sich Informationen zu der Anwendungserweiterung. Wie zum Beispiel der Name, die Versionsnummer, den ID-Bereich und die Business Central Version auf der die Erweiterung läuft.

Beispiel einer app.json Datei

![app.json Datei](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/app.json.png)

Die Angaben in dieser Datei lassen sich wie folgt kategorisieren.
Notwendige Angaben:
-	Id
* einzigartige ID der Erweiterung
-	Name
-	Publisher
-	Version
-	idRange / idRanges
-	runtime

Bedingt notwendige Angaben:
-	platform (wenn die Extension sich auf Systemtabellen bezieht)
-	application (wenn die Extension Objekte der Basisanwendung erweitert)

Für AppSource notwendige Angaben:
-	brief
-	description
-	privacyStatement
-	EULA
-	Help
-	Logo
-	contextSensitiveHelpUrl

Weitere Angaben:
-	url
-	dependencies
-	scrennshots
-	showMyCode
-	target
-	helpBaseUrl
-	supportedLocales

***
Mehr im [Microsoft Docs Artikel](https://docs.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-json-files#Appjson)