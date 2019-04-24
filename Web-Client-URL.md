Die URL des Webclients kann verwendet werden um gezielt bestimmte Unternehmen, Seiten, Berichte oder Tabellen zu öffnen.  

Die URL besteht aus zwei Teilen, dem Hostnamen und den Abfrageparametern, und hat die folgende Syntax.

`https://<hostname>[/<aadtenantid>][/sandbox]/?[company=<companyname>]&[page|report|table=<ID>]&[tenant=<tenantID>]&[mode=<View|Edit|Create>]&[profile=<profileID>]&[bookmark=<bookmark>]&[captionhelpdisabled=<0|1>]&[showribbon=<0|1>]&[shownavigation=<0|1>]&[showuiparts=<0|1>]&[redirect<0|1>]`


Hierbei gilt:  

`<>` = Platzhalter für einzugebende Werte  
`[]` = Optionale Parameter  
`|`  = Auswahl an variablen, von denen eine gewählt werden muss  
`Text ohne Klammern` = Parameter, die wie angegeben übernommen werden müssen


Die Reihenfolge der Parameter nach dem Symbol `/?` spielt dabei keine Rolle.  
Weitere Parameter können mit dem Symbol `&` angefügt werden
***
Liste der Parameter:
* `hostname` : Name des Dynamics 365 Hosts (Für die Cloudvariante ist dies zum Beispiel `businesscentral.dynamics.com`)  
* `aadtenantid` : Findet Verwendung, wenn man in verschiedenen AAD-Organisationen arbeitet. Beim Auslassen, wird man zum primären AAD tenant bzw. zu dem AAD tenant in dem man gerade eingeloggt ist weitergeleitet.  
* `sandbox` : Ruft die Sandbox-Umgebung auf anstatt der Produktions-Umgebung  
* `company` : Name des Unternehmens, dass aufgerufen werden soll. Wenn nur eines vorhanden ist, dann kann dieser Parameter weggelassen werden.  
* `page` : Öffnet die angegebene Seite  
* `report` : Öffnet den angegebenen Bericht  
* `table` : Öffnet die angegebene Tabelle, falls die entsprechenden Berechtigungen vorliegen  
* `ID` : Die ID des gewünschten Objektes  
* `tenant` : (Nur bei On-Prem-Versionen) spezifiziert den tenant, wenn eine multitenant-Architektur verwendet wird  
* `mode` : gibt an, wie die Seite dargestellt werden soll.
* * `View` : Die Seite kann nur betrachtet werden, es können keine Daten geändert werden.  
* * `Edit` : Ermöglicht es die Daten auf der Seite zu bearbeiten sofern die Eigenschaft gegeben ist. Dieser Modus wird für Seiten des Typs List, RoleCenter und CardPart nicht unterstützt. (Diese öffnen sich stattdessen im Betrachtermodus)  
* * `Create` : Erstellt eine leere Seite, die es dem Benutzer ermöglicht einen neuen Artikel zu erstellen (Dieser Modus wird für Seiten des Typs CardPart, List, ListPart, RoleCenter und Worksheet nicht unterstützt)  
* `profile` : bestimmt das zu Öffnende Profil  
