# Introduction

Variables are values that are set by either a client (e.g. a light entity of Home Assistant) or by an automation.
Variables belongs always to a client. Variables can belong to an automation, but can also be 'global' meaning that it doesn't belong to a specific automation.

If a variable is created within a sub automation and it is not 'global', then the variable will belong to the main automation.

Variables can also be made persistant. If the variable is persistent, then the value is stored in the database. When an automation is restarted, the value is retrieved from the database and this value will be the initial value.

A value is created with a 'Data' property. The meaning of this 'Data' depends on the client. E.g. for the Timer client, it will be the timeout in seconds. For the client Home Assistent, it will be the entity id within Home Assistent.

When creating a variable within an automation, you also have the option to add moching values. These values will be selectable within a dropdown when you want to mock a value. See example below:

```
var motionEntity = 'binary_sensor.hue_motion_sensor_1_motion_3'
var motionVariableId = createHAVariable(motionEntity, motionEntity, ['on', 'off'])
```

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/ce44bb1a-2437-4ae0-8841-47e2b5a4331b" />
