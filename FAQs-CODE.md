### How do I start Loupedeck?

Open the Start menu, then find and start the Loupedeck application.

### How do I stop Loupedeck?

Right-click on the Loupedeck icon on the tray and select Stop Loupedeck.

### How do I open the Loupedeck configuration UI?

Use any of the following methods:
* Open the Start menu, then find and start the Loupedeck application.
* Double-click on the Loupedeck icon on the tray.
* Right-click on the Loupedeck icon on the tray and select Open Loupedeck.
* From the command prompt run the following command:
```
"C:\Program Files (x86)\Loupedeck\Loupedeck2\LoupeTool.exe" config
```

### How do I calculate SHA256 checksum?

Use the `CertUtil` utility available on Windows 10:

```
C:\temp>CertUtil -hashfile LoupedeckInstaller.exe SHA256 
SHA256 hash of LoupedeckInstaller.exe:
22edab77c7ce72ddaa9306fbbaf300a43a2818f7e3cd13af38e6d80f6fd7ecee
CertUtil: -hashfile command completed successfully.
```

Or use the PowerShell:

```
C:\temp>powershell.exe "Get-FileHash LoupedeckInstaller.exe | Format-List"

Algorithm : SHA256
Hash      : 22EDAB77C7CE72DDAA9306FBBAF300A43A2818F7E3CD13AF38E6D80F6FD7ECEE
Path      : C:\temp\LoupedeckInstaller.exe
```
