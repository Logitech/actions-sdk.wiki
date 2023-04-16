# Enable Logging

To enable logging of Loupedeck software, follow these instructions.

Note: Enabling logging might slow down the the Loupedeck software considerably. Remember to turn off logging when you don't need it.

## Log file location

Log files are located in "Logs" subdirectory of the Loupedeck data directory:

On Windows it is `%LocalAppData%\Loupedeck\Logs` or `C:\Users\<user_name>\AppData\Local\Loupedeck\Logs`
On macOS, it is `~/.local/share/Loupedeck/Logs`


## Enabling traces and logs manually

Enabling traces and logs are done by creating empty files with specific names, without the file extension in the Loupedeck data directory (same place where LoupedeckSettings.ini file is located):

 - `enablelogs` - enables writing traces to log file; enables enableverbose.
 - `enableverbose` - adds verbose output to traces; multiplies number of traces; not recommended for development environment.
 - `enabletraces` - enables traces.

Note: Filename should not include file extension, e.g. enabletraces.txt will not work.


## Enabling logs with Loupedeck Troubleshooter

Note: this feature is available only on Windows.
Right-click on the Loupedeck icon in the Windows tray and then select the "Troubleshooter" menu item.
Or, run this application: `C:\Program Files (x86)\Loupedeck\Loupedeck2\LoupeDiag.exe`.
After that, click the "Start logs collection" button.

To stop logging, click the "Stop logs collection" button.
