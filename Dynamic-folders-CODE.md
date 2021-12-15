## Overview

Dynamic folder (also known as Control center) is a dynamic workspace that is fully controlled by a plugin. It contains touch pages, encoder pages, and wheel tools, just like a normal workspace. However, you cannot add any items to a dynamic folder. The content is defined by the plugin.

A dynamic folder is represented in the UI by a command that you can assign to any touch or physical button. When you press this button on the Loupedeck CT or Live device, the dynamic folder opens.
To close the dynamic folder, press a special Back button or the Home button on the device, make a change in the workspace or use the change page command, or change an active application.

## Plugin API

### Add command folder to aplugin - overview

Add a command folder to a plugin:

1. Add a class inherited from the `PluginDynamicFolder` class to the plugin project:

```
public class TaskSwitcherDynamicFolder : PluginDynamicFolder
```

2. Set the folder parameters through the base class constructor parameters:

```
public TaskSwitcherDynamicFolder()
{
    this.DisplayName = "Alt+Tab";
    this.GroupName = "System";
    this.Navigation = PluginDynamicFolderNavigation.EncoderArea;
}
```

3. Define the commands, adjustments, and wheel tools for this workspace.
4. (Optional) Define the display names and images for the actions and how the actions are executed.

### Loading and unloading

* To execute some code at folder loading, override the `Load` method (called during the plugin load).
* To execute some code at folder unloading, override the `Unload` method (called during the plugin unload).

Do not execute any code in the dynamic folder constructor, except setting the folder parameters.