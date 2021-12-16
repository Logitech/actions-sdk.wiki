## Overview

You can customize several plugin properties by editing the `PluginConfiguration.json` file.

The contents of the `PluginConfiguration.json` file are described in the Reference section: [PluginConfiguration.json](https://github.com/Loupedeck/LoupedeckPluginSdk4/tree/master/DemoPlugin/Step02/DemoPlugin/PluginConfiguration.json)

The full source code for this topic is at: [DemoPlugin/Step02](https://github.com/Loupedeck/LoupedeckPluginSdk4/tree/master/DemoPlugin/Step02)

You can find the `PluginConfiguration.json` file here: [PluginConfiguration.json](https://github.com/Loupedeck/LoupedeckPluginSdk4/tree/master/DemoPlugin/Step02/DemoPlugin/PluginConfiguration.json)

## Steps

1. Open the Demo plugin solution in Visual Studio.

1. In the Solution Explorer, double-click the "PluginConfiguration.json" file.

1. Modify the "pluginDisplayName" property to change the plugin display name. As an example, let's change "Demo" to "Demo Plugin".

1. If you want your plugin to support only some Loupedeck consoles, modify the "supportedDevices" property. Loupedeck20 stands for Loupedeck CT and Loupedeck 30 - for Loupedeck Live. 

```
{
  "pluginDisplayName": "Demo Plugin",
  "supportedDevices": "Loupedeck20,Loupedeck30"
}
```
