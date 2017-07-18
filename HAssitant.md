###Verknüpfung von HAP & dem Home Assistant / Amazon Echo###

Basis ist ein Raspberry 3.

# Vorbereitung PYTHON/JS#

```
sudo apt-get install python3-pip
sudo apt-get install nodejs 
sudo apt-get install npm 
sudo ln -s /usr/bin/nodejs /usr/sbin/node 
```

Installation MQTT Server - Mosquitto
```
sudo apt-get install -y mosquitto mosquitto-clients
mosquitto_passwd -c /etc/mosquitto/passwd hap
service mosquitto restart
```

# Installation des Home Assistant #
```
sudo pip3 install homeassistant
```
Initiales starten zum erzeugen der Config Datei:
```
hass --open-ui
```
Die Konfigurationsdatei liegt nach dem ersten Start im Home User-Verzeichniss vor.

Zugriff erfolgt via
```
http://[IP]:8123
```

Konfigurationsdatei von Home Assistant, zum einfachen Einstieg
(Details unter https://home-assistant.io/)

>> /home/USER/.homeassistant/configuration.yaml

MQTT einfügen
```
mqtt:
  broker: 192.168.x.x
  port: 1883
  client_id: home-assistant-1
  keepalive: 60
  username: USER
  password: PASSWORD
  protocol: 3.1 
```
Licht anlegen
```
light:
  - platform: mqtt
    name: "Küche"  
    command_topic: „/hap/[DEVICE]/[ID]/set“
    state_topic: "/hap/[DEVICE]/[ID]/status"
```
Amazon Echo einbinden (danach in App suchen lassen)
```
emulated_hue:

  host_ip: 192.168.x.x
  listen_port: 8300
  expose_by_default: true
  exposed_domains:
    - light
```

Nach jeder Änderung in der Konfigurationsdatei, HA neu starten.

Sofern alles sauber läuft, einrichten von beiden Scripts im Autostart via init.d
Einfaches Template: https://raw.githubusercontent.com/fhd/init-script-template/master/template
```
sudo joe hass
sudo chmod 755 /etc/init.d/hass
sudo update-rc.d hass defaults

Pfad:
/usr/local/bin/hass --open-ui
```

HAP MQTT aufbauen:
```
sudo joe mqtt
sudo chmod 755 /etc/init.d/mqtt
sudo update-rc.d mqtt defaults

Pfad:
/opt/hap/bin/hap-mqtt-gateway/app.js
```

Nach hinzufügen von neuenKomponenten, neue Suche in der Alexa APP nach Skills starten!
