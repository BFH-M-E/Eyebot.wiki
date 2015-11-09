# SetSpeed()

### Beschreibung

Legt die gewünschte Geschwindigkeit des Roboters fest. Diese Geschwindigkeit wird anschliessend nach Möglichkeit von den Drehzahlreglern aufrechterhalten.

Die Drehzahlregler sind mit einer Beschränkung für die Winkelbeschleunigung ausgerüstet, so dass sie automatisch für eine Anfahr- sowie Bremsrampe sorgen.

>**Hinweis:** Die beiden Antriebsmotoren des Roboters werden automatisch mittels *Software-Differential-"Getriebe"* so angesteuert, dass sie auch in Kurven die richtige Winkelgeschwindigkeit produzieren.

### Syntax

SetSpeed(_Geschwindigkeit_)

### Parameter

_Geschwindigkeit_: int (`-100` bis `100` in cm/s) oder float (`-1.0f` bis `1.0f` in m/s)

> **Hinweis:** Unzulässige Geschwindigkeiten werden zum nächsten zulässigen Wert geändert.

### Rückgabewert

nichts

### Siehe auch

- [[Stop()|Stop]]
- [[SetMotorState()|SetMotorState]]
- [[SetTailWheelAngle()|SetTailWheelAngle]]
- [[Funktionsübersicht|apireference]]

_Verbesserungen, Änderungsvorschläge und Feature-Requests können direkt an das Elektrolabor E213 gerichtet werden._
