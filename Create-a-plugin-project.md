## Overview

To begin the Loupdeck demo plugin walkthrough, we need to create a .NET project for the plugin. There are two alternatives to achieve this:

- Download the demo plugin skeleton project from [DemoPlugin/Step01](https://github.com/Loupedeck/PluginSdk/tree/master/DemoPlugin/Step01). This plugin does not have any functionality yet, but it is already visible in the Loupedeck configuration UI.

- Create the demo plugin project using the Loupedeck Plugin Tool. The generated project contains already some functionality as an example.

The instructions below describe the latter alternative on Windows.

## Steps

1. Make sure that the Loupedeck software is installed.

1. Stop Loupedeck.

1. Download and unpack the Loupedeck Plugin Tool for Windows from [Loupedeck Developer Page](https://developer.loupedeck.com/). In this instruction, we assume that you unpacked the tool to ~/Downloads directory.

1. Open the Command Prompt.

1. Change the current directory to the location where you want to create the plugin project, for example:

    ```
    cd %USERPROFILE%\source
    ```

1. Choose a name for your plugin. We use "Demo" in this example.

1. Execute the following command:

    ```
    "C:\Program Files (x86)\Loupedeck\Loupedeck2\LoupedeckPluginTool.exe" generate -name=Demo
    ```

1. `DemoPlugin` directory is created.

1. Go to this directory:

    ```
    cd DemoPlugin
    ```

1. Start the plugin solution:

    ```
    start DemoPlugin.sln
    ```

1. Visual Studio opens with the DemoPlugin solution.

1. Build the solution to verify that it compiles without errors.

1. Note that Debug build binaries go right to the folder from where Loupedeck loads the 3rd party plugins (`%LOCALAPPDATA%\Loupedeck\Plugins\<PLUGINNAME>`)

    ```
    Build started...
    1>------ Build started: Project: DemoPlugin, Configuration: Debug Any CPU ------
    1>  DemoPlugin -> C:\Users\user\AppData\Local\Loupedeck\Plugins\DemoPlugin\DemoPlugin.dll
    ========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
    ```

1. Start the Loupedeck software. Wait until the Loupedeck configuration UI opens.

1. Unhide the "Demo" plugin on the "Hide and show plugins" tab of the Action panel. The plugin should be now shown in the UI.

![Demo plugin in the application dropdown list](images/DemoPluginInList.png)