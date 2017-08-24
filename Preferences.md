The following options are available in the extension preferences and are
explained here in greater detail to users requiring more information:

### Device Indicators
**Controls available via Indicators or the User Menu**

If enabled, each device will be given an indicator with an icon that represents the device type (smartphone, tablet or laptop) with an indication of its current state (this may be a colour or an emblem, depending on the icon theme). Controls for the device will be in popup menu available by clicking on the icon.

![Device Indicator Menu][device-indicator-menu]
     
If disabled, the same menu found in the indicator popup will instead appear in the *Mobile Devices* submenu found in the Gnome Shell User Menu. This is the menu on the far right of the panel where Session Controls, Wi-Fi, Location and other services are found.

![Device User Menu Entry][device-user-menu-menu]

### Device Auto-Mount
**Automatically mount devices that support it**

When enabled, any device with the "Remote filesystem browser" (aka SFTP) plugin enabled will be automatically mounted, either when it becomes paired and connected or when the plugin is enabled.
    
This has a few results. Any delay when pressing the *Remote Folder* icon in the device menu should be removed, and additionally, the device *may* maintain a more resilient connection. Be warned, this may result in a wake-lock on your device and negatively affect battery life.
    
### Device Visibility
**Display devices in offline and unpaired states**

While paired and online devices will always be displayed, you may choose whether or not to display devices that are Offline or Unpaired. This does not affect any connection they have to the backend service.
    
### Nautilus Integration
**Send files from the file browser context menu**
    
If enabled, a submenu will be added to the Nautilus context menu, listing the names of devices that are online, paired and have the "Share and receive" plugin enabled. Clicking on a device will send the currently selected files to that device.

When enabled a symbolic link will be made from `nautilus-send-mconnect.py` in the extension directory to `~/.local/share/nautilus-python/extensions/`, after which a notification will appear advising you to restart Nautilus with button titled *Restart* (alternatively you may  run `nautilus -q` in a terminal). Be warned, restarting Nautilus will close any currently open windows. The same notification will appear when disabled and the symbolic link will be removed.

### Service Auto-Start
**Start the service automatically and restart if stopped**

When the extension is enabled, the service will be automatically started if it isn't already running and restarted if it stops. For sanity reasons, only one attempt is made in each case. If this feature is disabled or the service fails to start, the extension will place an item in the User Menu titled *Enable* and wait for the service to be started.

### Service Provider
**The service providing devices**

This option determines whether to use KDE Connect or MConnect as a backend to provide access to devices. More information about current status and supported features is available in the [Installation](Installation) page.

### Service Settings
**Open the settings for the current service**

This is just a convenience button which will open the settings for the currently selected service provider. For KDE Connect it will open the *System Settings Module*, while for MConnect it will use `xdg-open` to open `~/.config/mconnect/mconnect.conf` in your default text editor.
    
### Debug Mode
**Enable debug features and logging**
    
If true, the extension will enable some debug features and print verbosely to the log (see `journalctl /usr/bin/gnome-shell -f -o cat` for output). These messages may not include everything being emitted and the enabled features provide no extra functionality to regular users.
    
Follow these steps to start debugging `sms.js` or `share.js`:
    
    cd ~/.local/share/gnome-shell/extensions/mconnect@andyholmes.github.io
    # lists devices in the format "<device-name>: <device-id>"
    gjs share.js -l
    gjs sms.js --device=<device-id>
        
You may run either program with the --help flag to see all options.

[device-indicator-menu]: https://github.com/andyholmes/gnome-shell-extension-mconnect/blob/master/extra/device-indicator-menu.png
[device-user-menu-menu]: https://github.com/andyholmes/gnome-shell-extension-mconnect/blob/master/extra/device-user-menu-menu.png
