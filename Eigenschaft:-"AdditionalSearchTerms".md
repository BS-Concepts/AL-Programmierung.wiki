## Property: AdditionalSearchTerms  

Da das "menusuite"-Objekt nicht mehr existiert ist die "Tell me"-Suchfunktion essentiell zur Navigation.  
Um die Navigation zu erleichtern haben Objekte (wie Pages, Reports etc.) die Eigenschaft "AdditionalSearchTerms" mit der weitere Begriffe angegeben werden können die als Suchergebnis diese Seite haben.

Diese Funktion kann in der "Navsettings.json"-Datei de/aktiviert werden.
Diese Datei ist Standardmäßig unter dem Folgenden Pfad zu finden. `C:\Program Files\Microsoft Dynamics 365 Business Central\140\Web Client\WebPublish` In dem Dokument die Einstellung "useAdditionalSearchTerms" auf "true" setzen.  
![Bild der navsettingsdatei](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/AdditionalSearchTerms.PNG)

Hinweis: Bei Pageextension funktioniert diese Eigenschaft nicht !!!

### Anwendungsbeispiel
Es wurde ein kleines Extension-Projekt mit einer Page und einer Pageextension erstellt.   
![neue Page](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/AST001.PNG)   
![Pageextension](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/AST002.PNG)  

Die Seite kann mit dem zusätzlichen Suchbegriff gefunden werden.  
![Suche der Seite](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/AST003.PNG)  

Der in der Pageextension definierte Suchbegriff dagegen, liefert allerdings kein Ergebnis  
![Suche der Seitenergänzung](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/AST004.PNG)  
