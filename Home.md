Welcome to the TheUltimateAutomationTool wiki!
# Introduction

The Ultimate Automation Tool (TUAT) is a tool to simplify home automations. TUAT supports several kinds of automation methods like State Machine and Flows, but also several kinds of scripting languages like JavaScript and Python.

Check out the TUAT Video Channel on youtube (https://www.youtube.com/channel/UCqv-Tf5SnPZXOgMJXbOAtNw)

(wiki is under construction)

Example:

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/5cc58209-1ae2-4872-98ea-1bda76ff04b3" />

# Concept

Every application has its strengths and lesser capabilities. TUAT focuses on automations. For interfacing with the outside world it uses well known interfaces like MQTT and Home Assistant. Many application can hook op to an MQTT server (applications like Homey and Home Assistant) and Home Assistant is well known for the amount of integrations with other appliances.

Components within TUAT are:
- Clients
- Variables
- Automations
- Script Engines

## Clients

Clients are kind of connectors to the outside world. This can be an external server like MQTT or a (internal) database. Each client can have its own set of action it can perform (like turning a light on in Home Assistant)

## Variables

Variables are an important part of TUAT. Each automation depends heavily on variables. Variables are always connected to a client (like the state of an entity within Home Assistant). Variables can either be persistant or not.

## Automations

Automations determine the actions TUAT should be perform. E.g. if motion is detected (e.g. variable X is 'on'), then light Y should be turned on.
TUAT supports several kind of automation methods (e.g. state machine or flows).
An automation is either a main automation or a sub automation. All automations (main or sub) can activate a sub automation. This improves the re-use of automations. A sub automation can have input variables and/or output variables.

## Script Engines.

All automations require a script engine (although with flow automations, the user does not need scripting). The user defines which type of script engine to use for an automation. Each script engine has its own script language support (e.g. JavaScript or Python)
