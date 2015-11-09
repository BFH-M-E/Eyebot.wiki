# GetButtonPresses()

### Beschreibung

Auf dem Display verfügen einige _Tasks_ über Taster, welche vom Benutzer verwendet werden können. Jeder dieser Taster verfügt über eine Zählervariable, welche bei jedem Tasterdruck um eins erhöht wird. Neustarten des Systems setzt alle Zähler auf null zurück.

Die GetButtonPresses() Funktion liefert für den gewählten Taster die bisherige Anzahl Tastendrücke zurück.

### Syntax

GetButtonPresses(_Form_, _Button_)

### Parameter

_Form_: Die _Form_, welche die auszulesenden Taster enthält. Gültige Werte sind `3` und `4` (entsprechend den 'Aufgaben').

_Button_: Der Taster, welcher ausgelesen werden soll. Gültige Werte sind `1`, `2`, `3` und `4`.

### Rückgabewert

int: Anzahl Tasterdrücke seit dem letzten Systemstart

### Siehe auch

- [[IsTask1Enabled()|IsTask1Enabled]]
- [[IsTask2Enabled()|IsTask2Enabled]]
- [[IsTask3Enabled()|IsTask3Enabled]]
- [[IsTask4Enabled()|IsTask4Enabled]]
- [[Funktionsübersicht|apireference]]

_Verbesserungen, Änderungsvorschläge und Feature-Requests können direkt an das Elektrolabor E213 gerichtet werden._
