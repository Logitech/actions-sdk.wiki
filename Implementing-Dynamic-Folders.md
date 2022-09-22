## Overview

Dynamic folder (also known as "Control center") is a dynamic workspace that is fully controlled by plugin.

* Like a normal workspace, dynamic folder contains touch pages, encoder pages and wheel tools.
* Unlike a normal workspace, users cannot add any items to it, the whole content is defined by plugin.

Dynamic folder is represented in UI by a command that can be assigned to any touch or physical button. Dynamic folder is opened by pressing this button on the CT or Live device. Dynamic folder is closed by pressing special "Back" button, by pressing device Home button, by executing any change workspace or change page command, or when active application is changed.

## Implementation

### Add command folder to plugin

To add a command folder to a plugin, developer needs to:

1. Add a class inherited from `PluginDynamicFolder` class to the plugin project;

```
public class TaskSwitcherDynamicFolder : PluginDynamicFolder
```

2. Set folder parameters in constructor:

```
public TaskSwitcherDynamicFolder()
{
    this.DisplayName = "Alt+Tab";
    this.GroupName = "System";
    this.Navigation = PluginDynamicFolderNavigation.EncoderArea;
}
```

3. Define commands, adjustments and wheel tools that this workspace will contain;
4. (optionally) Define actions display names, images, action behavior.

### Loading and unloading

* To execute some code at folder loading, override `Load` method (is called during plugin load).
* To execute some code at folder unloading, override `Unload` method (is called during plugin unload).

Do not execute any code in dynamic folder constructor, except setting folder parameters.

### Activation and deactivation

* To execute some code at folder activation, override `Activate` method (is called when the first instance of folder is open on the connected devices).
* To execute some code at folder deactivation, override `Deactivate` method (is called when the last instance of folder is closed on the connected devices).

As an example, in `Activate` method you may want to subscribe to application events, and in `Deactivate` method to unsubscribe from those. Plugin does not need to process application events if dynamic folder is not visible on the device.

### Folder button display name and image

By default, button that opens dynamic folder shows the dynamic folder display name defined in constructor:

```
public NumpadDynamicFolder()
{
    this.DisplayName = "Numeric Pad";
    this.Navigation = PluginDynamicFolderNavigation.None;
}
```
![Button with display name](images/DynamicFoldersButton1.png)

However, it is possible to change the display name runtime by overriding `GetButtonDisplayName` method:

```
public override String GetButtonDisplayName(PluginImageSize imageSize) => $"{this.ChannelCount} Channels";
```

It is also possible to use an image instead of text in this button by overriding `GetButtonImage` method, for example:

```
protected override BitmapImage GetButtonImage(PluginImageSize imageSize)
{
    var bitmapImage = EmbeddedResources.ReadImage("Loupedeck.DemoPlugin.Images.ButtonImage.png");
    return bitmapImage;
}
```

These methods should return `null` if display name or image are not available.

### Navigation modes

The following modes are available:

* `None` -  navigation is fully done by plugin developer.
* `ButtonArea` - "Back" button is automatically inserted on every touch page in the left top corner. This is the default mode.
* `EncodeArea` - "Back" button is automatically inserted at the top of the left encoder page area. This is possible only if dynamic folder does not define any encoder actions (neither rotation nor reset ones).

Navigation mode can be changed by setting `Navigation` property in the constructor.

### Adding navigation buttons in code

If plugin developer set navigation mode to `None`, then she can insert navigation buttons in code.

The following action names should be used:

* `PluginDynamicFolder.NavigateUpActionName` - for "Back" button;
* `PluginDynamicFolder.NavigateLeftActionName` - for "Previous Touch Page" button;
* `PluginDynamicFolder.NavigateRightActionName` - for "Next Touch Page" button;

### Define commands, adjustments and wheel tools

Use the following methods:

* `GetButtonPressActionNames` - to define touch button commands;
* `GetEncoderRotateActionNames` - to define encoder adjustments;
* `GetEncoderPressActionNames` - to define encoder "reset" commands;
* `GetWheelToolNames` - to define wheel tools.

