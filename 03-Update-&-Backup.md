### Update

Ein update gestaltet sich 'straight forward' und besteht aus 4 Schritten:

0. ZIP Datei aus Github laden

1. update.txt in der ZIP Datei lesen und Hinweise beachten

2. Vor dem update mindestens die folgenden Dateien aus dem Verzeichnis /homehub/config/ sichern
	- categories.json
	- custom.json
	- config.php
	- export.json 

Hat man darüber hinaus selber noch andere Dateien geändert (z.B. die mapping.json), muß man für den Abgleich mit einer evtl. modifizierten Version im Update selber Hand anlegen.

3. Neue Homehub-ZIP entpacken und über die alte Installation drüber kopieren.

4. Gesicherte Dateien aus Punkt 2 zurückspielen

***

### Backup

Ein Backup erfolgt ganz simpel, indem man das komplette IPdesWebServers:[_port_]/homehub/ Verzeichnis an einen Ort seiner Wahl kopiert.
