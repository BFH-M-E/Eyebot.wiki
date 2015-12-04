# Eyebot API Referenz

Hier sind die zum Umgang mit der Eyebot Library hilfreichen Funktionsaufruft aufgeführt.

---

### Benutzerschnittstelle

###### Taster / LED

- [[SetLed()|SetLed]]
- [[GetButton()|GetButton]]

###### Display

- [[SetDisplayString()|SetDisplayString]]
- [[GetCurrentForm()|GetCurrentForm]]
- [[GetButtonPresses()|GetButtonPresses]]

###### Aufgaben (Tasks)

- [[IsTask1Enabled()|IsTask1Enabled]]
- [[IsTask2Enabled()|IsTask2Enabled]]
- [[IsTask3Enabled()|IsTask3Enabled]]
- [[IsTask4Enabled()|IsTask4Enabled]]

---

### Antrieb

###### Motoren

- [[SetMotorState()|SetMotorState]]
- [[Stop()|Stop]]
- [[SetSpeed()|SetSpeed]]
- [[SetTailWheelAngle()|SetTailWheelAngle]]

###### Encoder (Odometrie)

- [[GetDrivenDistance()|GetDrivenDistance]]
- [[GetEncoderValueLeft()|GetEncoderValueLeft]]
- [[GetEncoderValueRight()|GetEncoderValueRight]]

---

### Sensoren

###### Liniensensoren

- [[GetLineSensor()|GetLineSensor]]
- [[SetLineSensorState()|SetLineSensorState]]

###### SRF08 Ultraschall-Distanzsensoren

- [[GetSrfLeftValue()|GetSrfLeftValue]]
- [[GetSrfRightValue()|GetSrfRightValue]]
- [[GetSrfSideValue()|GetSrfSideValue]]
- [[GetSrfBackValue()|GetSrfBackValue]]

---

### Hilfsfunktionen

###### Initialisierung

- [[Init()|Init]]

###### Energieversorgung

- [[GetBatteryVoltage()|GetBatteryVoltage]]
- [[SetTracoState()|SetTracoState]]

---

### PS4 Controller

###### Joystick

- [[PS4JoystickLeftX()|PS4JoystickLeftX]]
- [[PS4JoystickLeftY()|PS4JoystickLeftY]]
- [[PS4JoystickRightX()|PS4JoystickRightX]]
- [[PS4JoystickRightY()|PS4JoystickRightY]]

---

### Plugins

###### Greifarm

 - [[SetGrabberLiftAngle()|SetGrabberLiftAngle]]
 - [[SetGrabberGrabAngle()|SetGrabberGrabAngle]]

###### Laser

 - [[SetLaserPanAngle()|SetLaserPanAngle]]
 - [[SetLaserTiltAngle()|SetLaserTiltAngle]]
 - [[EnableLaser()|EnableLaser]]
 - [[DisableLaser()|DisableLaser]]

---