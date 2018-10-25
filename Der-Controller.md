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