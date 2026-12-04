# Wiki · Imagotag VUSION 9.7 BWR GU111 - ESP

Der ESP32 betreibt das aus einem Preisschild ausgebaute 9,7-Zoll-BWR-Panel über SPI. Der VAP stellt die Bedienoberfläche des emulierten OpenEPaperLink-APs bereit. Der Tag holt seine Bilder per WLAN ab. Der RAM des ESP32 hält jeweils eine Bildebene, während LittleFS das letzte vollständige Bild speichert.

| Thema | Hier findest du |
|---|---|
| [Hardware](https://github.com/Sonic-Hedgehog/imagotag-vusion-9-7-bwr-gu111-esp/wiki/Hardware) | Panel, Steuersignale, MOSFET und Batterie-ADC |
| [Tag-Firmware](https://github.com/Sonic-Hedgehog/imagotag-vusion-9-7-bwr-gu111-esp/wiki/Tag-Firmware) | Arduino-Build, Flashen, offenes Setup-WLAN und Deep Sleep |
| [VAP und Docker](https://github.com/Sonic-Hedgehog/imagotag-vusion-9-7-bwr-gu111-esp/wiki/VAP-und-Docker) | Docker Compose, emulierter Flash, LAN-Zugriff und Standalone-Simulator |
| [Home Assistant](https://github.com/Sonic-Hedgehog/imagotag-vusion-9-7-bwr-gu111-esp/wiki/Home-Assistant) | HACS, Sensorentitäten und Bildaufträge |
| [Bildpfad und Protokoll](https://github.com/Sonic-Hedgehog/imagotag-vusion-9-7-bwr-gu111-esp/wiki/Bildpfad-und-Protokoll) | HTTP, UDP, BWR-Daten, Warteschlange und Bestätigung |
| [Fehlersuche](https://github.com/Sonic-Hedgehog/imagotag-vusion-9-7-bwr-gu111-esp/wiki/Fehlersuche) | Serielle Ausgabe, Netzwerk, Bild und Messwerte |

Die Anleitung beschreibt den Aufbau mit einem ESP32 MiniKit und einem vordefinierten WLAN-Tag. Für einen zweiten Tag werden die Tag-ID und die Zuordnung in der Brücke separat benötigt.
