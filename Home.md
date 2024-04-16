**Dieses WIKI ist WIP.** Die letzte version im PDF-Format ist hier zu finden [Homematic-Forum](https://homematic-forum.de/forum/viewtopic.php?f=41&t=81476)

Homehub ist eine Visualisierung, um HM-Geräte, Variablen, Programme aus einer CCU sowie verschiedener OCCU -Derrivate wie RaspberryMatic, pivCCU, Debmatic anzuzeigen, bzw. zu bedienen.
Homehub wird seit 2015 kontinuierlich weiter entwickelt wird.
Haupt-Augenmerk lag und liegt auf der Einfachheit und Übersichtlichkeit.
Eingebunden werden Geräte, Heizungsgruppen, virtuelle Taster, Systemvariablen und Programme.

Unterstützt werden z.Z. >200 Homematic Geräte (HM, HMW, HmIP, HmIPW) sowie ausgewählte CuxD Geräte. 

Mit Homehub 4 wurde erstmalig auch die Möglichkeit geschaffen, Geräte/Objekte aus ioBroker zu nutzen. Fokus war auf den wichtigsten Objekten (Schalter, Taster, Dimmer, Werte/Texte, Programme triggern). Es können jetzt  z.B. viele Zigbee-, Tasmota-, native Sonoff/Shelly/Tuja-Geräte oder Info-Adapter mit integriert werden. MQTT i.d.R. nur über den Umweg von Skript oder Node-Red (Ausnahme: Shelly Adapter).

Virtuelle CCU-Jack Geräte werden nicht unterstützt (Einbindung ggfls. über den Umweg virtueller Taster/Systemvariablen oder CuxD exec Schalter/Taster).

Dieses Dokument soll helfen, den Einstieg zu erleichtern - insbesondere auch für jene, bei denen z.B. PHP-Programmierung, json-Syntax, o.ä. nicht Bestandteil der Muttermilch waren (so wie bei mir).
Eine eigenes, funktionales Homehub kann aber mit recht wenig Aufwand und etwas Achtsamkeit bei der Syntax in den Konfigurations-Dateien schnell erreicht werden. 

Für Fragen, empfiehlt sich auch das Homematic-Forum und hier insbesondere die Haupt-Threads zu der jeweils aktuellen Version, z.Z: https://homematic-forum.de/forum/viewtopic.php?f=41&t=82105

![grafik](https://github.com/homematic-community/homehub/assets/34574073/6d0fe037-458e-4efe-98df-77de3b6fafef)





# Übersicht


# 1 Einleitung, HomeHub Übersicht
##   1.1 Allgemeines
##   1.2 Ressourcen

# 2 Installation, Update & Backup
## 2.1 Voraussetzungen
### 2.2.1 Neuinstallation unter Debian
### 2.2.2 Neuinstallation auf Synology
## 2.3 Update
## 2.4 Backup

# 3 Konfiguration
## 3.1 Grundeinstellung, erster Start, Konfiguration
### 3.1.1 Dateien/Verzeichnise
### 3.1.2 Grundeinstellung (config.php)
### 3.1.3 Erster Start & Geräteimport

## 3.2 Navigationsleiste - Kategorien bearbeiten (categories.json)
### 3.2.1 Home-Funktion

## 3.3 Homematic Geräte/Variablen einbinden
### 3.3.1 Indicator
### 3.3.2 showtime

## 3.4 ioBroker Integration

## 3.5 Custom Components
### 3.5.1 Abfallkalender
### 3.5.2 Audio
### 3.5.3 diagramm
### 3.5.4 ExtLink
### 3.5.5 Fritzbox und Fritzbox2
### 3.5.6 Iframe
### 3.5.7 Meteoblue
### 3.5.8 Multiview
### 3.5.9 sysvarpin
### 3.5.10 Tagesschau
### 3.5.11 Tankerkönig
### 3.5.12 weatherunderground
### 3.5.13 Sonnenstand
### 3.5.14 Mondphase
### 3.5.15 Sonnenaufuntergang
### 3.5.16 VIR-LG-RGBW-DIM, VIR-LG-WHITE-DIM
### 3.5.17 Webcam

## 3.6 Sonstige Customizations
### 3.6.1 Stylesheets
### 3.6.2 Angezeigter Text bei Logik-/Werteliste-Variablen durch Icons ersetzen
### 3.6.3 Icons für Geräte mit Statusmeldungen "state_icons"
### 3.6.4 Einbindung LED-Display HM-OU-LED16

## 4 Tips & Tricks
## 4.1 Änderungen an custom.json oder categories.json
## 4.2 Umlaute & Sonderzeichen
## 4.3 ISE-IDs
## 4.4 Neue / fehlende Geräte

# A1 Changelog
