TODO: Remove XML part, validate API signatures

## Overview

Profile action is a special sub-type action with parameters.

Unlike normal actions with parameters:

* The UI does not show all the possible parameter values in the actions list
* It may not be possible to predict the parameter list
* You enter the parameters on the UI
* Profile actions with actual parameters are stored in application profiles

These actions are called _profile_ actions because the actual profile actions are stored in application _profiles_.

You can easily convert existing commands with parameters (e.g. `ApplyDevelopPreset` in Lightroom plugin) to `list` type profile actions by adding the `profileActionType="list"` attribute to the command definition in the `PluginConfiguration.xml` file.

## Profile action types

* `"text"` - any text; represented on the UI as a label and a text box
* `"list"` - one of the texts from the selected list; the text is shown on the UI as a label and a combo box. 
* `"shortcut"` - any keyboard shortcut, for example `ControlOrCommand+Shift+KeyI`
* `"execute"` - path to the executable file to run. It is also a `list` that returns the list of installed applications.
* `"tree"` - multi-level selection, such as 2 combo boxes

## Labels

You can add a label to a profile action to be shown on the UI. For example:

* `"text;Enter chat message to send:"`
* `"list;Select album to play:"`
### Create profile action (text, list)

Add the `profileActionType` attribute to the action definition in the `PluginConfiguration.xml` file, or add the `MakeProfileAction` method call if you create the action from code.

* In the `PluginConfiguration.xml` file:

```
<actions>
    <group displayName="Chat">
        <command name="SendChatMessage" profileActionType="text;Chat message to send:" />
    </group>
</actions>
```

* In the code:

```
var action = new PluginAction(true, "SendChatMessage", "Send Chat Message", "", "Chat", true, false, null, null, DeviceType.All).MakeProfileAction("text;Chat message to send:"));
```

* For `list` type of profile commands, the plugin must return the parameter list in the `GetActionParameterValues` method.

```
public override PluginActionParameter[] GetActionParameterValues(String actionName)
{
    switch (actionName)
    {
        case "StartPlaylist":
            return this._playlists.Select(playlist => new PluginActionParameter(playlist.Name, playlist.DisplayName, "")).ToArray();
/.../
```

### Create a profile action (tree)

A profile action of type `tree` must be implemented as a dynamic action.

In the plugin project, create a `DynamicActions` folder and create there a class based on either the `PluginDynamicCommand` or `PluginDynamicAdjustment` base class.

#### Example

```
src\Plugins\DefaultWinPlugin\DynamicActions\WindowsSettingsApplicationDynamicCommand.cs
```

In this example, we create a `WindowsSettingsApplicationDynamicCommand` profile command. This command starts a Windows Settings application.1

Windows Settings applications are separated by categories, so you need a 2-level selection:

* on the first level, select the category
* on the second level, select the application within that category

The action parameter is the URI that starts the Windows Settings application. For example `ms-settings:appsfeatures` starts the Apps & Features settings application.

1. We create a class:

```
public class WindowsSettingsApplicationDynamicCommand : PluginDynamicCommand
```

2. We define a dictionary that contains all the applications. The `WindowsSettingsApplication` helper class contains information about one application: the category name, the application display name, and the URI to start the application.

```
private readonly Dictionary<String, WindowsSettingsApplication> _applications = new Dictionary<String, WindowsSettingsApplication>();
```

3. We create a constructor where the command display name and group name are defined. Mark this command as a `tree` profile action in the constructor:

```
public WindowsSettingsApplicationDynamicCommand()
{
    this.DisplayName = "Windows Settings Application";
    this.GroupName = "System";

    this.MakeProfileAction("tree");
}
```

4. We fill in the applications list in the `OnLoad` method. Reading the applications list is not in the scope of this example.

```
protected override Boolean OnLoad()
{
    this._applications.Clear();
    
    var applications = this.GetApplications();
    
    foreach (var application in applications)
    {
        this._applications[application.ApplicationUri] = application;
    }
}
```

5. We create the tree data structure:

* We create a `PluginProfileActionTree` class instance that represents the data. The constructor parameter is the text that is shown as the title of the profile action edit window,
* We define data levels. In our case there are 2 levels - the first is the category, the second is the application within the category.
* We go through the categories and:
    * Create a tree node for each category in the tree root node
    * Populate the category node with application items

```
protected override PluginProfileActionData GetProfileActionData()
{
    // create tree data

    var tree = new PluginProfileActionTree("Select Windows Settings Application");

    // describe levels

    tree.AddLevel("Category");
    tree.AddLevel("Application");

    // add data tree

    var categoryNames = this._applications.Values.Select(a => a.CategoryName).Distinct(StringExtensions.StringComparerNoCase);

    foreach (var categoryName in categoryNames)
    {
        var node = tree.Root.AddNode(categoryName);

        var items = this._applications.Values.Where(a => a.CategoryName.EqualsNoCase(categoryName));

        foreach (var item in items)
        {
            node.AddItem(item.ApplicationUri, item.ApplicationName, null);
        }
    }

    // return tree data

    return tree;
}
```

6. We define the display names for each parameter:

```
protected override String GetCommandDisplayName(String actionParameter, PluginImageSize imageSize) => this._applications.TryGetValue(actionParameter, out var application) ? application.ApplicationName : null;
```

7. We define how to execute the command. In this example, it simply starts the application URI:

```
protected override void RunCommand(String actionParameter) => Process.Start(actionParameter);
```
