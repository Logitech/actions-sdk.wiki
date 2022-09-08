
# Plugin login to external online service

Plugin account handling is done through the [plugin preferences](PluginPreferences.md). Plugin account is one of the preference types.

## Configuration UI

### Current status

Configuration UI gets current state of account from the `GetPlugins` message response (`pluginPreferences` field).

* `type` field defines the preference type (always "Account" in this case).
* `name` field is a preference name, unique within plugin preference list. It can contain **only** letters, numbers, dashes and underscores (`^[a-zA-Z0-9_-]+$`).
* `displayName` should be used as a preference title (instead of fixed "Account" text).
* `isValid` field defines whether user is logged in or not.
* `isRequired` field defines whether login is critical for plugin work.
* `value` field contains the user name or email (decided by plugin developer) - UI can show message e.g. as "You are logged in as {value}"
* `value` field can be empty string or `null` if there is no login as such (e.g. in Philips Hue plugin) - UI can show message e.g. as "You are logged in"
* `loginUrl` is a URL behind login button.
* `loginUrlTitle` is a text of the login button.
* `logoutUrl` is a URL behind logout button.
* `logoutUrlTitle` is a text of the logout button.

```json
"pluginPreferences": [
{
  "type": "Account",
  "name": "fake-account",
  "value": "Fake User Name",
  "displayName": "Fake account",
  "description": null,
  "isRequired": true,
  "isValid": true,
  "loginUrl": "loupedeck:plugin/Test4/callback/preference/fake/login",
  "loginUrlTitle": "Sign in",
  "logoutUrl": "loupedeck:plugin/Test4/callback/preference/fake/logout",
  "logoutUrlTitle": "Sign out"
}
],
```

### Event

When user logs in or logs out then UI receives `PluginPreferenceChanged` event with plugin name and preference name, e.g.:

```json
{
  "id": 0,
  "name": "PluginPreferenceChanged",
  "responseTime": 0,
  "data": {
    "pluginName": "Test4",
    "preferenceName": "fake"
  },
  "failed": false,
  "errorMessage": "",
  "errorCode": 0
}
```

## Plugins

### Account preference

Account preference should be created in the plugin constructor.

### Login and logout

When user clicks "Login" or "Logout" button in configuration UI, plugins gets `PluginPreferenceAccount.LoginRequested` or `PluginPreferenceAccount.LogoutRequested` event correspondingly.

Normal practice is to subscribe to these events in `Plugin.Load()` method and to unsubscribe from these events in `Plugin.Unload()` method.

When login or logout is done, plugin should call `PluginPreferenceAccount.ReportLogin()` or `PluginPreferenceAccount.ReportLogout()` method correspondingly.

### Access denied

If on any attempt to call online service plugin receives "access denied" response, plugin should call `PluginPreferenceAccount.ReportLogout()` method.

### Access and refresh tokens

`PluginPreferenceAccount` class has `AccessToken` and `RefreshToken` properties that plugin case use to store access and refresh tokens.

* These properties are persistently stored between Loupedeck sessions.
* These properties are set in the `PluginPreferenceAccount.ReportLogin()` method call and cleared in `PluginPreferenceAccount.ReportLogout()` method call.

### Example

Here's an example plugin using the login: https://github.com/Igor-Kotv/VlcPlugin
