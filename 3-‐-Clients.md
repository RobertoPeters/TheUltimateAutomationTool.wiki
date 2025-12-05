# Introduction

A Client can be seen as connector to the outside world. This can be an external server (like MQTT) or a database. Clients that are available in TUAT:
- Generic
- Timer
- Home Assistant
- MQTT
- Sqlite Database

Each client can have its own type of action it can perform. In scripting the (JavaScript) prototype is:
```executeOnClient(clientId, variableId, command, parameter1, parameter2, parameter3)```
And the client can add supported method. Example of a supported method by Home Assistant client:
```
//haClientCallService(null, 'light', 'turn_on', { "entity_id": "light.my_light", "brightness_pct": 20})")
haClientCallService = function(variableId, parameter1, parameter2, parameter3, clientId)
{
  if (clientId == null) { clientId = 3 }
   return executeOnClient(clientId, variableId, 'callservice', parameter1, parameter2, parameter3)
}
```

Note that for each scripting engine (language) the prototype can be different.

# Generic client

The Generic client is a system client and can not be removed or changed. This client can only hold variables.

## Implemented support method

```
//createVariable("testVar")
createVariable(name, data, mockingOptions, clientId)
```

## Timer client

The Timer client is a system client and can not be removed or changed. This client is used for timers. The data that is used to create a variable (timer) is the default timeout value in seconds.

## Implemented support method

```
//createTimer('timer1', 10)
var timer1 = createTimer(name, data, mockingOptions, clientId)
```
createTimer returs the variable id of the timer. This variable id can then be used for the other supported functions:

```
// start a timer.
//startTimer(timer1) or startTimer(timer1, 10)
startTimer(variableId, parameter1, parameter2, parameter3, clientId)

//stop a timer.
//stopTimer(timer1)
stopTimer(variableId, parameter1, parameter2, parameter3, clientId)
```

# Home Assistant client

todo

# MQTT client

todo

# Sqlite database client

todo
