SMS is a highly desired feature in this extension and KDE Connect in general, however, support is currently quite limited. In fact, all that's truly available is:

`sendSms(String phoneNumber, String messageBody)`

Below I'll get into some frequently asked questions about SMS in Gnome Shell and this extension.

### Can I send MMS or attach images and files?

No, unfortunately the only content you can send is text. Your best option in this case is to send links to any multimedia that you wish to share.

### Can I reply to incoming messages like in KDE?

No, this functionality is handled internally by KDE Connect, which [according to the source code](https://github.com/KDE/kdeconnect-kde/blob/5f0173f4699d120a065e9cd7ce72d4a4860a5bc4/plugins/telephony/telephonyplugin.cpp#L49-L60) should already pass incoming messages to the telepathy framework, only falling back to notifications if that fails. Although Gnome Shell has a [built in telepathy client](https://github.com/GNOME/gnome-shell/blob/master/js/ui/components/telepathyClient.js), this doesn't seem to work.

Additionally, the only way to distinguish the difference between regular notifications and SMS notifications is by reading the `internalId` property and searching for an instance of `sms`. From here it is possible read the `ticker` property which could appear one of two ways:

> Contact Name - The incoming message content

In this case, even if you have integrated contacts which contain an *exact match* for **Contact Name**, if the contact has more than one number (eg. home/mobile/work) there is no way to know which number should be replied to.

> 555-555-5555 - The incoming message content

In this case, it may be possible to intercept the notification, however this is not implemented since most texts you receive will likely be from known contacts.