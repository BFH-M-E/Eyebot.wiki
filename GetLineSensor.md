# GetLineSensor()

### Beschreibung

Liest den aktuellen Zustand des angegebenen Liniensensors ein.

Die vorgesehenen Liniensensoren senden mit Hilfe einer Leuchtdiode ein Lichtsignal aus, welches von einem Objekt reflektiert und anschliessend über einen Fototransistor wieder empfangen wird. Die dazu verwendete Leuchtdiode kann mit Hilfe der Funktion [[SetLineSensorState()|SetLineSensorState]] ein- und ausgeschaltet werden.

### Syntax

GetLineSensor(_Sensor_)

### Parameter

_Sensor_: Der auszulesende Sensor. Gültige Werte sind:

- `LineSensor1`
- `LineSensor2`
- `LineSensor3`
- `LineSensor4`

### Rückgabewert

int (`0` bis `1023`)

### Siehe auch

- [[SetLineSensorState()|SetLineSensorState]]
- [[Funktionsübersicht|apireference]]

_Verbesserungen, Änderungsvorschläge und Feature-Requests können direkt an das Elektrolabor E213 gerichtet werden._
