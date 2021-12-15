
# Default application profiles

## Overview

Default application profiles are stored in the native plugin binaries as embedded resources (similar to `PluginConfiguration2.xml` files) with the following file names:

* `DefaultProfile20.lp4` - for Loupedeck CT
* `DefaultProfile30.lp4` - for Loupedeck Live

To make different default profiles for Windows and MacOS, use the `win` and `mac` postfixes:

* `DefaultProfile20win.lp4` - for Loupedeck CT on Windows
* `DefaultProfile20mac.lp4` - for Loupedeck CT on Mac
* `DefaultProfile30win.lp4` - for Loupedeck Live on Windows
* `DefaultProfile30mac.lp4` - for Loupedeck Live on Mac

To create `DefaultProfileXX.lp4` files, use the export feature of the Loupedeck UI.

Note: Never zip profile folders manually, as personal information, such as your account name, may remain visible.

TODO:  Describe how to create (via UI) and include default profile with the plugin