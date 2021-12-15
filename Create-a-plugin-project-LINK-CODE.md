## Overview

This topic covers the creation of a Visual Studio project for a Loupedeck plugin in Windows.

This plugin does not have any functionality yet, but is already visible in the Loupedeck configuration UI.

You can find the full source code for this topic here: [DemoPlugin/Step01](../tree/master/DemoPlugin/Step01)

## Steps

1. Make sure that the [Loupedeck software is installed](Install-the-Loupedeck-software).

1. [Open the Loupedeck configuration UI](HOWTOs#how-to-open-loupedeck-configuration-ui) and log in with your Loupedeck developer credentials.

1. [Stop Loupedeck](HOWTOs#how-to-stop-loupedeck).

1. Open the command prompt. For example, press `Win+R`, type "cmd" and click OK.

1. Set the current directory to the place where you want to create the plugin project. A root directory is created, so usually the place should be:

    ```
    cd %USERPROFILE%\source\repos
    ```

1. Choose a name for your plugin. We use "Demo" in this example.

1. Execute the following command:

    ```
    "C:\Program Files (x86)\Loupedeck\Loupedeck2\LoupedeckPluginTool.exe" g -name=Demo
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

1. Note that Debug build binaries go right to the folder from where Loupedeck loads the 3rd party plugins (`%LOCALAPPDATA%\Loupedeck\Plugins`)

    ```
    Build started...
    1>------ Build started: Project: DemoPlugin, Configuration: Debug Any CPU ------
    1>  DemoPlugin -> C:\Users\user\AppData\Local\Loupedeck\Plugins\DemoPlugin.dll
    ========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
    ```

1. [Start Loupedeck](HOWTOs#how-to-start-loupedeck). Wait until the Loupedeck configuration UI opens.

1. Ensure that the "Demo" application is shown in the applications dropdown list.