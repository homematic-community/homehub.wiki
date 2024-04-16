### Stylesheets

Das Aussehen von HomeHub kann mit der Datei assets/css/custom.css angepasst werden.

Das Stylesheet wird nach dem HomeHub Stylesheet aufgerufen.
Es ist auch möglich, das komplette Design für einen einzelnen Menüeintrag zu verändern. Dazu muss eine HTML Datei für diese Kategorie angelegt werden und im Ordner app/Views/lowercase_category_name.html abgelegt werden.


***

### Text bei Variablen durch Icons ersetzen

Standardmäßig wird bei CCU Variablen der Typen Logik oder Werteliste der Variableninhalt als Text angezeigt.

![grafik](https://github.com/homematic-community/homehub/assets/34574073/370b5ccc-a76c-4917-9557-7c7b959147ba)

Um diesen Text durch bedingungsabhängige Icons zu ersetzen, kann folgendermaßen vorgegangen werden:

* Eine CCU-Variable des Typs Zeichenkette anlegen, z.B.

![grafik](https://github.com/homematic-community/homehub/assets/34574073/9a8b9b98-ea4a-4043-94db-c4d77eabe462)

* Ein CCU-Programm anlegen, das über Skripts, den jeweiligen Verweis zu den gewünschten Icons in diese Variable schreibt.
Im Beispiel wurden virtuelle Taster als Trigger genutzt. Kann aber z.B. ein Tür-/Fensterkontakt mit dem entsprechenden Zustand (geschlossen, gekippt, geöffnet) sein, o.ä.

![grafik](https://github.com/homematic-community/homehub/assets/34574073/d9ddbc71-bba0-4f96-b844-e7b7432a4a51)

Skrip für HH4 Test VT1

     string icon = "<img srC=icon/edit_numeric_1.png>";
     
     dom.GetObject("HH_Test_IconChange").State(icon);

Skrip für HH4 Test VT2

     string icon = "<img srC=icon/edit_numeric_2.png>";
     
     dom.GetObject("HH_Test_IconChange").State(icon);

* In der custom.json dann die neue CCU-Variable einbinden (nach erneutem Import)

Einbinden in der custom.json

     {
     "name": "HH_Test_IconChange",
     "icon": "edit_numeric_0.png",
     "display_name": "HH_Test_IconChange-String",
     "color": "#00CC33"
     }


Angezeigt wird das dann so (hier wenn Taster "HH4 Test VT2" getriggert hat):

![grafik](https://github.com/homematic-community/homehub/assets/34574073/e29e65c4-1c64-4962-aec5-cc6c234bc959)

Diskussion zu dem Thema hier https://homematic-forum.de/forum/viewtopic.php?f=41&t=79208&p=797898#p797680


***

### Geräte mit Statusmeldungen "state_icons"

Für Geräte, die Statusmeldungen wie 0,1,2 oder false,true zurück geben (z.B. Fenster-/Türkontakte, Kontaktschnittstelle,...) kann man die in HH vordefinierten, statusabhängigen Icons verändern.
Beispiel

Einbinden in der custom.json

     {
     "name":"WZ-Fenster-links:1",
     "icon": "edit_numeric_0.png",
     "state_icons": "0,edit_numeric_0.png;1,edit_numeric_1.png",
     "display_name":"IconTest Fenster auf_zu",
     "color": "#00CC33"
     }

![grafik](https://github.com/homematic-community/homehub/assets/34574073/21e9bd66-28ba-4c28-a9b5-ce57b5e422ec)

Wird kein Icon angezeigt, statt 0 und 1 mal false und true probieren oder umgekehrt.
Wird das alte Icon angezeigt, mal einen Browser-Reload (mit gehaltener Shift-Taste) durchführen. 


***

### Einbindung LED-Display HM-OU-LED16

Farbindikatoren für HM-OU-LED16
Als Erweiterung lässt sich das komplette Display wie in real abbilden (siehe Beschreibung in components\hm-ou-led16.php)

![grafik](https://github.com/homematic-community/homehub/assets/34574073/a55da81b-e43a-4752-a3ee-5dcb373c423c)

Einbinden in der custom.json

     {
     "name":"ZZ LED 01 RoDG",
     "icon":"secur_burglary.png",
     "display_name":"TESDT",
     "label":"ZZ LED 01 RoDG,ZZ LED 02 RoEG,ZZ LED 03 FeDG,ZZ LED 04 FeWC,ZZ LED 05 FeKü,ZZ LED 06 FeWZ,ZZ LED 07 FeGa,ZZ LED 08 TüGa,ZZ LED 09 AlSt,ZZ LED 10 Alrm,ZZ LED 11 KGLi,ZZ LED 12 AULi,ZZ LED 13 AUSt,ZZ LED 14 GaAl,ZZ LED 15 GaBw,ZZ LED 16 GaTo"
     }

Siehe auch https://homematic-forum.de/forum/viewtopic.php?f=41&t=79208&start=310#p798181