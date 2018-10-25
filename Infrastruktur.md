# Die genutzte Infrastruktur<a name="infrastruktur"></a>
Da der ESP32-Controller keine SSL-Verbindung aufbauen kann, wird für den Controller ein eigenes WLAN benötigt.
Dieses wird in diesem Projekt durch eine kleinen Linux-PC realisiert.
Dieser PC besitzt mehrere Komponenten und Konfigurationen, um die Nutzungsmöglichkeiten möglichst wenig einzuschränken.
Zum einen hostet der Linux-PC einen apache-Webserver mit den anzuzeigenden 3D-Modellen und deren Präsentationsseiten (html & JavaScript).
Da dieser PC als Bridge konfiguriert wurde, können dadurch alle anderen Teilnehmer des eth0 Netzwerkes auch diese Präsentationsseiten aufrufen.
Die IP-Adresse des Linux-PCs bezieht er für eth0 vom jeweiligen DHCP-Server.
Als zweite Komponente baut der Linux-PC ein WLAN auf, und hostet dafür einen eigenen DHCP-Server.
Die Internetverbindung aus dem eth0 Anschluss wird dabei durchgeroutet.
In diesem neuen Netzwerk ist der Linux-PC unter 192.168.1.1 erreichbar.
Als letzte Komponente hostet der Linux-PC einen WebSocketServer über eine NodeJS Anwendung. 
Dieser WebSocketServer ist von beiden Netzwerken erreichbar und kann zwischen diesen kommunizieren. 
Dadurch können Präsentationsseiten sich aus dem eth0 Netzwerk dort anmelden und die Update-Nachrichten vom Controller aus dem WLAN erhalten. 
Eben jene Konfiguration ist im unteren Schaubild dargestellt.
![Text???](https://raw.githubusercontent.com/knigh7m4r3/dh2018-controller/master/images/netzwerk.png "Netzwerkdiagramm")
