## Overview

Default application profiles are stored in the native plugin binaries as embedded resources with the following file names:

* `DefaultProfile20.lp4` - for Loupedeck CT
* `DefaultProfile30.lp4` - for Loupedeck Live

To make different default profiles for Windows and Mac, use the `win` and `mac` postfixes:

* `DefaultProfile20win.lp4` - for Loupedeck CT on Windows
* `DefaultProfile20mac.lp4` - for Loupedeck CT on Mac
* `DefaultProfile30win.lp4` - for Loupedeck Live on Windows
* `DefaultProfile30mac.lp4` - for Loupedeck Live on Mac

### Creating Default profiles
To create `DefaultProfileXX.lp4` files, create the regular profile in the UI and use export feature to safe it as DefaultProfile

Note: Never zip profile folders manually, as personal information, such as your account name, may remain visible.