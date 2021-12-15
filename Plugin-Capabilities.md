# Plugins, associated with applications and application-less plugins

In terms of using the applications plugins are divided into two classes: 

* First class are the plugins for applications. These plugins are visible in the application section; they generally require an application to be in the foreground to execute commands. 
* Other type of plugins do not require an application to be in the foreground or any application to be running locally at all. For example Twitch and Phillips Hue plugins are using the remote services directly.
!["Applications" dialog](images/UI-ApplicationsList.png)

When you are coding your plugin plus you can specify whether the plugin does not require an application by specifying following flag in your Plugin class:

```public override Boolean HasNoApplication => true;``` 

# Plugins with shortcuts and API-only plugins

In Loupedeck, there are two distinct types of actions: 
* Shortcuts, which essentially are key combinations that Loupedeck sends on behalf of user and 
* API-based actions, those that are controlling target application/service using dedicated API (for example, OBS can be controlled via websocket using  [obs-websocket plugin](https://github.com/Palakis/obs-websocket) )

to indicate if plugin is having an API-only actions, set the following flag in Plugin class:

```public override Boolean UsesApplicationApiOnly => true;```

Plugins with this flag set to true can be connected to any profile and are accessible from the Plugins dialog 
!["Plugins" dialog](images/UI-PluginList.png)