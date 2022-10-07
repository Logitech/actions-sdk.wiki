The plugin can be distributed via sharing the .lplug4 file or delivering it to the Loupedeck Marketplace. Here are the instructions, how to submit your plugin to Marketplace:

- Please ensure you’ve tested the plugin properly with the supported hardware and the software
- Pack the plugin to .lplug4 file. Instructions below.
- Send an email to address: [marketplace@loupedeck.com](mailto:marketplace@loupedeck.com)
- Please send one plugin per email

**Example Email Template**:

**Name:** SpotifyPremum
**Version:** 2.0.0
**Contact Name:** Daniel Developer (this will not be published)
**Windows Support:** Yes
**Mac Support:** Yes
**Lisence:** MIT
**Description:** Good description of the plugin and possible installation instructions if extra steps are required after the installation. 

**Attachments:**
**Plugin:** packaged as .lplug4 file. Attach to the email. You can also include a download link for the .lplug4 package
**Icon:** Attach a 256x256px png plugin icon to be used in the Marketplace.

**Disclaimer:**
Loupedeck reserves right to edit the description, icon and images to match with the rest of the Marketplace content.
By sending the content to marketplace email-address, the developer agrees that it can be published to Loupedeck Marketplace and agrees to the Loupedeck Software License terms: https://loupedeck.com/software-licence-agreement/

**.lplug4 packaging information:**
- Please check that the metadata file matches with the claimed operating system support.
- Loupedeck software includes specific package installer that does all needed work to install the plugin to Loupedeck Plugin directory and run all needed installation methods. The input for Loupedeck Plugin Package Installer is a ZIP archive with .lplug4 extension. To build it you can use your favorite archive tool, we prefer a free and open source [7-Zip](https://www.7-zip.org/download.html).
- Recommended name for the .lplug4 package: pluginName_version.lplug4 example: SpotifyPremium_1_0.lplug4.
ZIP archive must contain in the /metadata folder a LoupedeckPackage.yaml file with plugin manifest in YAML format.

Recommended archive structure:
```
metadata/LoupedeckPackage.yaml     -- plugin manifest
metadata/Icon256x256.png           -- plugin icon
bin/win/                -- binaries for Windows version of plugin, add only if Windows is supported
bin/mac/                -- binaries for Mac version of plugin, add only if Mac is supported
```

- The yaml file is searched from the metadata/ folder and from the root folder of .lplug4 package

- The YAML manifest has the following format (the user modifiable fields are in <> brackets)
```
type: plugin4
name: <Name of the plugin>
displayName: <Display name of the plugin>
version: <version string>
author: <author id>
copyright: <copyright>

supportedDevices: <Note if you support only one , remove another>
    - LoupedeckCt  
    - LoupedeckLive

pluginFileName: <Plugin file name>
pluginFolderWin: <Folder for Windows binaries, add only if Windows is supported>
pluginFolderMac: <Folder for Mac binaries, add only if Mac is supported>
```
- **type**: use “plugin4” for plugins.
- **name**: This is the unique ID for the plugin and cannot be changed after it's published in the marketplace. The field is limited to Latin small and capital letters, digits, underscore, and dash (regex: "[a-zA-Z0-9_-]+"). Note! the name cannot contain "Plugin" in the end.
- **displayName**: Name that is shown in the Marketplace and in the Loupedeck software.
- **version**: is major.minor[.build] Every part must be a decimal number. Examples: "1.0", "1.0.0", If you're delivering an updated version of the plugin, please ensure the version number is increased accordingly.
- **supportPageUrl**: Could be an URL or mailto: -link to a support page or email. For example Github issues could be used here to submit feedback of the plugin.  Examples: https://support.loupedeck.com/f-a-q-support or mailto:foo@bar.com
- **license**: Select a license under which you want to share the plugin. Please ensure the used license is compatible with Loupedeck Software License Agreement. One compatible option with the Marketplace is the MIT license: [The MIT License | Open Source Initiative](https://opensource.org/licenses/MIT). GPL licenses are not unfortunately compatible with our Marketplace.
- **licenseUrl**: URL to license.

Additional fields:
- **author**: Name of the author that will be displayed in Marketplace.
- **copyright**: Author copyright.
- **supportedDevices**: use “- LoupedeckCt” for Loupedeck CT (and/or) “- LoupedeckLive” for Loupedeck Live.
- **homePageUrl**: A link to a webpage, which has more information about the plugin.
- **icon256x256**: optional path to an icon file in the package. By default the icons are searched from the metadata/ folder. 

Example LoupedeckPackage.yaml for Spotify Premium, which supports both Win & Mac:
```
type: plugin4
name: SpotifyPremium
displayName: Spotify Premium
version: 1.0
author: Loupedeck
copyright: Loupedeck

supportedDevices:
    - LoupedeckCt  
    - LoupedeckLive

pluginFileName: SpotifyPremiumPlugin.dll
pluginFolderWin: bin/win/
pluginFolderMac: bin/mac/

license: MIT
licenseUrl: https://opensource.org/licenses/MIT
homePageUrl: https://loupedeck.com
supportPageUrl: https://support.loupedeck.com/f-a-q-support
```
