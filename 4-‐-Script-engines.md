# Introduction

When you create an automation, you have to select a scripting engine. A scripting engine is the context in which an automation runs. Supported scripting engines are:
- JavaScript
- C#
- Python
- Lua

TUAT has a general set of methods for a scripting engine, but each scripting engine has its own way of providing these method to the user.
When you edit a script, you are presented with a dialog. When evever you need to write something that has anything to do with the script engine, you can always see the full list of available methods for the selected scripting engine. For this you have to move the slider at the right of the dialog to the left. See example below:

<img width="700" height="380" alt="image" src="https://github.com/user-attachments/assets/787a1e8e-a59f-4877-95be-0a898af70771" />

The examples in the code above the client specific methods are always JavaScript examples even though the selected engine is Python. This is due to the fact that the client provides the example regardless the engine language.

Information about the context in which an automation is running can be seen when editing an automation and the automation is active. This can be seen in the Local tab. This tab shows all local variables within this context.

Example:
```
var motionEntity = 'binary_sensor.hue_motion_sensor_1_motion_3'
var illuminanceEntity = 'sensor.hue_motion_sensor_1_illuminance_3'
var lightEntity = 'light.hal'

var lightHigh = 80
var lightLow = 20

var noMotionLightOffTimer = createTimer('noMotionLightOffTimer', 20)
var warningLightOffTimer = createTimer('warningLightOffTimer', 10)

var motionVariableId = createHAVariable(motionEntity, motionEntity, ['on', 'off'])
var illuminanceVariableId = createHAVariable(illuminanceEntity, illuminanceEntity, [0, 10, 100, 600])
var lightEntityId = createHAVariable(lightEntity, lightEntity, ['on', 'off'])

function motionDetected()
{
  return getVariableValue(motionVariableId) == 'on'
}

function lightOn()
{
  return getVariableValue(lightEntityId) == 'on'
}

function isDark()
{
  return getVariableValue(illuminanceVariableId) <= 0
}
```

<img width="900" height="340" alt="image" src="https://github.com/user-attachments/assets/37cb5a5c-dbc6-422d-a596-aec89c229d87" />
