# Der Controller

In diesem Abschnitt wird der Controller vorgestellt und die genutzten Bibliotheken dargestellt.

//Update:
Mittlerweile wurde der Controller erweitert, im Folgenden zwischen der Version v0.2 und v0.21 unterschieden wird.
Die neuere Version v0.21 baut dabei auf V0.2 auf, sodass lediglich die Neuerungen und Unterschiede erklärt werden.

## V 0.21
Der Prototyp wurde um folgende Funktionen erweitert:
 - Zoom von Objekten
 - Modellwechsel
 - Joystick zur Modellbewegung

### Hardware
Es werden zusätzlich drei Buttons und ein analoger Joystick benötigt.

#### Zusammenbau
Um den Controller möglichst einfach nachzubauen, wurde mit der Open-Source-Software [Fritzing](http://fritzing.org/home/) ein Steckplatine nachgebaut.
Diese ist nahezu identisch dem Orginal.
![Text?](https://raw.githubusercontent.com/knigh7m4r3/dh2018-controller/master/images/fritzingv021.png "Steckplatine des Controllers")

### Software
Es werden keine zusätzlichen Bibliotheken benötigt.

## V 0.2

### Hardware
Die unten gelistete Hardware wurde für den Prototypen eingesetzt.
Das dazugehörige Schaltbild zeigt die genaue Zusammenstellung.
 
 
| Hardware  | Nutzen  |
| --- | --- |
|Adafruit HUZZAH32 Feather |Microcontroller|
|Bosch BNO055 |9-Achsen Beschleunigungssensor|

#### Zusammenbau 
Um den Controller möglichst einfach nachzubauen, wurde mit der Open-Source-Software [Fritzing](http://fritzing.org/home/) ein Steckplatine nachgebaut.
Diese ist nahezu identisch dem Orginal.
![Text?](https://raw.githubusercontent.com/knigh7m4r3/dh2018-controller/master/images/fritzing.png "Steckplatine des Controllers")

Die Spannungsversorgung an den Pins VCC und GND des Controllers sind direkt mit denen des Gyroskops verbunden. 
Zur Kommunikation wird das Protokoll [I2C](https://de.wikipedia.org/wiki/I%C2%B2C) verwendet. 
Dazu werden die Pins SCA und SDL des Controllers mit denen des Gyroskops verbunden.

### Software
Die Software des Microcontrollers wurde mit der Arduino IDE in der Sprache C geschrieben.
Um den Microcontroller und die genutzten Bausteine zu benutzen, werden mehrere Bibliotheken benötigt:
 
 
|Bibliothek|Nutzen|Link|
|---|---|---|
|ESP32 Bibliothekt|stellt Board-Konfigurationen für ESP32-Boards bereit|[Github Repo](https://github.com/espressif/arduino-esp32)|
|ArduinoJSON | erstellen & lesen von JSON-Nachrichten| in Arduino IDE ladbar|
|Adafruit BNO055 | 9-Achsen Sensor | [Github Repo](https://github.com/adafruit/Adafruit_BNO055)|
|Adafruit Sensoren | Hilfsbibliothek für Adafruit-Sensoren | [Github Repo](https://github.com/adafruit/Adafruit_Sensor)|
|WebSockets | WebSocket-Verbindung | in Arduino IDE ladbar|
