**Welcome to the Extension Wiki!**

This extension integrates KDE Connect and/or MConnect into Gnome Shell.

[KDE Connect][kde-connect] uses an [Android app][android-app] and a desktop server to securely exchange data, allowing file sharing, notification forwarding, sending of text messages and many other features.

[MConnect][mconnect] is a work-in-progress implementation of that protocol in Vala/C, with no KDE dependencies.

For those not using Gnome Shell, consider [indicator-kdeconnect][kindicator] which is very stable, actively developed, supports all the same features, more file managers and should work on any desktop with Gtk.

### Features and Quick Links

* Send SMS messages
  * [Two-Way Conversations](SMS#two-way-conversations) (***Simulated***)
  * [Contacts Auto-complete](SMS#contacts-auto-complete) (***Optional***)
  
* Find devices by causing them to ring until found

* Mount and browse folders on your devices
  * [Auto-Mount](Preferences#device-auto-mount) (***Preference***)

* Send files to devices
  * [Nautilus Integration](Nautilus-Integration) (***Optional***)

* Monitor battery level and charging state

* Supports multiple backends
  * [KDE Connect](Installation#kde-connect)
  * [MConnect](Installation#mconnect)
  
* [Keyboard Shortcuts](Preferences#keyboard-shortcuts)

[kde-connect]: https://community.kde.org/KDEConnect
[android-app]: https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp
[mconnect]: https://github.com/bboozzoo/mconnect
[kindicator]: https://github.com/Bajoja/indicator-kdeconnect