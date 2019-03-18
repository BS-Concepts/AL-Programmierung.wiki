Visual Studio Code ist eine Code Editor der Entwicklungsaufgaben wie zum Beispiel Debugging oder Versionskontrolle unterstützt.
VS-Code ist frei verfügbar und kann von folgender [Seite](https://code.visualstudio.com/) heruntergeladen werden.
Beim Starten der Anwendung ergibt sich folgendes Bild
![](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/VScodehaupt.png)
Der Funktionsumfang des Editors lässt sich mit Extensions erweitern.


Hinweis:  
Um VS-Code nutzen zu können muss die Servereinstellung angepasst werden.
Hierzu die Datei  
`Microsoft.Dynamics.Nav.Server.exe.config`  
öffnen und den Wert  
`<NetFx40_LegacySecurityPolicy enabled="true" />`  
auf `"false"` setzen.

# Extensions:
Extensions sind Erweiterungen für den Code Editor, die die Syntax einer Sprache hinzufügen oder hilfreiche Funktionen zum Funktionsumfang hinzufügen.
Für die Arbeit mit AL wird die "AL Language" Extension benötigt.
Diese lässt sich im integrierten Marketplace herunterladen. Bei der Arbeit mit fertigen Systemen (zum Beispiel Docker Container) wird die "AL Language" Extension meistens mitgeliefert (.vsix-Datei).
Der Workshop ist hier zu finden.
![Navigation zum Workshop]()
Im Suchfeld kann nun nach Erweiterungen gesucht werden.
![Bild des Marketplace]()

Eine Liste mit hilfreichen Erweiterungen und deren Funktionen sind [hier]() zu finden.

# Erstellen eines neuen Projektes
Mit der Tastenkombination `Alt + A` und `Alt + L` wird eine neues Projekt gestartet.
Dieses besteht zunächst aus drei Dateien. Einer `launch.json` und einer `app.json` Datei, sowie einem pageextension Objekt namens `HelloWorld.al`.  
![Projektstart](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/neues%20Projekt.PNG)

### launch.json
In der [launch.json](https://github.com/BS-Concepts/AL-Programmierung/wiki/launch.json) Datei wird die Verbindung zum Server angegeben, auf dem die Extension ausgeführt werden soll. Hierbei gibt es zwei verschiedene Konfigurationen, eine im Falle das die Extension auf einem lokalem Server veröffentlciht wird und eine für den Fall, dass die Extension in der Cloud veröffentlicht wird.  
![](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/launch.json.png)

### app.json
In der [app.json](https://github.com/BS-Concepts/AL-Programmierung/wiki/app.json) Datei werden Informationen zur erstellten Anwendung abgelegt.
![](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/app.json.png)


# Symbols downloaden
Um sich auf Objekte in der Datenbank beziehen zu können, müssen zuvor noch die Symbols als Referenz heruntergeladen werden. Dies geschieht über den Tastenaufruf `Strg + P` und Auswahl des Befehls `Symbols downloaden`

Wenn die Symbols erfolgreich heruntergeladen wurden, wird dies in der Konsole ausgegeben  
![Symbolsladen erfolgreich](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Symbolsladen_1.PNG)
Außerdem wurde der Ordner `.alpackages` mit den Dateien `Microsoft_Application_<Zahlencode>.app` und `Microsoft_System_<Zahlencode>.app` im Projekt erstellt.  
![Symbols Ordner](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/alpackages.PNG)

# Projekt veröffentlichen
Mit dem Tastenbefehl `Strg`+`F5` wird das Projekt auf dem Server veröffentlich.
Das erfolgreiche veröffentlichen wird in der VS Code Konsole bestätigt.
![](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Projektveröffentlicht.PNG)
