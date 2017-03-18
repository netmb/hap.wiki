Einrichtung von HAP & dem Home Assistant

# Vorbereitung #

```
sudo apt-get install python3-pip
sudo pip3 install homeassistant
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
Starten der GUI zum erzeugen der Config Datei
```
hass --open-ui
```
Auf dem Raspberry liegt das Configfile erst nach dem ersten Start von Home Assistant im User-Verzeichniss vor.
Nach der Konfiguration von Mosquitto kann dann MQTT eingerichtet werden:

Zugriff erfolgt via
```
http://localhost:8123
```

Nach der Konfiguration von Mosquitto kann dann MQTT eingerichtet werden:

/home/USER/.homeassistant/configuration.yaml

```
# Example configuration.yaml entry
mqtt:
  broker: 192.168.x.x
  port: 1883
  client_id: home-assistant-1
  keepalive: 60
  username: USER
  password: PASSWORD
  protocol: 3.1 
```
Fehlendes Module noch installieren:
```
sudo cpan install WebSphere::MQTT::Client
```
Zum Starten:
```
$ hass --open-ui
```

HAP MQTT aufbauen:
```
/opt/hap/bin $ sudo ./hap-mqtt.pl
```