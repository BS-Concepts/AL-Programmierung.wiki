Hier ist eine Liste mit hilfreichen Erweiterungen und eine kurze Beschreibung von diesen.

***
1. AL Language [-->](https://github.com/BS-Concepts/AL-Programmierung/wiki/Erweiterungen#1-al-language)  
-Notwendig um die Sprache (AL) in VS-Code zu unterstützen

2. AL Variable Helper  
-Vereinfacht die Handhabung von Variablen mit VS-Code in AL

3. AL Snippets  
-Liefert weitere Codevorlagen, die das Programmieren beschleunigen

4. AL Code Outline [-->](https://github.com/BS-Concepts/AL-Programmierung/wiki/Erweiterungen#4-al-code-outline)  
-erlaubt es die Symbols der symbol reference packages einzusehen
-Ergänzt einen Object Browser


***
# 1. AL Language

Diese Erweiterungen ermöglicht es Visual Studio Code AL-Code zu verstehen und mit diesem Extension für Dynamics 365 Business Central zu schreiben.  
Sie beinhaltet unteranderem:  

-Unterstützung durch IntelliSense, Syntax hervorheben und Formatierung  
-Snippets für die folgenden Objekte  
--Codeunit  
--Control Addins  --Pages  --Page Customization  --Page Extension  --Profiles  --Queries  --Reports  --Tables  --Table Extension  --XmlPorts  -Finden aller Referenzen (Shift+F12) -automatisches Erstellen der `app.json` und `launch.json` Dateien  -und weitere Funktionen
1. * * - Unterstützung durch IntelliSense, Syntax hervorheben und Formatierung
1. * * - Snippets für die folgenden Objekte
1. * * - Test 
1. * * - Codeunit
1. * * -- Control Addins
1. * * -- Pages
1. * * -- Page Customization
1. * * -- Page Extension
1. * * -- Profiles
1. * * -- Queries
1. * * -- Reports
1. * * -- Tables
1. * * -- Table Extension
1. * * --  XmlPorts
1. * * - Finden aller Referenzen (Shift+F12)
1. * * - Automatisches Erstellen der `app.json` und `launch.json` Dateien
1. * * - und weitere Funktionen


# 4. AL Code Outline

Diese nützliche Erweiterung bringt unter anderem den "AL Object Browser" mit sich.
Mit diesem lässt sich einsehen, welche Objekte in den `*.app`-Dateien enthalten sind.
Hierzu einfach im `.alpackages`-Ordner eine der `*.app`-Dateien mit einem Rechtsklick auswählen und "Open in AL Object Browser" auswählen.  
![Bild des Mausmenüs](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Bild%20des%20Mausmenüs.PNG)  
Hier kann man nun auf der Linken Seite auf die einzelnen Objekttypen filtern.  
![Objektbrowser](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Objektbrowser.PNG)  
Anschließend öffnet sich die folgende Liste.  
![Bild der Objektliste_tables](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Objektliste_tables.PNG)  
Ein Rechtsklick auf ein Objekt öffnet ein Aktionsmenü  
![Aktionsmenü bei Rechtsklick](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Aktionsmenü%20bei%20Rechtsklick.PNG)  
Die aufgelisteten Aktionen sind je nach ausgewähltem Objekt verfügbar
Dieses Aktionsmenü ist in drei Teile geteilt.  

Teil 1:  
-Run in Web Client  
Teil 2:  
-New Card Page  
-New List Page  
-New Report  
-New Xml Port  
-New Query  
Teil 3:  
-New Table Extension  

Der erste Abschnitt ist verfügbar für Tabellen, Seiten und Berichten und führt das gewählte Objekt direkt im Webclient aus.  
![Bild Optionsauswahl](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Bild%20Otionsauswahl.PNG)  
![Web Client Portabfrage](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Bild%20Otionsauswahl_2.PNG)  
![Bild des WebClients](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/Bild%20im%20Webclient.PNG)  
Der zweite Abschnitt ist bei Auswahl einer Tabelle verfügbar und ermöglicht es nach Eingabe einer ID und eines Namens das ausgewählte Objekt basierend auf der ausgewählten Tabelle erstellen  
![CardPage erstellen](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/ObjektBrowser_CardPageErstellen.PNG)  
![Bild der ID Abfrage](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/ObjektBrowser_CardPageErstellenIDAbfrage.PNG)  
![Bild der Namens Abfrage](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/ObjektBrowser_CardPageErstellenNamensabfrage.PNG)  
![Bild des neuen Objektes](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/ObjektBrowser_CardPageErstellenFertigesObjekt.PNG)  
Der dritte Abschnitt ist für Tabellen bzw. Seiten wählbar und erstellt basierend auf diesen eine Extension für das Objekt. Ebenso wie bei den Aktionen in mittleren Teil müssen auch hier zunächst eine ID und ein Name angegeben werden.  
![Pageextension ID Abfrage](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/ObjektBrowser_PageExtensionErstellenIDAbfrage.PNG)  
![Pageextension Namens Abfrage](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/ObjektBrowser_PageExtensionErstellenNamensabfrage.PNG)  
![Bild der Pageextension](https://github.com/BS-Concepts/AL-Programmierung/blob/master/Bilder/ObjektBrowser_PageExtensionErstellenFertigesObjekt.PNG)  