Plugin developer should use these methods to create action names:

* `CreateCommandName` - for commands;
* `CreateAdjustmentName` - for adjustments.

Dynamic folder will automatically create more pages if actions do not fit one page.

Dynamic folder will automatically add navigation actions depending on selected navigation mode.

```
public override IEnumerable<String> GetButtonPressActionNames()
{
    return new[]
    {
        PluginDynamicFolder.NavigateUpActionName,
        this.CreateCommandName("7"),
        this.CreateCommandName("8"),
        this.CreateCommandName("9"),
        this.CreateCommandName("."),
        this.CreateCommandName("4"),
        this.CreateCommandName("5"),
        this.CreateCommandName("6"),
        this.CreateCommandName("0"),
        this.CreateCommandName("1"),
        this.CreateCommandName("2"),
        this.CreateCommandName("3")
    };
}
```

Dynamic page can inform service that list of actions or wheel tools has changed by calling these methods:

* `ButtonActionNamesChanged` - for commands (including "reset" commands of encoders)
* `EncoderActionNamesChanged` - for adjustments

### Define action display names and images

Dynamic folder can define display names and images for commands and adjustments by overriding the following methods:

* `GetCommandDisplayName`
* `GetCommandImage`
* `GetAdjustmentDisplayName`
* `GetAdjustmentImage`

These methods should return `null` if display name or image are not available.

Service first tries to get image and then (if no image is available) uses display name to generate button image.

```
public override String GetCommandDisplayName(String actionParameter, PluginImageSize imageSize) =>
    this.TryGetNativeApplication(actionParameter, out var app) ? app.DisplayName : "Unknown";

public override BitmapImage GetCommandImage(String actionParameter, PluginImageSize imageSize) =>
    this.TryGetNativeApplication(actionParameter, out var app) ? app.Icon?.ToImage() : null;
```

### Define adjustment values

To return adjustment value, override `GetAdjustmentValue` method:

```
public override String GetAdjustmentValue(String actionParameter) =>
    this.TryGetVolume(actionParameter, out var volume) ? volume.ToString("D") : null;
```

To inform service that adjustment value has changed, call `AdjustmentValueChanged` method:

```
private void OnVolumeChanged(Object sender, VolumeMixerItemEventArgs e) =>
    this.AdjustmentValueChanged(e.Id);
```

### Execute commands and apply adjustments

* `RunCommand` - override this method to execute commands
* `ApplyAdjustment` - override this method to apply adjustments

```
public override void RunCommand(String actionParameter)
{
    if (Int32.TryParse(actionParameter, out var processId))
    {
        this._nativeMethods.ActivateProcess(processId);
    }
}
```

## Closing the Dynamic Folder

The folder can also be closed programmatically with: `this.Close();`

This might be useful when the dynamic folder is used to switch between several options. But please be consistent with the use. The recommendation is to either close the folder after each command or don't close it at all and let the user navigate out of it.

```
public override void RunCommand(String actionParameter)
{
    # execute the selected command here
    
    # close the folder after the command
    this.Close();
}
```

There's no programmatic way to open the folder but the Loupedeck Service controls this.


## Low level events

As alternative to reacting to actions, plugin developer might choose to react to low level commands:

* `ProcessButtonEvent` - override to process physical button presses;
* `ProcessEncoderEvent` - override to process encoder rotations;
* `ProcessTouchEvent` - override to process touch events.
    * TouchDown
    * TouchUp
    * LongPress
    * LongRelease
    * Tap
    * DoubleTap
    * Move
    * HorizontalSwipe
    * VerticalSwipe
    * TwoFingerTap

If dynamic folder handles low level event, it should return `true`.

```
public override Boolean ProcessButtonEvent(String actionParameter, DeviceButtonEvent buttonEvent)
{
    if (buttonEvent.IsPressed)
    {
        this.SendKeyboardShortcut(actionParameter);
        return true;
    }

    return false;
}
```
