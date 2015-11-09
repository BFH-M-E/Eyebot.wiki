# SetTailWheelAngle()

### Beschreibung

Legt den Winkel des Heck-Rades fest. Mit Hilfe dieser Funktion lassen sich daher Kurven fahren.

>**Hinweis:** Die beiden Antriebsmotoren des Roboters werden automatisch mittels *Software-Differential-"Getriebe"* so angesteuert, dass sie auch in Kurven die richtige Winkelgeschwindigkeit produzieren.

### Syntax

SetTailWheelAngle(_Winkel_)

### Parameter

_Winkel_: int (`-45` bis `45` in Grad), `0` entspricht gerade aus, negative Werte führen zu einer Linkskurve, positive zu einer Rechtskurve

> **Hinweis:** Unzulässige Werte werden zum nächsten zulässigen Wert geändert.

### Rückgabewert

nichts

### Siehe auch

- [[Stop()|Stop]]
- [[SetSpeed()|SetSpeed]]
- [[Funktionsübersicht|apireference]]

_Verbesserungen, Änderungsvorschläge und Feature-Requests können direkt an das Elektrolabor E213 gerichtet werden._
