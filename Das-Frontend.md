# Das Frontend

Das Frontend besteht aus einem JavaScript-Script.
Zum Darstellen des 3D-Objekts wird die Bibliothek [THREEJS](https://threejs.org/) genutzt.
Die Modelle sind zur Zeit auf GLTF-Dateien beschränkt.
ThreeJS bietet allerdings auch die Möglichkeit, .obj oder .ply oder DRACO zu laden. 

Die Seite baut eine WebSocket-Verbindung zum Node-Server auf.
Dadurch erhält sie Update-Nachrichten vom Controller, sodass die Webseite die aktuelle Objekt-Rotation anpassen kann.

Als zweites Eigenschaft bietet die Webseite einen Intervall-gesteuerten Ajax-Request.
Dadurch wird eine Datei im Webserver abgefragt, welche den Pfad zum aktuell anzuzeigenden Modell enthält. 
Dadurch kann von außen das aktuelle Modell geändert werden, ohne die Präsentationsseite neu zu laden.
Wenn das Modell geladen wird, wird ebenso eine JSON-Datei geladen, falls vorhanden.
Diese gibt an, welche Start-Rotation das Modell annehmen soll.

Dabei hat die JSON-Datei folgende Struktur:
```javascript
{
  "rotX":0.5,
  "rotY":0.1,
  "rotZ":0.0
}
```