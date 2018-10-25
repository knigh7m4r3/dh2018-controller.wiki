# Der Controller

In diesem Abschnitt wird der Controller vorgestellt und die Programmierung erklärt.

## Hardware
Die unten gelistete Hardware wurde für den Prototypen eingesetzt.
Das dazugehörige Schaltbild zeigt die genaue Zusammenstellung.
 
 
| Hardware  | Nutzen  |
| --- | --- |
|Adafruit HUZZAH32 Feather |Microcontroller|
|Bosch BNO055 |9-Achsen Beschleunigungssensor|

### Zusammenbau 
Um den Controller möglichst einfach nachzubauen, wurde mit der Open-Source-Software [Fritzing](http://fritzing.org/home/) ein Steckplatine nachgebaut.
Diese ist nahezu identisch dem Orginal.
![Text?](https://raw.githubusercontent.com/knigh7m4r3/dh2018-controller/master/images/fritzing.png "Steckplatine des Controllers")

Die Spannungsversorgung an den Pins VCC und GND des Controllers sind direkt mit denen des Gyroskops verbunden. 
Zur Kommunikation wird das Protokoll [I2C](https://de.wikipedia.org/wiki/I%C2%B2C) verwendet. 
Dazu werden die Pins SCA und SDL des Controllers mit denen des Gyroskops verbunden.

## Software
Die Software des Microcontrollers wurde mit der Arduino IDE in der Sprache C geschrieben.
Um den Microcontroller und die genutzten Bausteine zu benutzen, werden mehrere Bibliotheken benötigt:
 
 
|Bibliothek|Nutzen|Link|
|---|---|---|
|ESP32 Bibliothekt|stellt Board-Konfigurationen für ESP32-Boards bereit|[Github Repo](https://github.com/espressif/arduino-esp32)|
|ArduinoJSON | erstellen & lesen von JSON-Nachrichten| in Arduino IDE ladbar|
|Adafruit BNO055 | 9-Achsen Sensor | [Github Repo](https://github.com/adafruit/Adafruit_BNO055)|
|Adafruit Sensoren | Hilfsbibliothek für Adafruit-Sensoren | [Github Repo](https://github.com/adafruit/Adafruit_Sensor)|
|WebSockets | WebSocket-Verbindung | in Arduino IDE ladbar|
