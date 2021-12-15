## Overview

Profile action is a special sub-type of actions with parameters.

Unlike normal "actions with parameters":

* UI does not show all possible parameter values in the actions list;
* in most cases it is not possible to predict parameter list;
* parameters are entered by users in UI;
* profile actions with actual parameters are stored in application profiles.

They are called _profile_ actions because the actual profile actions are stored in application _profiles_.

Existing "commands with parameters" (e.g. `ApplyDevelopPreset` in Lightroom plugin) can be easily converted to profile actions of `list` type by adding `profileActionType="list"` attribute to command definition in `PluginConfiguration.xml` file.

## Profile action types

* `"text"` - any text, is represented in UI as a label and a text box
* `"list"` - one of the texts from the selected list, text is represented in UI as a label and a combo box. UI gets list of strings from the
* `"shortcut"` - any keyboard shortcut, e.g. `ControlOrCommand+Shift+KeyI`
* `"execute"` - path to executable file to run; it is also a `list` that returns list of installed applications
* `"tree"` - multi-level selection (e.g. 2 comboboxes)

## Labels

Profile action type can be complemented with a label to show in UI, e.g.:

* `"text;Enter chat message to send:"`
* `"list;Select album to play:"`

### Plugin API methods

* `GetProfileActionData` WebSocket API method uses `PluginDynamicCommand.GetProfileActionData()` method for commands and `PluginDynamicAdjustment.GetProfileActionData()` method for adjustments.
* `GetProfileActionList` WebSocket API method uses `Plugin.GetActionParameterValues()` method to get the parameter list.

## UI

* UI gets information about profile action templates from GetApplicationData or GetProfileData methods.

* UI gets list of available profile action templates from `profile-layout-layoutModes-actions-profileCommandTemplates` list or `profile-layout-layoutModes-actions-profileAdjustmentTemplates` list:

```
"profileCommandTemplates": [
  {
    "name": "$@generic___@MidiMessage",
    "displayName": "MIDI Message",
    "description": "",
    "groupName": "General",
    "superGroupName": "General Actions",
    "isCommand": true,
    "profileActionType": "midi"
  },
  {
    "name": "$@generic___@ExecuteApplication",
    "displayName": "Start application",
    "description": "",
    "groupName": "General",
    "superGroupName": "General Actions",
    "isCommand": true,
    "profileActionType": "list;Select application to start:"
  }
],
```

Name of action from this list is used in `CreateProfileCommand` or `CreateProfileAdjustmnent` call.

* UI gets list of profile actions added to a profile from `profile-layout-layoutModes-actions-profileCommands` list or `profile-layout-layoutModes-actions-profileAdjustment` list:

```
"profileCommands": [
  {
    "name": "$@generic___@MidiMessage___00_90_43_40",
    "displayName": "MIDI G3 pitch 67",
    "description": "",
    "groupName": "",
    "superGroupName": "",
    "isCommand": true
  },
  {
    "name": "$@generic___@ExecuteApplication___00-00-00-00",
    "displayName": "MIDI 0000",
    "description": "",
    "groupName": "",
    "superGroupName": "",
    "isCommand": true
  }
]
},
```

