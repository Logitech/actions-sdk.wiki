Plugins can be associated with applications, such as Adobe Lightroom or Ableton Live, for example. If a plugin is associated with an application, the plugin can be automatically activated (its profile loaded) when the application comes to the foreground.

Plugins that are not associated with applications cannot be activated automatically. This applies also to plugins that control applications running in the background, such as OBS Studio or StreamLabs.

![Dynamic Mode on the UI](images/DynamicMode.png)

The Dynamic Mode setting of the Loupedeck software controls this application tracking behavior. If Dynamic Mode is on, the Loupedeck software tracks applications and activates the profile for the application on the foreground or the profile for the operating system if there is no application profile.  When Dynamic Mode is off, the Loupedeck software cannot automatically switch profiles. The active profile remains the one the user selected manually.

