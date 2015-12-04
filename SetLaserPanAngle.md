# SetLaserPanAngle()

### Beschreibung

Legt den Pan-Winkel (also die seitliche Auslenkung) des angeschlossenen Laser-Plugins fest.

> **Hinweis:** Diese Funktion hat nur dann eine Auswirkung, wenn ein Laser Plugin am Roboter installiert ist.

### Syntax

```C++
Eyebot.SetLaserPanAngle(Winkel);
```

### Parameter

_Winkel_: int (`0`° bis `180`°). Ein Wert von `90`° entspricht gerade aus. Grössere Werte führen zu einem Schwenken nach links.

> **Hinweis:** Der auf dem Greifarm-Plugin verbaute Hilfsprozessor verhindert gewisse unzulässige Einstellungen.

### Rückgabewert

nichts

### Siehe auch

- [[SetLaserTiltAngle()|SetLaserTiltAngle]]
- [[Funktionsübersicht|apireference]]

_Verbesserungen, Änderungsvorschläge und Feature-Requests können direkt an das Elektrolabor E213 gerichtet werden._
