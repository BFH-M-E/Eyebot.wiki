# PS4JoystickLeftX()

### Beschreibung

Der rote Roboter hat das Board Arduino Mega ADK verbaut. Der ADK hat im Vergleich mit dem Arduino Mega zusätzlich einen USB Host-Controller verbaut. Mit einem PlayStation 4 Controller und einem Bluetooth-Dongle lässt sich der Roboter fernsteuern. 
```
               0                                 127                     
  /*           |                                  |                      */
  /*           |                                  |                      */
  /*           |                                 10                      */
  /*  0-------127------255    =>      128-----245 0 10 -----127          */
  /*           |                                 245                     */
  /*           |                                  |                      */
  /*           |                                  |                      */
  /*          255           
```
### Syntax

PS4JoystickLeftX()


### Parameter

keine

### Rückgabewert

int (`0` bis `255`

### Siehe auch

- [[PS4JoystickLeftY()|PS4JoystickLeftY]]
- [[PS4JoystickRightX()|PS4JoystickRightX]]
- [[PS4JoystickRightY()|PS4JoystickRightY]]
- [[Funktionsübersicht|apireference]]

_Verbesserungen, Änderungsvorschläge und Feature-Requests können direkt an das Elektrolabor E213 gerichtet werden._
