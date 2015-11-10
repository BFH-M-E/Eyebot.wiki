# SetDisplayString()

### Beschreibung

Auf dem Display sind verschiedene _String_-Elemente vorhanden. Diesen kann ein Text zugewiesen werden, welchen sie auf dem Display anzeigen.

Die SetDisplayString Funktion legt den anzuzeigenden Wert eines _String_-Elements fest.

>**Hinweis:** Es können nur Ganzzahlen ausgegeben werden.

### Syntax

SetDisplayString(_Index_, _Wert_)

### Parameter

_Index_: Die _Form_, welche die auszulesenden Taster enthält. Gültige Werte sind `0` bis `17` (entsprechend folgender Tabelle):

| ID            | Inhalt         | Form   |
| :-:           |:-:             |:-:     |
| String0       | Akku           | 0      |
| String1       | Akku           | 1      |
| String2       | L              | 1      |
| String3       | R              | 1      |
| String4       | X              | 1      |
| String5       | Y              | 1      |
| String6       | Akku           | 2      |
| String7       | Akku           | 3      |
| String8       | UserString3    | 3      |
| String9       | UserString4    | 3      |
| String10      | UserString1    | 3      |
| String11      | UserString2    | 3      |
| String12      | Akku           | 4      |
| String13      | UserString1    | 4      |
| String14      | UserString2    | 4      |
| String15      | UserString3    | 4      |
| String16      | UserString4    | 4      |
| String17      | N/A            | 5      |

_Wert_: Der auszugebende Wert (_int_, `-32768` bis `32767`)

### Rückgabewert

nichts

### Beispiel

```C++
// Den Wert 1024 an den String L auf Form 1 senden (siehe Tabelle)
Eyebot.SetDisplayString(2, 1024);
```

### Siehe auch

- [[Funktionsübersicht|apireference]]

_Verbesserungen, Änderungsvorschläge und Feature-Requests können direkt an das Elektrolabor E213 gerichtet werden._
