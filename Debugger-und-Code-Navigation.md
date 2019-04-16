Der Debugger wird in VS-Code mit der Taste **F5** (Debuggen und Publishen) gestartet.
Wenn in der launch.json Datei richtig eingerichtet, öffnet sich daraufhin der Browser mit einer neuen Debuggingsession.

Einrichtung der Debugging-Session:
In der Serveradministration muss die Base URL des Webclients festgelegt werden
![Serveradministration]()
und die launch.json Datei muss richtig konfiguriert sein.

Debugger Menü in VS-Code:
Das Debugger Menü öffnet sich mit dem Symbol oder durch die Tastenkombination **Strg** + **Shift** + **D**

Projekt Debuggen:
Die Debug Console in VS-Code zeigt einen kurzen Log zum Verbindungsaufbau zum Server auf den die Extension installiert wird.
![Debug Console]()
Es ist möglich Breakpoints im Code zu setzen (**F9**), die die Ausführung des Codes anhalten.
![Beispiel Code 1]()
![Beispiel Code 2]()
![Ausführung 1]()
![Ausführung 2]()
![Meldung]()
![VS-Code Ansicht]()
![Fortsetzung]()

Ebenso ist es möglich über die Funktion Go to Definition / Peek Definition einen Breakpoint in Code zu setzen, der nicht zum aktuellen Projekt gehört, sofern man zugriff auf diesen hat (ShowMyCode = true)


Falls dies in der Launch.json Datei definiert ist, bricht der Debugger bei einer Fehlermeldung ab.
![Debuggereinstellung]()
![Abbruchmeldung]()
![VS-Code Ansicht]()
![Variablen Ansicht]()