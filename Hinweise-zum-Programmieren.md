## Innerhalb eines Projektes:
1. Beim Erstellen einer neuen Datei nicht vergessen die Endung `.al` anzufügen, sonst erkennt VS Code diese nicht als Code in der AL-Sprache.

2. Es ist Möglich sich das Projekt durch das Erstellen von Ordnern übersichtlicher zu gestalten.
Dies ist durch anklicken des Ordnersymbols in der Zeile des Projektes ![Projektzeile](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Projektzeile.PNG) oder durch Rechtsklick in der Projektliste und Auswahl von `Neuer Ordner`

![Neuen Ordner im Projekt erstellen](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Projektoptionen.PNG)


3. Mit `//` zu Beginn der Zeile werden Kommentare im Code markiert

## Zwischen Projekten
1. Der Standardmäßige Bezug zu Objekten läuft über deren Namen und nicht über die ID


***
Property: UseAdditionalSearchTerms  

Da das "menusuite"-Objekt nicht mehr existiert ist die "Tell me"-Suchfunktion essentiell zur Navigation.  
Um die Navigation zu erleichtern haben Objekte (wie Pages, Reports etc.) die Eigenschaft "AdditionalSearchTerms" mit der weitere Begriffe angegeben werden können die als Suchergebnis diese Seite haben.

Diese Funktion kann in der "Navsettings.json"-Datei de/aktiviert werden.


Hinweis: Diese Funktion scheint bei Pageextension aktuell nicht zu funktionieren.