* UI gets list of strings for `list` type of profile commands through a call to [GetProfileActionList](../specifications/LoupedeckServiceWebSocketApi3.md#markdown-header-getprofileactionlist) method:

```
"data": [
    {
        "value": "C:\\Program Files (x86)\\Adobe\\Acrobat Reader DC\\Reader\\AcroRd32.exe",
        "displayName": "Acrobat Reader DC",
        "groupName": "",
        "superGroupName": "",
        "supportedOs": "All",
        "isCommand": true
    },
/.../
    {
        "value": "C:\\Program Files (x86)\\Windows NT\\Accessories\\wordpad.exe",
        "displayName": "Wordpad",
        "groupName": "",
        "superGroupName": "",
        "supportedOs": "All",
        "isCommand": true
    }
],
```

* UI gets list of strings for `tree` type of profile commands through a call to [GetProfileActionData](../specifications/LoupedeckServiceWebSocketApi3.md#markdown-header-getprofileactiondata) method, the data structure is as follows:

    * Top-level object of type `Tree` contains 2 properties:
        * `displayName` property contains the text to show as title of profile action edit window;
        * `levels` property contains an array of `TreeLevel` objects, each of those describes a tree level;
            * use `displayName` property as a label above the combobox;
        * `root` property contains the root node of tree.
    * Every tree node is of type `TreeNode`.
        * use `displayName` property as a text to show in combobox (except root node);
        * `items` property contains sub-items if this node, it can be of 2 types:
            * for intyermediate levels, it is of type `TreeNode`;
            * for lowest level, it is of type `TreeItem`:
                * use `displayName` property as a text to show in combobox;
                * use `actionParameter` as profile action parameter.

## Plugins

### Create profile action (text, list)

Add `profileActionType` attribute to action definition in `PluginConfiguration.xml` file, OR add `MakeProfileAction` method call if you create action from code.

* In `PluginConfiguration.xml` file:

```
<actions>
    <group displayName="Chat">
        <command name="SendChatMessage" profileActionType="text;Chat message to send:" />
    </group>
</actions>
```

* In code:

```
var action = new PluginAction(true, "SendChatMessage", "Send Chat Message", "", "Chat", true, false, null, null, DeviceType.All).MakeProfileAction("text;Chat message to send:"));
```

* For `list` type of profile commands plugin must return parameter list in `GetActionParameterValues` method.

```
public override PluginActionParameter[] GetActionParameterValues(String actionName)
{
    switch (actionName)
    {
        case "StartPlaylist":
            return this._playlists.Select(playlist => new PluginActionParameter(playlist.Name, playlist.DisplayName, "")).ToArray();
/.../
```

### Create profile action (tree)

Profile action of type `tree` must be implemented as a dynamic action.

In plugin project, create a `DynamicActions` folder and create there a class based on either `PluginDynamicCommand` or `PluginDynamicAdjustment` base class.

#### Working example

In this example, a `WindowsSettingsApplicationDynamicCommand` profile command will be created. This command starts a Windows Settings application.1

Windows Settings applications are separated by categories, so 2 level selection is needed:

* on first level, user select the category;
* on second level, user selects the application within that category.

Action parameter will be the URI to start Windows Settings application, for example `ms-settings:appsfeatures` to start "Apps & Features" settings application.

First, we create a class:

```
public class WindowsSettingsApplicationDynamicCommand : PluginDynamicCommand
```

Next, we define a dictionary that will contain all the applications. `WindowsSettingsApplication` helper class contains information about one application: category name, application display name, URI to start application .

```
private readonly Dictionary<String, WindowsSettingsApplication> _applications = new Dictionary<String, WindowsSettingsApplication>();
```

Next, we create a constructor where command display name and group name are defined. We also mark this command as `tree` profile action in constructor:

```
public WindowsSettingsApplicationDynamicCommand()
{
    this.DisplayName = "Windows Settings Application";
    this.GroupName = "System";

    this.MakeProfileAction("tree");
}
```

Next, we fill applications list in `OnLoad` method. Reading applications list is out of scope of this example.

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

Next, we create the "tree" data structure:

* we create a `PluginProfileActionTree` class instance that represents the data; constructor parameter is the text that should be shown as the title of profile action edit window,
* we define data levels; on our case there are 2 levels - first is category, second is application within a category.
* then we go through categories and
    * create a tree node for every category in the tree root node;
    * populate category node with application items.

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

Next, we define how to get the display names for each parameter:

```
protected override String GetCommandDisplayName(String actionParameter, PluginImageSize imageSize) => this._applications.TryGetValue(actionParameter, out var application) ? application.ApplicationName : null;
```

Finally, we define how to execute the command. In this example, it is as simple as starting the application URI:

```
protected override void RunCommand(String actionParameter) => Process.Start(actionParameter);
```
