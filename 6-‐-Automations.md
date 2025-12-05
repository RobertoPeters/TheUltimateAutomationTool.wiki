# Introduction

Automations are the hart of TUAT. This is what TUAT is all about. Here the user implements what should happen and when it should happen.
E.g. when should a light be turned on or off.

Each automation has its own kind of automation (how an automation should be created like State Machine or Flows) and its own scripting engine (used language like Javascript or Python).

An automation can be a sub automation. Meaning it will not run automatically, but is called from within another automation. This can be a main automation (non sub automation) or a sub automation. A sub automation can have input and/or output parameters. E.g. a sub automation to turning a light on:

<img width="1267" height="699" alt="image" src="https://github.com/user-attachments/assets/3ff60264-330f-484d-98d9-ebf994df9ea9" />

The script variables 'entity' and 'brightness' are automatically created. If the calling automation does not provide these values, then it will be created with the default value. This is also usefull for testing the sub automation stand alone. This can be done by issuing a 'Restart' of the automation.
The output parameters are not automatically created.

TUAT supports several kinds of automations:
- State Machine (Grafcets)
- Flows
- Free scripting

Each automation type can use a sub automation regardless the automation type of the sub automation. So can a State Machine use a Flow sub automation and the other way around.