## Overview

Plugins provide support for external applications, devices, and cloud services. The Loupedeck service automatically loads all the plugins that it finds during the Loupedeck startup.

A plugin is a .NET Framework 4.7.2 class library that contains at least 1 class that implements a specific interface.

Write plugins in C# 7.3. In theory any other .NET language should also be possible (C++, Visual Basic, [etc.](https://en.wikipedia.org/wiki/List_of_CLI_languages)).

#### Multiplatform support

There is a separate Loupedeck software version for Windows and MacOS. Loupedeck is written in .NET/C# and is designed to have as much common multiplatform code as possible. Platform-specific code is isolated and available through several interfaces.

The Loupedeck design allows plugins to be multiplatform and have the same source code for both Windows and MacOS. In addition to the standard .NET Framework features, plugins get a number of platform-specific features from the Loupedeck core, such as sending keyboard shortcuts, getting application start/exit events, and so on.

## Plugins and Loupedeck devices

Plugins do not have direct access to Loupedeck devices.

Instead, they contain several **actions** that control the external device.

There are 2 types of actions:
* **commands** - apply to buttons and perform "do something" or "switch something" actions
* **adjustments** - apply to encoders (dials) and perform "change a value" actions

A plugin gives the Loupedeck service a list of supported actions on startup. Although not recommended, this list can be changed at any moment, and there is a way to inform the service about the change.

When you customize the device layout, you assign actions to the device controls. When a device control is pressed or rotated, the service translates this to a command or adjustment and sends it to the plugin that performs the action.

![Loupedeck plugins](Loupedeck-plugins-1.png)

## Communication with an external application

Loupedeck plugins communicate with external applications (and/or devices and/or cloud services) with one or more of the following ways:
* Send keyboard shortcuts, MIDI or HTTP messages to the application
* Call any kind of API that the application exposes
* Communicate with plugins inside the application, if the application has a plugin system

A typical Loupedeck plugin consists of 2 parts:
* Loupedeck plugin (written in C#), required
* Photo editing application plugin (written in any language the application supports), optional

A Loupedeck plugin gets actions from the Loupedeck core, and then either translates them to the application plugin using sockets or other IPC interface, or sends keyboard shortcuts to the application.

An application plugin translates the actions it gets from IPC to internal application API calls.

![Loupedeck plugins](Loupedeck-plugins-2.png)
