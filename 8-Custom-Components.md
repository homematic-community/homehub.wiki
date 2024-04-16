Die verfügbaren Custom components findet man im Verzeichnis /homehub/custom/components/

### Gemeinsame Parameter

<html>
</head>
<body lang="de-DE" link="#000080" vlink="#800000" dir="ltr">
<dl><dd>
	
Parameter | Inhalt | Hinweise
-- | -- | --
"component" | "name" | Name 				der Komponente, case-sensitiv
"name" | "beliebig" | Wählbarer 				Text
"icon" | "name_des-icons" | Frei 				wählbar, siehe /homehub/icon/ oder 				 IPdesWebservers/homehub/icon/index.php


</dd></dl>

***
### Abfallkalender
Vorschau der Müllabfuhrtermine aus einer ics-Datei. Wenn die Termine veraltet sind (Vorjahr), wird ein 	Warnhinweis ausgegeben.

![grafik](https://github.com/homematic-community/homehub/assets/34574073/d1f3d2f3-81ef-4da7-b5b0-999a7139fa50)


Die .ics-Datei des lokalen Versorgers unter den Namen "abfallkalender.ics" im Verzeichnis /homehub/custom/components abglegen.
Zum testen kann auch die schon vorhandene Beispiel-.ics genutzt werden.

Einbinden in der custom.json

     {
     "component":"abfallkalender",
     "name":"Abfallkalender",
     "icon":"message_garbage_collection.png",
     "tage":"10",
     "color": "#00CC33"
     }


<html>
</head>
<body lang="de-DE" link="#000080" vlink="#800000" dir="ltr">
<dl><dd>
	
Parameter | Inhalt | Hinweise
-- | -- | --
"tage" | "Zahl" | Anzahl 				Tage für Vorschau


</dd></dl>

**Hinweis:** Sollten nach upload der eigenen ics-Datei noch Einträge aus der vorinstallierten abfallkalender.ics erscheinen, mal die Datei abfallkalender.cache im Verzeichnis /VerzeichnisDesWebservers/homehub/cache löschen und Cache löschen (strg+F5).

***
### Audio

Einfach Abspielfunktion für Webradio-Streams im mp3-Format. 
Das abspielen stoppt, wenn man auf eine andere Seite wechselt

![grafik](https://github.com/homematic-community/homehub/assets/34574073/9c4e7dc9-2de0-4065-8e22-4c5d1b76b8a5)

Für verschiedene Sender hier zwei beispielhafte Such-Seiten
https://rrradio.de/radiosender/
http://fmstream.org/index.php?c=FT

Einbinden in der custom.json

     {
     "component":"Audio",
     "name":"Radio",
     "icon": "it_radio.png",
     "file":"https://wdr-1live-live.icecastssl.wdr.de/wdr/1live/live/mp3/128/stream.mp3"
     }


<html>
</head>
<body lang="de-DE" link="#000080" vlink="#800000" dir="ltr">
<dl><dd>
	
Parameter | Inhalt | Hinweise
-- | -- | --
"file" | "URL" | URL 				zur mp3-Stream Datei


</dd></dl>

***
### diagramm

Eine einfache Diagramm-Funktion für Homehub, die ohne Datenbank auskommt
Alternativ kann man Charts aus externen Programmen/Quellen auch über Iframe einbinden

![grafik](https://github.com/homematic-community/homehub/assets/34574073/6c28ba95-27bb-4ed8-b57f-d102a0065f14)

Benötigt wird/werden immer:
1. die ise-id(s) des/der anzuzeigenden Werte(s) oder Variablen
2. ein cronjob auf dem Webserver für "diagramm_collect.php" (Pfade ggfls anpassen)

`*/1 * * * * cd /var/www/html/homehub/ && /usr/bin/php /var/www/html/homehub/diagramm_collect.php >/dev/null 2>&1`

Bei der Synology kann man eine Aufgabe erstellen. (täglich wiederholen, Start 0:00, jede Minute, Ende 23:59)
Skript ausführen (IP/Pfad  ggf. anpassen.): 
`curl http://192.168.178.117/homehub4/diagramm_collect.php`

**Option 1** - Einfach

Einbinden in der custom.json

     {
     "component":"diagramm",
     "name":"Grafik einfach",
     "icon":"time_graph.svg",
     "ise_id":"19467",
     "history":"10",
     "collect":"3"
     }


<html>
</head>
<body lang="de-DE" link="#000080" vlink="#800000" dir="ltr">
<dl><dd>
	
Parameter | Inhalt | Hinweise
-- | -- | --
"ise_id" | "ise-id" | URL 				zur mp3-Stream Datei
"collect" | "Zahl" | Entspricht 				Minuten, wo Zustand der ise-id geloggt wird
"history" | "Zahl" | Anzahl 				der Werte, die in der CSV gespeichert werden
"legend" | "text1;text2; 				… ;text5" | Texte, 				die in der legende angezeigt werden


</dd></dl>

**Hinweise**
* Werte werden in einer csv-Datei in /VerzeichnisDesWebservers/homehub/cache abgelegt (z.B. diagramm_19465_20.csv)
* Ein Klick auf den Namen in der Homehub UI öffnet einen Speichern-Dialog für die CSV-Datei
* wenn das Diagramm angezeigt wird, aber noch keine Daten, mal mit der Frau reden, mit dem Hund um die Ecke gehen oder was anderes schönes machen - dann sollte was drin sein.

***
### ExtLink

Komponente, um externe URLs auf einer neuen Seite aufzurufen

![grafik](https://github.com/homematic-community/homehub/assets/34574073/b55ee4ab-efbe-4229-b473-7f09a82bead9)

**Beispiel 1**
Um in der Navigationsleiste ggf. die ein oder andere Schaltfläche sparen zu können, kann man ExtLink als Element einbinden und darüber z.B. eine Kategorie über die index.php anzuzeigen (hier die Liste der Systemvariablen)

Einbinden in der custom.json

     {
     "component": "ExtLink",  
     "name": "Systemvariablen",
     "icon": "control_clear.png",
     "url": "/index.php/Systemvariablen",
     "color": "#CC0000"
     }


<html>
</head>
<body lang="de-DE" link="#000080" vlink="#800000" dir="ltr">
<dl><dd>
	
Parameter | Inhalt | Hinweise
-- | -- | --
"url" | "url" | URL 				zur externen Seite oder einer Kategorie in der index.php


</dd></dl>

**Beispiel 2** - Einbinden einer externen Seite

Einbinden in der custom.json

     {
     "component": "ExtLink",  
     "name": "HM-Forum HH4",
     "icon": "control_clear.png",
     "url": "https://homematic-forum.de/forum/viewtopic.php?f=41&t=79208"
     }

Hinweis: der Link wird im gleichen Fenster geöffnet

***
### Fritzbox und Fritzbox2

Listenansicht der ein-/ausgehenden Anrufe aus einer Fritzbox.
Es existieren 2 Versionen.

![grafik](https://github.com/homematic-community/homehub/assets/34574073/879f86a4-492f-401a-88ab-cbaf076c20a5)


**Vorbereitung:**

* Fritzbox Benutzer anlegen
* Berechtigungen setzen unter "Heimnetz" - "Netzwerk" - "Netzwerkeinstellungen": 

![grafik](https://github.com/homematic-community/homehub/assets/34574073/75908169-c663-4265-8616-cceaa1529bd8)

**Option 1:** "Fritzbox" : ursprüngliche Version von slice
Einrichtung siehe https://homematic-forum.de/forum/viewtopic.php?f=41&t=76034&start=10#p741718


**Option 2:** "Fritzbox2" : erweiterte Version
https://homematic-forum.de/forum/viewtopic.php?p=796580#p795518

Einbinden in der custom.json 

     {
     "component":"Fritzbox2",
     "name":"Fritzbox-Anruferliste",
     "icon":"it_telephone.png",
     "fritz_url":"192.x.x.x",
     "fritz_pwd":"daskennwortdesusers",
     "fritz_user":"deruser",
     "anzahl":"20",
     "ausgehend":"#2E2EFE",
     "verpasst":"#FF0040",
     "eingehend":"#01DF01",
     "blockiert":"#BDBDBD",
     "ab":"#fc4103"
     }


<html>
</head>
<body lang="de-DE" link="#000080" vlink="#800000" dir="ltr">
<dl><dd>
	<dl><dd>
		<dl><dd>
			
Parameter | Inhalt | Hinweise
-- | -- | --
"fritz_url" | "url_zur_Fritz" |  
"fritz_pw" | "pw_des_users" | Passwort 						des Fritz-Benutzers
"fritz_user" | "name_des_users" | Name 						des Fritzbox-Users
"anzahl" | "Zahl" | Anzahl 						der anzuzeigenden, letzten Einträge aus der Fritte
"ausgehend", 						"verpasst", "eingehend", "blockiert", 						"ab" | "HEX-code" | HEX-Code 						der jeweiligen Farbe in der Liste
‍"aufgeklappt":"1" | "0\|1" | Liste 						aufgeklappt anzeigen nein \| ja


</dd></dl>

***
### Iframe

Einbinden einer URL, welche dann in einem Iframe innerhalb von Homehub angezeigt wird.
Gut geeignet, um z.B. Charts aus Grafana, ioBroker echarts, oder andere externe Seiten einzubinden.
Bedingt geeignet, um z.B. Radio-Seiten einzubinden.

![grafik](https://github.com/homematic-community/homehub/assets/34574073/c2f2cdb3-9c8a-487f-a3a3-46f89b9bb178)


Hinweise:
* Manche Seiten blockieren das einbinden als iFrame. Eine Seite, um zu prüfen, ob dies der Fall ist, ist https://www.iframe-generator.com/
* für ioBroker eCharts muss der Port beim Aufruf geändert werden (8082 anstelle von 8081), um das blockieren zu umgehen. Siehe auch Beispiel unten
* Besonderheit zum einbinden von Grafana-Charts https://homematic-forum.de/forum/viewtopic.php?f=41&t=50538&hilit=homehub&start=140#p585661

Einbinden in der custom.json

     {
     "component": "Iframe",
     "name": "Gartensensor Chart",
     "icon": "time_graph.png",
     "aufgeklappt": "0",
     "url": "http://192.168.178.66:8082/adapter/echarts/chart/index.html?preset=echarts.0.Garten%20Sensor",
     "height":"70%"
     }


<html>
</head>
<body lang="de-DE" link="#000080" vlink="#800000" dir="ltr">
<dl><dd>
	
Parameter | Inhalt | Hinweise
-- | -- | --
"url" | "url" | URL 				zur externen Seite
‍‍"aufgeklappt" | "0 				\| 1" | Liste 				aufgeklappt anzeigen nein \| ja, Standard =1
"height" | "0-100%" 				oder "0-630px" | Höhe 				des Frames in % oder Pixel, Breite unverändert


</dd></dl>

***
### Meteoblue

Funktionales Wetter-Widget, eingebunden über ein Iframe.

Zulässigkeit der Nutzung unter Berücksichtigung der Freigaben von Meteoblue bitte selbst prüfen.

![grafik](https://github.com/homematic-community/homehub/assets/34574073/2df3179c-b0ee-4154-84c2-560cc2350d55)


Den eigenen Ort kann man wie folgt herausfinden:
* meteoblue.com aufrufen und eigenen Ort wählen.
* In der Adressleiste des Browsers erscheint der Ort
   https://www.meteoblue.com/de/wetter/woc ... nd_2897216
   Den hinteren Abschnitt (also z.B. h%c3%bcrth_deutschland_2897216) als location in der
   custom.json hinterlegen.

Einbinden in der custom.json

     {
     "component": "Meteoblue",
     "name": "Wettervorhersage",
     "icon": "weather_wind.png",
     "color": "#595959",
     "location": "h%c3%bcrth_deutschland_2897216"
     }


<html>
</head>
<body lang="de-DE" link="#000080" vlink="#800000" dir="ltr">
<dl><dd>
	
Parameter | Inhalt | Hinweise
-- | -- | --
"location" | "string_aus_url" | Siehe 				oben
"height" | "0-100%" 				oder "0-630px" | Höhe 				des Frames in % oder Pixel, Breite unverändert


</dd></dl>

***
### Multiview
WIP

Anzeige von Werten/Inhalten für verschiedene Geräte/Variablen in einer kombinierten Zeile

![grafik](https://github.com/homematic-community/homehub/assets/34574073/638577cb-ca6f-4b4c-9cd4-9fd540a5cc95)


Einbinden in der custom.json

     {
     "component":"MultiView",
     "name":"NOK MultiView L1-L3",
     "icon":"time_graph.png",
     "ise_id":"19465,19466,19467",
     "ise_unit":"W L1,W L2,W L3",
     "ise_component":"3EM_Watt_L1,3EM_Watt_L2,3EM_Watt_L3",
     "ise_datapoint":",,"
     }


<html>
</head>
<body lang="de-DE" link="#000080" vlink="#800000" dir="ltr">
<dl><dd>
	
Parameter | Inhalt | Hinweise
-- | -- | --
"ise_id" | "ise-id" | Der 				CCU Systemvariablen
"ise_unit" | "Text" | Optionale 				Bezeichnung der Unit für die Werte
"ise_component" | ? | ?
"ise_datapoint | ? | ?
"ise_datavaluelist" | ? | ?


</dd></dl>

***
