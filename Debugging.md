More information to come.

### Extra Debugging tips

Follow these steps to start debugging `sms.js` or `share.js`:
    
    cd ~/.local/share/gnome-shell/extensions/mconnect@andyholmes.github.io
    # lists devices in the format "<device-name>: <device-id>"
    gjs share.js -l
    gjs sms.js --device=<device-id>
        
You may run either program with the --help flag to see all options.