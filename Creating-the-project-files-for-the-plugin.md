To simplify the development process, we have prepared a special tool, available both for Windows and Mac, that creates a Visual Studio project for a plugin.

In generated files, the Plugin Generator tool: 

* Sets all the needed paths correctly (if the Loupedeck software is installed to the default location).
* Makes the output files accessible to the Loupedeck software.
* Changes Debug configuration so that the Loupedeck service automatically restarts and loads the latest plugin in the debugging mode.

The tool is available for download from Loupedeck site:

* [Windows version](https://support.loupedeck.com/loupedeck-plugin-sdk-tools-for-windows)
* [macOS version](https://support.loupedeck.com/loupedeck-plugin-sdk-tool-for-mac)

Once you download the tool, unpack it to some location, then execute following commands in command prompt (`cmd` in Windows and Terminal in MacOS):

**Windows**

```
cd <PROJECTS LOCATION>
<TOOL LOCATION>\LoupedeckPluginTool.exe generate -name=<PLUGIN NAME>
```

**Mac**

```    
cd <PROJECTS LOCATION>
mono <TOOL LOCATION>/LoupedeckPluginTool.exe generate -name=<PLUGIN NAME>
```

Where

* `<PROJECTS LOCATION>` is the file system path where you want your project files to reside;
* `<TOOL LOCATION>` is the file system path where you have unpacked the Loupedeck Plugin Tool;
* `<PLUGIN NAME>` is the desired name for your plugin. Note that the tool automatically adds a 'Plugin' suffix to the name, so if <PLUGIN NAME> is, say, `MyFirst` then generated directory and project files will be named `MyFirstPlugin`.

Sample values for projects and tools location can be:

**Windows**

* `<TOOL LOCATION>` is `%USERPROFILE%\Downloads\LoupedeckPluginToolUnpacked`
* `<PROJECTS LOCATION>` is `%USERPROFILE%\Source` (default Visual Studio Project file location)

**macOS**

* `<TOOL LOCATION>` is `~/Downloads/LoupedeckPluginToolUnpacked`
* `<PROJECT LOCATION>` is `~/source`

Note that if `<PROJECT LOCATION>` directory does not exist it needs to be created.
