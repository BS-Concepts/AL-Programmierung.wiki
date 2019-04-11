**RAD (Rapid Application Development)**  
Die Begriffe `incremental publish`, `RAD publish` und `RAD` werden von Microsoft abwechselnd für die folgende Funktionalität verwendet.
Hierbei handelt es sich um die Adaption der aus C/SIDE bekannten Möglichkeit (ein Anwendungsobjekt zu ändern, es zu kompilieren und die Ergebnisse direkt im Client zu sehen) in VS Code mit AL. Diese Funktionalität findet dann Anwendung, wenn an Projekten mit sehr vielen Objekten gearbeitet wird. Es werden dann nur die Objekte veröffentlicht, die sich seit der letzten vollständigen Veröffentlichung geändert haben.

### Wie funktioniert RAD
Dateien die durch einen Anwendungsentwickler in VS Code geändert wurden, werden in einer speziellen Datei, der `.rad`-Datei, hinterlegt. Diese befindet sich im `.vscode`-Ordner des Projektes. Hierfür wurden zwei neue Kommandos hinzugefügt.  
**Strg** + **Alt** + **F5**     RAD Debugging ohne Veröffentlichung
und  
**Alt** + **F5**                RAD Veröffentlichung


**Hinweise:**
- Die Anwendung muss vorher einmal vollständig veröffentlicht werden bevor RAD benutzt werden kann.  
- Bei RAD können keine Informationen über die App geändert werden.  
- `Translation`-Dateien, `Permission`-Dateien, `Custom Word Layout`- und `Report rdlc layout`-Dateien sowie `table data` und `webservice definition` sind bei einer RAD Veröffentlichung (im Gegensatz zur normalen Veröffentlichung) nicht enthalten.  
- Wenn viele Dateien geändert wurde und VS-Code ohne eine `build`-, `publish`- oder `debug`-Aktion geschlossen wird, gehen die RAD Änderungen verloren.


Weiter Informationen dazu in den ![Microsoft Docs](https://docs.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-rad-publishing)