# Mini-Display
GeekMagic Mini WiFi Wetterstation mit IPS-Display bei Aliexpress gekauft und für Homeassistant umgestaltet

Vor wenigen Tagen habe ich mir dank einer Idee auf mydealz folgendes Produkt gekauft:
<img width="1810" height="816" alt="{E967BC02-6893-4850-92C5-8707A79DAA34}" src="https://github.com/user-attachments/assets/df44a2ac-c34d-4f1c-93c7-33f4845958c5" />
Aufgrund von Bedenken an der vorinstallierten chinesischen Software die auf dem Gerät läuft, habe ich das Gerät zunächst in einem "sicheren" Netzwerk gestartet und es sofort mit einer anderen Software geflasht 

# Bildschirm-Setup kurz erklärt

## 1. Inbetriebnahme
Den Bildschirm mit Strom versorgen und zunächst mit dem WLAN verbinden.
<img width="695" height="695" alt="image" src="https://github.com/user-attachments/assets/f290ce38-8fb8-41a1-bffb-a745137b84d8" />
<img width="695" height="695" alt="image" src="https://github.com/user-attachments/assets/f3b8d215-0f25-4fc0-91d5-bf05c00fea86" />

## 2. Netzwerk wählen
Danach den Bildschirm mit einem Handy-Hotspot oder einem anderen gesicherten WLAN verbinden. Zu meiner persönlichen beruhigung hat mein altes Handy mit einem mobilen Hotspot gereicht. Dort hängt sowieso nichts wichtiges drin und ich schalte es sowieso immer aus.

## 3. YAML vorbereiten und lokal kompilieren
Wir wollen ja so schnell wie möglich weg von der chinesischen onboard-Software. Somit müssen wir online im Netzwerk auf das Mini-Display gehen und in den Einstellungen unter FIRMWARE UPDATE (oder so ähnlich) die neue Firmware hochladen. Dafür brauchen wir eine .bin Datei. Diese ist maschienenlesbarer Code und kann von uns mit einer einfachen YAML erstellt werden. Das kann aber nicht manuell gemacht werden, sondern übernimmt ESPHome. Wenn sich der Rechner nicht im selben Netzwerk wie ESPHome befindet, muss lokal kompiliert werden.
Meine kurze Beispiel YAML (Man soll die möglichst kurz halten, denn bei einer Unterbrechung in der wireless Übertragung der neuen Firmware kann das Gerät im Lostmode landen und ist dann wireless garnicht mehr ansprechbar und auffindbar)
```
esphome:
  name: geekmagic
  friendly_name: Mini Display TV


esp8266:
  board: esp01_1m


logger:


api:


web_server:
  port: 80


ota:
  - platform: esphome


wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  
  # Enable fallback hotspot (captive portal) in case wifi connection fails
  ap:
    ssid: "Mini-Display-Tv"
    password: "12345678"


captive_portal:
```
Nun müssen wir die YAML zu der firmware.bin machen. ENtweder mit dem ESPHOME Addon oder mein Beispiel unter Kali Linux:

```bash
esphome compile Dateipfad/zur/bildschirm.yaml
```
Nun lädt es 2min lang und danach sieht man den Dateipfad zu der firmware.bin

## 4. firmware.bin hochladen
Die erzeugte `firmware.bin` auf das Gerät hochladen.

## 5. Online-Seite sichtbar
Nach dem Flashen sollte die Online-Seite des Bildschirms sichtbar sein. Mit einem nmap scan in Linux oder auf der Seite des Homerouters dann schauen welche IP der Bildschirm bekommen hat. Ruft man die IP auf, so sieht man dann alles, was man für billige Scripte braucht:
<img width="1907" height="945" alt="{72ACF1A5-A60B-4B52-83C2-B5315C2B6E43}" src="https://github.com/user-attachments/assets/69adac1b-5d4b-47b3-b7d2-23b5c0530ad4" />
Denn nun kann man YAMLS hochladen die sich Infos aus dem Netz ziehen und bspw. eigene Wetterdaten darstellen. In meinem Fall habe ich aber weitergemacht in den Bildschirm in Homeassistant eingebunden 

## 6. In Home Assistant einbinden
ESPHome Installieren. Sicherstellen, dass das Gerät im Netzwerk gefunden werden kann und schließlich auf + new Device VIA YAML. Hier dann erneut die kurze YAML von oben verwenden (nicht die bin) und dann spielt er die Software nochmal auf den Bildschirm und macht ihn sticky auf ESPHome

## 7. Größere YAML verwenden
Zum Schluss kann die einfache Konfiguration durch eine größere YAML mit mehr Funktionen ersetzt werden.
<img width="825" height="825" alt="image" src="https://github.com/user-attachments/assets/703c8983-5d77-4395-bd3a-2569c53a78e9" />
