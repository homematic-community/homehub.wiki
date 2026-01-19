### Allgemeines Einbinden

HM Geräte/Variablen in die eigenen Seiten (categories) einbinden.

Geräte werden hier den in der categories.json definierten (Unter-)Kategorien zugeordnet. Ein Block für eine (Unter-)Kategorie beginnt mit deren Namen und wird in eckige Klammern ([ ... ],) gesetzt.

Das Anlegen und die Zuordnung erfolgt in der /homehub/config/**custom.json**

**Hinweis 1:** Geräte/Variablen/etc. der CCU werden über ihren Namen und nicht über ihre ID eingebunden.
Falls man also Namen in der CCU ändern sollte, kann das auch die Notwendigkeit einer entsprechenden Anpassung in Homehub nach sich ziehen.
Doppelte Namensvergabe sollte auch hier nicht erfolgen.

**Hinweis 2:** zum editieren von HH-Dateien sollte der Editor im UTF-8 Format arbeiten. Sonst gibt es Probleme (leere Seiten, etc.) z.B. beim Verwenden von Sonderzeichen. Siehe auch Kapitel 10 T&T

Hier als Beispiel für die in der categories.json definierten Kategorie "WZ Heizung/Klima"

    "WZ Heizung/Klima":[
    {
    "name":"WZ-Heizgruppe:1",
    "icon":"sani_heating.png",
    "display_name":"Heizung"
    },

    {
    "name":"CUxD-WZ-Regler:1",
    "icon":"temp_dew_point.png",
    "display_name":"TRh-Sensor"
    },

    {
    "name":"CO2",
    "icon":"temp_dew_point.png",
    "display_name":"CO2"
    }
    ],

    "WZ Fenster":[
    {
    "name":"WZ-Jalousie Bedienung",
    "icon":"fts_shutter_attention.png",
    "display_name":"Jalousie"
    },

    {
    "name":"Lueften Test",
    "icon":"fts_window_2w_gn.png",
    "display_name":"Lueften ?"
    },

    {
    "name":"Status Fenster",
    "icon":"fts_window_2w_gn.png",
    "display_name":"Fenster Status ?"
    },

    {
    "name":"WZ-Fenster-links:1",
    "icon":"fts_window_2w_open_l.png",
    "display_name":"Fenster links"
    },

    {
    "name":"WZ-Fenster-mitte:1",
    "icon":"fts_window_2w_open_l.png",
    "display_name":"Fenster mitte"
    },

    {
    "name":"WZ-Fenster-rechts:1",
    "icon":"fts_window_2w_open_l.png",
    "display_name":"Fenster rechts"
    }
    ],

![grafik](https://github.com/homematic-community/homehub/assets/34574073/0bb3314d-63d6-44da-b919-94ec2dec7177)


<html>

</head>
<body lang="de-DE" link="#000080" vlink="#800000" dir="ltr"><p style="line-height: 100%; margin-bottom: 0cm">
<font face="Liberation Serif, serif">Parameter für config.json</font></p>
<dl><dd>
	
Parameter | Inhalt/Zustände | Anwendung & Hinweise
-- | -- | --
"name" | "Name in CCU" | EXAKTER Name des Gerätekanals, Variable
"icon" | "name der png-Datei | Datei aus /homehub/icons
"display_name" | "beliebig" | Angezeigter Name
"append_divider" | "true \| false" | Schmaler Spacer unter diesem Eintrag
"operate" | "true \| false" | Steuern der Bedienbarkeit von CCU Variablen, default=true
‍‍‍"indicator" | siehe unten | Farbindikator setzten/ausblenden
‍‍‍"color" | "HEX-Wert" | Farbe des Farbindikators links in der Zeile.  Experte: in der PHP Datei von dem Gerätetyp den "color" Wert ändern, wirkt global!
‍‍‍"Label" | "beliebig" | Nur für CCU-Programme, ändert Bezeichnung des Buttoms
‍"showtime" | "true \| false" | Nur bestimmte Geräte, siehe Kapitel zu showtime
‍"showstate" | "true \| false" | für CCU-Programme zur Visualisierung und schalten von Bedienbarkeit, siehe unten
"precision" | "Zahl" | Rundung auf "Zahl"-Nachkommastellen, nur für Systemvariablen des Typs Zahl
"presets_id" | "Zahl" | für das Einbinden der Effekte für RGBW-Controller - siehe HmIP-RGBW weiter unten, bzw. unter ioBroker Intergration
"presets_text" | "beliebiger text" | für das Einbinden der Effekte für RGBW-Controller - siehe HmIP-RGBW weiter unten, bzw. unter ioBroker Intergration
</dd></dl>
<p style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>

**Beispiel 1**

	       	{
        	"name":"Anwesenheit",
		"icon":"secur_burglary.png",
		"display_name":"Anwesenheit",
		"indicator": "0,false;1,true;2,warn;3,warn",
		"color": "#FF0000",
		"showtime":"true"
       		}

![grafik](https://github.com/homematic-community/homehub/assets/34574073/19f9dfe6-6b0a-46db-88d7-172a9c962b68)

**Beispiel 2**

     {
     "name":"Status Fenster",
     "icon":"fts_window_2w_gn.png",
     "display_name":"Fenster Status ?",
     "showtime":"true",
     "color":"#EECBAD"
     },

![grafik](https://github.com/homematic-community/homehub/assets/34574073/26734131-3f1c-4b8c-8a4a-959dd312299b)

**Beispiel 3**

     {
     "name":"Waesche Timer",
     "icon":"scene_laundry_room_fem.png",
     "display_name":"W&aumlsche Timer",
     "indicator": "0,false;4,alarm;10,warn;60,true",
     "showtime":"true",
     "color":"#30D5C8",
     "append_divider":"true"
     }

![grafik](https://github.com/homematic-community/homehub/assets/34574073/76a5f6c1-7b9d-4c7e-bd50-23fd72069d74)

***

### Farbe Statusindikator (indicator)
![grafik](https://github.com/homematic-community/homehub/assets/34574073/abd9643b-3cc5-4379-93e9-ccc443310691)

Mit "indicator" kann die Farbe des Status-Indikators beeinflusst werden. Die Farbzuordnung ist:
	false: Aus (grau)
	true: Ein (grün)
	warn: Warnung (gelb)
	alarm: Alarm (rot)

Verwendung
1. für CCU-Variable des Typs Logik oder Werteliste
Beispiel: 
„indicator“: "1,true;0,warn;3,alarm" – CCU-Werteliste mit maximal 5 Werten. Wert 2 und 5 werden hier automatisch auf false (=grau) gesetzt.
Hinweis: der Wert des ersten Textes in einer CCU-Variablen des Typs Logik oder Werteliste ist immer Null (0)

2. Für CCU-Variable des Typs Zahl

   Beispiel (aufsteigend):
   "indicator": "40,true;60,warn;100,alarm" – Vergleichsoperanden werden nicht gebraucht. Hier wird bei <=40 grün, bei <=60 gelb und <=100 rot angezeigt.

   Beispiel (absteigend):
   "indicator": "100,true;60,warn;40,alarm" – Hier wird bei >=100 grün, bei >=60 gelb und >=40 rot angezeigt.

***

### Timestamp anzeigen (showtime)

Mit "showtime" kann man für ausgewählte Geräte sowie Systemvariablen und CCU Programme den 	verkürzten Timestamp der letzten Änderung anzeigen lassen. Z.Z. unterstützt werden:

![grafik](https://github.com/homematic-community/homehub/assets/34574073/0988744c-b126-4d79-a379-1d5b9457a950)
![grafik](https://github.com/homematic-community/homehub/assets/34574073/0489a707-6cc2-4d0d-a0d7-700a945a873a)
![grafik](https://github.com/homematic-community/homehub/assets/34574073/05d7949a-9903-4044-81b3-6c93006d22b8)

Einbindung in custom.json

     {
     "name":"Anwesenheit",
     "icon":"secur_burglary.png",
     "display_name":"Anwesenheit",
     "indicator": "0,false;1,true;2,warn;3,alarm",
     "color": "#00CC33",
     "showtime":"true"
     }

![grafik](https://github.com/homematic-community/homehub/assets/34574073/ae2aaa90-9827-4e97-97a2-8035d84d65e1)

***

### Duty Cycle, Carrier Sense
Die Anzeige wird jetzt auch für bestimmte Funkmodule nativ unterstützt (RPI-RF-MOD,HmIP-RFUSB). Das Modul ist in der Kategorie "Sender" zu finden und kann beliebig in der custom.json genutzt werden.

![2025-01-06 15_05_37-Window](https://github.com/user-attachments/assets/6d0ec767-bd76-42c9-ba2d-a916f774fcd3)

ab Version vom 25.12.25 wurde auch die Anzeige für HmIP HAP integriert.

***

### Indikator und Bedienung für CCU-Programme (showstate)

Mit dem Parameter "showstate" kann man anzeigen lassen, ob ein CCU-Programm aktiv/inaktiv ist. 
Per klick auf das grüne/rote Icon wird der Status des Programms geändert.

![2024-07-13 18_06_08-sCHappert](https://github.com/user-attachments/assets/8b97ef43-8d07-4f45-bfb9-64bfec0dfd75)

Ob der Status änderbar ist, kann für jedes Programm in der CCU über "bedienbar" konfiguriert werden.


![2024-07-13 18_10_17-HomeMatic WebUI](https://github.com/user-attachments/assets/08966be9-eef6-4a87-ae37-14f6b1cc84b4)



***

### (virtuelle) Taster

Mit Version 4.1.2 kann man jetzt über den Parameter "label" für bestimmte Taster definiert werden, ob nur der Buttom für den kurzen, den langen, oder beide angezeigt wird/werden. 
Die Bezeichnung der Buttons können jetzt auch individuell festgelegt werden. 

Möglich ist dies für 
* CUX2801 (Taster)
* HM-RCV-50
* HMW-RCV-50
* HmIP-RCV-50

Beispiele für einen CUxD-System-Exec-Taster

      {
      "name":"CUxD.Exec.Taster:15",
      "icon":"ccu.png",
      "display_name":"CUxD Exec Taster 15 - alt",
      "showtime":"true"
      },
      
      {
      "name":"CUxD.Exec.Taster:15",
      "icon":"ccu.png",
      "display_name":"CUxD Taster nur kurz",
      "label":"SF-k,",
      "showtime":"true"
      },
      
      {
      "name":"CUxD.Exec.Taster:15",
      "icon":"ccu.png",
      "display_name":"CUxD Taster nur lang",
      "label":",SF-l",
      "showtime":"true"
      },
      
      {
      "name":"CUxD.Exec.Taster:15",
      "icon":"ccu.png",
      "display_name":"CUxD Taster beides",
      "label":"SF-k,SF-l",
      "showtime":"true"
      },

![grafik](https://github.com/homematic-community/homehub/assets/34574073/e6695d0c-31d9-4b26-a460-38cd483d247d)


***

### HmIP-RGBW-Controller Effektauswahl

mit Version vom 10.12.25 können jetzt auch Auswahl-Buttoms für die max. 10 Effekte (presets) des HmIP Controllers in HH angezeigt werden.
Die Buttons werden sichtbar, wenn man den Gerätenamen anwählt (so wie z.B. beim Rolladenaktor)

Um Auswahl-Buttons anzuzeigen, definiert man in der config.json einfach:
* die laufende Nummer(n) (1-10) des/der presets unter "presets_id" für welche ein Button angezeigt werden soll
* sowie die jeweils gewünschten Texte für die Anzeige unter "presets_text"

Beispiel für alle 10 Effekte der original Firmware
<img width="1510" height="115" alt="grafik" src="https://github.com/user-attachments/assets/745cb6aa-4e09-4a3e-90e7-d0c15db33711" />

	{
	"name":"HmIP-RGBW:1",
	"icon":"light_led_stripe_rgb.png",
	"display_name":"HmIP-RGBW Test",
	"color":"#FF8800",
	"presets_id":"1,2,3,4,5,6,7,8,9,10",
	"presets_text":"Lagerfeuer,Regenbogen,Sonnenaufgang,Sonnenuntergang,Effekt5,Waldstimmung,Effekt7,Effekt8,Signal Rot,grünes pulsieren"
	},

Ref.: https://homematic-forum.de/forum/viewtopic.php?p=848837#p848837

***

### FALMOT einbinden

Anders als bei anderen Komponenten, ist es egal, welches Kanal bei "name" angegeben wird.
Es werden in der Visualisierung grundsätzlich alle 12 Kanäle der FALMOT angezeigt.
Möchte man nur bestimmte Kanäle anzeigen, so kann dies über den zusätzliche Parameter "channels" erfolgen.

![FAL](https://github.com/homematic-community/homehub/assets/34574073/158d3f86-7e75-430e-a8d6-eaef3b287981)

     {
     "name": "FALMOT:1",
     "icon": "falmot.png",
     "display_name": "Heizkreise Wohnen",
     "channels": "1,2,3,4,5"
     }

Ref.: https://homematic-forum.de/forum/viewtopic.php?f=41&t=76034

***

### Einbinden des LED-Displays HM-OU-LED16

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

***

### Gerätezähler für Wetterstation oder Messaktoren

Für bestimmte Geräte wurde die bisherige Standard-Anzeige des geräteinternen Zählers auf den CCU-Zähler umgestellt.
Per Parameter kann aber auch wieder auf die alte Anzeige gewechselt werden (s.u.)

umgestellte Geräte (Stand April 2025):
- HmIP-SWO-PL
- HmIP-FSM
- HmIP-PSM xxx

Mittels nicht leerem use_device_counter (zB. "use_device_counter"="true") in der mapping.json oder custom.json kann man auf den Geräte-internen Zähler zurück wechseln.






