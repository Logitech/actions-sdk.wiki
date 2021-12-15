Plugin can set a number of icons of different sizes that represent the plugin. These icons can be used e.g. in configuration UI as plugin actions folder icon or in plugin manager UI.

Currently the following icon sizes are required (same as [Windows 10 application icon requirements](https://docs.microsoft.com/en-us/windows/win32/uxguide/vis-icons#size-requirements)):

* 16x16 pixels,
* 32x32 pixels,
* 48x48 pixels,
* 256x256 pixels.

## Plugin interface

In order to provide icons, they need to be stored as plugin embedded resources. 
`PluginInfo` structure icon fields in the `Load` method needs to be filled accordingly:

```
namespace Loupedeck.DefaultWinPlugin
{
    using System;

    public partial class DefaultWinPlugin : Plugin
    {
        public DefaultWinPlugin()
        {
        }

        public override void Load()
        {
            this.Info.Icon16x16 = EmbeddedResources.ReadImage("Loupedeck.DefaultWinPlugin.Resources.PluginIcon16x16.png");
            this.Info.Icon32x32 = EmbeddedResources.ReadImage("Loupedeck.DefaultWinPlugin.Resources.PluginIcon32x32.png");
            this.Info.Icon48x48 = EmbeddedResources.ReadImage("Loupedeck.DefaultWinPlugin.Resources.PluginIcon48x48.png");
            this.Info.Icon256x256 = EmbeddedResources.ReadImage("Loupedeck.DefaultWinPlugin.Resources.PluginIcon256x256.png");
        }

/.../
```