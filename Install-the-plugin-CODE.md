To install a Loupedeck plugin, copy the plugin DLLs to the Loupedeck application directory.

The plugin can also override the following methods to customize the installation and uninstallation process:
* Install () and InstallAdmin () are called immediately after the plugin is installed (copied to the Loupedeck application directory)
* Uninstall () and UninstallAdmin () are called immediately just before the plugin is uninstalled (deleted from the Loupedeck application directory)

They are executed under different use accounts:
* Install () and Uninstall () are guaranteed to be run under the current user account
* InstallAdmin () and UninstallAdmin () are guaranteed to be run with admin privileges

The Install () and InstallAdmin () methods can:
* Copy the photo editing application plugin file(s) to a specific directory
* Copy scripts, presets etc. to use by the photo editing application plugin file(s) to a specific directory
* Allow specific TCP/IP ports in firewall

The Uninstall () and UninstallAdmin () methods can:
* Delete files installed by the Install () and InstallAdmin () methods
* Delete caching files