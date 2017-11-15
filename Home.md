# NOTICE

I have all but abandoned working on this extension, in favour of my newer
extension [GSConnect][gsconnect] which is a complete implementation of the
KDE Connect protocol that doesn't rely on the KDE Connect server or MConnect
server. This is for the following reasons:

* This was originally intended to be a MConnect-only extension, however the
developer is busy with other projects and it remains largely incomplete.
* Interacting with the KDE Connect server over DBus is very restrictive and
makes many features hacky and other impossible to implement or fix.
* Trying to support two different backends (properly) requires almost as much
work as writing one.
* I grew tired of having ~500MB of KDE dependencies installed for a tiny program

I use GSConnect full-time without problems, however it only officially supports
Gnome Shell 3.24+ and has not been reviewed on the extension website yet. Thanks
for your understanding and support in developing this extension, and hopefully
the next.

**Overview**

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

[gsconnect]: https://github.com/andyholmes/gnome-shell-extension-gsconnect
[kde-connect]: https://community.kde.org/KDEConnect
[android-app]: https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp
[mconnect]: https://github.com/bboozzoo/mconnect
[kindicator]: https://github.com/Bajoja/indicator-kdeconnect