# GetButton()

### Beschreibung

Liest den aktuellen Zustand des angegebenen PCB-Taster ein.

> **Achtung Fehlerquelle:** Gemeint sind die Taster auf dem PCB, _nicht_ die Software-Knöpfe auf dem Display!

### Syntax

GetButton(_Button_)

### Parameter

_Button_: Der auszulesende Taster. Gültige Werte sind:

- `Button1`
- `Button2`

> **Hinweis:** Aufgrund eines Fehlers bei der Beschriftung des PCBs sind zwei Taster mit _BTN1_ beschriftet. Der einzelne Taster, welcher sich in der Nähe der Sicherung befindet ist _im Gegensatz zu seiner Beschriftung_ `Button3`. Er löst einen Software-Reset aus.

### Rückgabewert

`true` oder `false`

### Siehe auch

- [[GetButtonPresses()|GetButtonPresses]]
- [[Funktionsübersicht|apireference]]

_Verbesserungen, Änderungsvorschläge und Feature-Requests können direkt an das Elektrolabor E213 gerichtet werden._
