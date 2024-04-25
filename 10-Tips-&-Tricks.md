### Änderungen an custom.json/categories.json

Homehub reagiert „sensibel“ auf Syntax-Fehler in der custom.json oder categories.json, insbesondere setzen von Klammern oder Kommata.
Auswirkungen bei Fehlern gehen im einfachsten Fall von der nicht-Anzeige einer einzelnen Zeile in der UI, über eine komplett leere Kategorie-Seite, bis zu komplett leeren Kategorien.
Falls man also in der json-Syntax noch nicht so erfahren ist, empfiehlt es sich, immer erst nur einzelne Blöcke oder Zeilen zu ändern → speichern → kontrollieren.
Die Suche nach solchen Fehlern in größeren Blöcken kann mitunter ziemlich zeitraubend werden.
Eine gute Hilfe ist z.B. diese Seite https://jsonformatter.curiousconcept.com/

Ein Editor im UTF-8 Format sollte verwendet werden.


***

### Umlaute & Sonderzeichen

In der CCU sollte die Verwendung von Umlauten und Sonderzeichen bei der Namensvergabe von Geräten, Systemvariablen oder Programmen generell vermieden werden.
In HomeHub kann die direkte Verwendung von z.B. Umlauten im Parameter „name“ zu einer leeren Seite im UI führen, insbesondere, wenn der Editor nicht im UTF-8 Format arbeitet.
Dann sind alle Seiten leer, und selbst der JSON check unter https://jsonformatter.curiousconcept.com/ zeigt diesen Fehler **nicht** an!

Man kann Umlaute aber auch durchgehen nutzen

Umlaute können:
* in Parameter wie „name“ in Unicode, oder
* in url’s HTML – kodiert eingefügt werden (ohne das Semikolon)

Beispiele:

<html>
</head>
<body lang="de-DE" link="#000080" vlink="#800000" dir="ltr">
<dl><dd>
	
Zeichen | Beschreibung | Name 				in HTML | Unicode
-- | -- | -- | --
Ä | Deutscher Umlaut Ä | &Auml; | &#196;
ä | Deutscher Umlaut ä | &auml; | &#228;
Ü | Deutscher Umlaut Ü | &Uuml; | &#220;
ü | Deutscher Umlaut ü | &uuml; | &#252;
Ö | Deutscher Umlaut Ö | &Ouml; | &#214;
ö | Deutscher Umlaut ö | &ouml; | &#246;
ß | Scharfes S | &szlig; | &#223;


</dd></dl>

Quellen: 

[html-php.de](https://html-php.de/index.php?seite=h_zeichen)

http://www.sonderzeichen.de/Latein-1/Unicode-00DC.html


***

### ISE-IDs

Diese werden an verschiedener Stelle gebraucht. Möglichkeiten, diese für das jeweilige Gerät/Systemvariablezu finden sind:
* im homehub-Verzeichnis:

Status: interface.php?statelist.cgi
Systemvariablen: interface.php?sysvarlist.cgi
Geräte: interface.php?devicelist.cgi
	 Beispiel http://[IP-des-Homehub-Werbserber]/homehub/interface.php?sysvarlist.cgi
* ioBroker – Objekte - hm-rega.0 – ID
* SDV von Black


***

### Neue / fehlende Geräte

Falls man nicht selber Hand anlegen kann, einfach freundlich im Homehub-Thread im HM-Forum fragen


