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



Angezeigt wird das dann so (hier wenn Taster "HH4 Test VT2" getriggert hat):

![grafik](https://github.com/homematic-community/homehub/assets/34574073/e29e65c4-1c64-4962-aec5-cc6c234bc959)

Diskussion zu dem Thema hier https://homematic-forum.de/forum/viewtopic.php?f=41&t=79208&p=797898#p797680