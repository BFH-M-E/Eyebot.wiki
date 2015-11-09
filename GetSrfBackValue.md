# GetSrfBackValue()

### Beschreibung

Die Eyebot-Library liest selbstständig regelmässig alle mit dem System verbundenen Ultraschall-Distanzsensoren aus. Die Funktion GetSrfBackValue() gibt den zuletzt am hinteren Distanzsensor gemessenen Wert zurück.

Die Zeit zwischen dem Auslesen zweier Sensoren beträgt etwa 80 ms. Je mehr Sensoren am Roboter verbaut sind, um so seltener wird jeder einzelne Sensor ausgelesen. (Bis zu ca. 320 ms beim blauen Roboter)

> **Hinweis:** Es ist nicht möglich, den exakten Zeitpunkt der Messung vorzugeben. Messungen während der Fahrt sind daher prinzipiell etwas ungenauer.

### Syntax

GetSrfBackValue()

### Parameter

keine

### Rückgabewert

int (`5` bis `1000` (in mm))

### Siehe auch

- [[GetSrfLeftValue()|GetSrfLeftValue]]
- [[GetSrfRightValue()|GetSrfRightValue]]
- [[GetSrfSideValue()|GetSrfSideValue]]
- [[Funktionsübersicht|apireference]]

_Verbesserungen, Änderungsvorschläge und Feature-Requests können direkt an das Elektrolabor E213 gerichtet werden._
