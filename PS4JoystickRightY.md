# PS4JoystickRightY()

### Beschreibung

Der rote Roboter hat das Board Arduino Mega ADK verbaut. Der ADK hat im Vergleich zum Arduino Mega zusätzlich einen USB Host-Controller verbaut und erlaubt es mit einem USB Bluetooth-Dongle und einem PlayStation 4 Controller den Eyebot fernzusteuern. 

Das Gampepad wird einmalig mit dem Bluetooth-Dongle gepairt und kann anschliessend per Druck auf die PS Taste mit dem Roboter verbunden werden. Kommt eine Verbindung zustande leuchtet die RGB Led auf der Rückseite des Gamepads Blau.

Die Funktion PS4JoystickRightY() liefert die Position des rechten Joysticks auf der Y-Achse zurück.

### Syntax

PS4JoystickLeftY()


### Parameter

keine

### Rückgabewert

Ist das Gamepad nicht mit dem Eyebot verbunden liefert die Funktion 127 zurück. 
Bei einer Verbindung sind die Rückgabewerte wie folgt:

int (`0` bis `255`)

```
   Joystick Rechts Y-Achse
  
            0                                  
            |                            
            |                        
            |                            
    -------127------    
            |               
            |               
            |                           
           255          
```
Allfällige mechanische Ungenauigkeiten müssen Softwaremässig korrigiert werden.

### Siehe auch

- [[PS4JoystickLeftX()|PS4JoystickLeftX]]
- [[PS4JoystickLeftY()|PS4JoystickLeftY]]
- [[PS4JoystickRightX()|PS4JoystickRightX]]
- [[Funktionsübersicht|apireference]]

_Verbesserungen, Änderungsvorschläge und Feature-Requests können direkt an das Elektrolabor E213 gerichtet werden._