![Loupedeck architecture](Loupedeck-architecture-1.png)

Loupedeck consists of:
* One or more **Loupedeck devices**, connected to a Windows or Mac computer with a USB cable or Bluetooth.
* **Loupedeck service** that converts device events (key presses, dial rotations, and touch events) to **plugin actions** based on the current **device layout**.
* **Device layouts** database that links device controls to plugin actions.
* **Loupedeck Configuration UI** where users change the device layouts to customize their Loupedeck devices and configure other application settings.
* **Loupedeck plugins** that execute **plugin actions** by communicating with external applications and/or devices and/or cloud services.
* **External applications, devices, and cloud services** that Loupedeck works with.
