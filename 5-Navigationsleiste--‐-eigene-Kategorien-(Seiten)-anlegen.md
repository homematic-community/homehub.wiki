### Kategorien/Unterkategorien anlegen (catergories.json)

Die Navigationsleiste wird in der Datei /config/categories.json konfiguriert. Es können Unterkategorien definiert werden.

Bei der Namensvergabe sollte darauf geachtet werden, dass man nicht schon existierende Namen von Geräten, CCU- Variablen, Default-Kategorien (wie unter 3.1.3 gelistet) verwendet. Ggfls. kann z.B. ein Leerzeichen an das Ende gesetzt werden.

    {
    "categories":[
        {
        "name":"Home",
        "icon":"control_home.png",
        "subcategories": [],
        "append_divider":"true"
	},

	{
        "name":"Aussen",
        "icon":"weather_cloudy_light.png",
        "subcategories": ["Wetterinfo", "GA Sonstiges"],
        "append_divider":"true"
	},

	{
        "name":"Wohnzimmer",
        "icon":"scene_livingroom.png",
        "subcategories": ["WZ Licht", "WZ Heizung/Klima", "WZ Fenster", "WZ Schalter/Taster", "WZ Sonstiges"]
	},

	:
	:
	:

	{
         "name":"Programme",
         "icon":"audio_play.png"
	},

	{
         "name":"Systemvariablen",
         "icon":"control_clear.png",
         "append_divider":"true"
	 },      

	 {
         "name":"Import",
         "icon":"edit_settings.png",
         }
         ]
    }

![grafik](https://github.com/homematic-community/homehub/assets/34574073/cf068e95-34d3-4d28-a1ba-d95c24369c6c)


<html>
<head>
	
	<title></title>
	<meta name="generator" content="LibreOffice 7.6.4.1 (Windows)"/>
	<style type="text/css">
		@page { size: 21cm 29.7cm; margin: 2cm }
		th p { font-weight: bold; text-align: center; orphans: 0; widows: 0; background: transparent }
		td p { orphans: 0; widows: 0; background: transparent }
		p { line-height: 115%; margin-bottom: 0.25cm; background: transparent }
		strong { font-weight: bold }
		a:visited { color: #800000; text-decoration: underline }
		a:link { color: #000080; text-decoration: underline }
	</style>
</head>
<body lang="de-DE" link="#000080" vlink="#800000" dir="ltr"><p style="line-height: 100%; margin-bottom: 0cm">
<font face="Liberation Serif, serif">Parameter für categories.json</font></p>
<dl><dd>
	
Parameter | Inhalt/Zustände | Anwendung 				& Hinweise
-- | -- | --
"name" | "beliebig" | Angezeigter 				Name im Menü
"icon" | "name 				der png-Datei | Siehe 				Abschnitt 1.2
"subcategories" | "beliebig" |  
"visible" | "true 				\| false" | Kategorie 				wird angezeigt Ja/Nein
"append_divider" | "true 				\| false" | Schmaler 				Spacer unter diesem Eintrag



</dd></dl>
<p style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p style="line-height: 100%; margin-bottom: 0cm"><font face="Liberation Serif, serif"><span style="text-decoration: none"><b><span style="background: transparent">	</span></b></span><u><b><span style="background: transparent">Hinweis:</span></b></u>

Editor mit UTF-8 encoding verwenden	 </font>

***
### Home-Funktion
Mit Hoemhub 4.1 wurde auch eine neue „Home“-Funktion eingeführt. Diese ist standardmäßig aktiv.
Dazu braucht man jetzt nur den eigenen Namen seines Homehub’s anwählen.
Eine Kategorie „Home“ muß existieren. Diese wird beim ersten Start automatisch miterzeugt.
Hat man diese gelöscht oder den Namen geändert, wird eine leere Seite angezeigt.
![grafik](https://github.com/homematic-community/homehub/assets/34574073/eb493e5c-a68e-4bf8-8e6c-6c37ecbd1093)
