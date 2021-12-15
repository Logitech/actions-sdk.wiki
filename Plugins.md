All application-related functionality of a Loupedeck console is built with modules that can be installed in the Loupedeck software. These modules are called _plugins_. The default installation of a Loupedeck console contains plugins for the Windows and Mac operating systems and for several applications, such as Adobe Photoshop and Adobe Lightroom.

Each plugin provides both actions and profiles.

The Loupedeck software has two ways of interacting with an application: shortcuts and API commands.
* Shortcut is a generic method. The Loupedeck software emulates key presses as if a user is just using the keyboard. As when using an actual keyboard, the shortcuts can only be used with the application on the foreground. 
* API command is a more sophisticated method. An application is controlled with an application-specific API. This is the case with online services, such as Twitch and Spotify. The Loupedeck software controls most Adobe products with this method.

**NOTE:** Both the Windows and Mac OS versions of the Loupedeck software have a system plugin that contains commands specific to the operating system and the desktop environment. These plugins are activated when Dynamic Mode is switched on and no suitable plugin is found for the application in the foreground, or there is no application in the foreground.
