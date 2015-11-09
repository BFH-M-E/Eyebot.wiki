# Stop()

### Beschreibung

Lässt den Roboter anhalten. Die Winkelverzögerung der Räder ist begrenzt, so dass der Roboter mittels einer Bremsrampe abgebremst wird.

Auch im Stillstand sind die Motorregler aktiv und versuchen eine Winkelgeschwindigkeit (von null) beizubehalten. Der Roboter sollte daher im eingeschalteten Zustand nicht von Hand verschoben werden.

>**Hinweis:** um den Roboter im eingeschalteten Zustand verschieben zu können, steht die Funktion [[SetMotorState()|SetMotorState]] zur Verfügung.

### Syntax

Stop()

### Parameter

nichts

### Rückgabewert

nichts

### Siehe auch

- [[SetMotorState()|SetMotorState]]
- [[SetSpeed()|SetSpeed]]
- [[SetTailWheelAngle()|SetTailWheelAngle]]
- [[Funktionsübersicht|apireference]]

_Verbesserungen, Änderungsvorschläge und Feature-Requests können direkt an das Elektrolabor E213 gerichtet werden._
