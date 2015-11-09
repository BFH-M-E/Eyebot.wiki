# Init()

### Beschreibung

Initialisiert das Eyebot-System und startet das zugrundeliegende Betriebssystem.

Diese Funktion wird niemals 'fertig'. Code nach dieser Funktion wird daher __nicht ausgeführt__!

Diese Funktion initialisiert unter anderem die serielle Schnittstelle auf die gleiche Art, wie es `Serial.begin (9600);` machen würde.

>**Hinweis:** Die Nutzung eines Betriebssystemes hat einige Nebeneffekte. Sollte sich ein Teil des Systems anders verhalten als gewohnt, könnte es ein Effekt des Betriebssystems sein.

### Syntax

Init(_Color_)

### Parameter

_Color_: Die Farbe des Roboters. Gültige Werte sind:
- `RobotColor::Red`
- `RobotColor::Green`
- `RobotColor::Blue`
- `RobotColor::Black`
- `RobotColor::Gold`

### Rückgabewert

nichts

### Beispiel

```c++
void setup ()
{
  Eyebot.Init (RobotColor::Blue);

  // Code mach Init() wird niemals ausgeführt!
}
```

### Siehe auch

- [[Funktionsübersicht|apireference]]

_Verbesserungen, Änderungsvorschläge und Feature-Requests können direkt an das Elektrolabor E213 gerichtet werden._
