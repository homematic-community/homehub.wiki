### Grundeinstellung (config.php)

Vor dem ersten Start muß die /homehub/config/config.php editiert werden, wo die globalen Basis-Parameter für Homehub vorgenommen werden.

**Hinweis:** zum editieren von HH-Dateien sollte der Editor im UTF-8 Format arbeiten. Sonst gibt es Probleme (leere Seiten, etc.) z.B. beim Verwenden von Sonderzeichen. Siehe auch Kapitel 10 T&T

* $homematicIp = 'IPderCCU' oder 'DNS Name der CCU'  (mandatory)
* $ccu_user = "";  // in die Anführungsstriche den Benutzernamen, für HTTPS-Zugriff auf CCU
* $ccu_pass = "";  // in die Anführungsstriche das dazugehörige Kennwort, für HTTPS-Zugriff auf CCU
* // $ccu_https = true;  // HTTPS für die Verbindung zur CCU nutzen -> Einkommentieren wenn notwendig

* $title = 'beliebiger Name' (optional) – wird in der GUI Oben angezeigt
* $latitude und $longitude (optional) – für korrekte Bestimmung des Sonnenauf-/ untergangs
* $navi_fix = true/false (optional) – einfrieren der Menüleiste links, nur sinnvoll, wenn man nicht mehr Menüeinträge hat, als auf der Seite angezeigt werden kann.
* $viewport = 'device-width' oder '#pixel' (optional) - Empfehlung: device-width
* $responsive = true/false  bei true muss $viewport auf 'device-width' stehen 

Ab 4.1.2 - bei Nutzung von HTTPS, folgende Variablen setzten - ansonsten leer lassen
$ccu_user = "";  // in die Anführungsstriche den Benutzernamen
$ccu_pass = "";  // in die Anführungsstriche das dazugehörige Kennwort
// $ccu_https = true;  // HTTPS für die Verbindung zur CCU nutzen -> Einkommentieren wenn notwendig

Ref.: [Forum](https://homematic-forum.de/forum/viewtopic.php?f=41&t=82105&start=110#p803853)
***

### Erster Start & Geräteimport
Nach dem ersten Start werden zuerst die Geräte, Programme und Variablen aus der CCU automatisch importiert.

**Hinweis:** mindestens ein Zentralenprogram auf der CCU muß vorhanden sein. Ggfls. ist ein "Dummy-"CCU-Programm zu erstellen. Dieses benötigt keine DANN-Bedingung.

Dazu wählt man entweder in der Navigationsleiste links ganz unten "Import" oder macht einen Doppelklick auf das Homematic-Symbol in der Kopfzeile oben links.

![grafik](https://github.com/homematic-community/homehub/assets/34574073/18b92015-9709-4794-8532-86928c7ad93a)
![grafik](https://github.com/homematic-community/homehub/assets/34574073/146c760d-4773-4c1a-bc5b-3ee65a3f5674)

**Dann einen Moment warten**

In der Folge sollten folgende Kategorien auftauchen. Diese sind schon automatisch befüllt.
Die Zuordnung in die Kategorien wird über die /homehub/config/mapping.json gesteuert. Diese kann auch editiert werden. Dann muß man vor einem Backup aber auch diese Datei sichern und zurück spielen.

![grafik](https://github.com/homematic-community/homehub/assets/34574073/c3498eec-6da9-48ee-9805-9b6c0b5dac76)
![grafik](https://github.com/homematic-community/homehub/assets/34574073/32585749-49f4-4a26-9720-b19608501b8a)

### Unterstützte Geräte
Welche HM/HmIP-Geräte unterstützt werden, sieht man am besten, wenn man im Verzeichnis /components schaut.

- neu aufgenommen:
[CUX2804](https://homematic-forum.de/forum/viewtopic.php?p=813645#p813645)

[CUX2802](https://homematic-forum.de/forum/viewtopic.php?p=824115#p824016)

[CUX2801](https://homematic-forum.de/forum/viewtopic.php?p=824115#p824011)   Dimmer (RGBW) in CuX2801 eingepflegt

[HM-Sen-LI-O](https://homematic-forum.de/forum/viewtopic.php?p=813645#p813645)

[HmIP-ASIR-2, HmIP-ASIR, HmIP-ASIR-O](https://homematic-forum.de/forum/viewtopic.php?f=41&t=82105&start=190#p809513)


Bei fehlenden Geräten siehe hier [Neue / fehlende Geräte](https://github.com/homematic-community/homehub/wiki/10-Tips-&-Tricks#neue--fehlende-ger%C3%A4te)