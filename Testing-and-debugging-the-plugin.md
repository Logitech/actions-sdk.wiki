You can test your plugin by using it with the Loupedeck software.
 
Since the plugin binary is opened and loaded by Loupedeck service on startup: 
1. Restart the Loupedeck software to load the plugin.
2. If your plugin is already loaded, stop the Loupedeck software so that you can overwrite the version of the plugin with the just built one. Otherwise, the Visual Studio build fails.

Project files generated with the Plugin Generator already have all the necessary settings in place. 

To debug your plugin, start the Loupedeck software using the built-in Visual Studio debugger. It is pre-configured in the project file. When you start the debugging session, the Loupedeck software stops. 

1. To start debugging the plugin, switch the plugin solution to the Debug configuration.
2. Press F5, or select Debug > Start Debugging, or click Start on the toolbar.

You can set breakpoints, navigate code, inspect data, and do any other usual debugging activity.

You can debug a Loupedeck plugin in exactly the same way as you [debug any other C# project](https://docs.microsoft.com/en-us/visualstudio/get-started/csharp/tutorial-debugger). 
