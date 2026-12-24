---
layout: page
title: Support
permalink: /en/support
---

*[NexoCMD in English](./) · [What’s new](whats-new) · [Support](support) · [Privacy](privacy) · [Español](../)*

Questions, problems or suggestions? Email **{{ site.contact_email }}**. Please include your device, OS version, the
NexoCMD version and what happened. NexoCMD is made by one person in their spare time: I'll reply as soon as I can.
**Never send passwords or private keys.**

## Frequently asked questions

**Where are my passwords stored?**
On Mac, iPhone and iPad, in your device's Keychain; on Windows, in a file encrypted by Windows for your user (up to
version 1.5.2, in Windows Credential Manager). NexoCMD has no servers of its own: your passwords are only used to sign
in to the servers you connect to. On Mac, iPhone and iPad you can choose to keep them in iCloud Keychain, which Apple
end-to-end encrypts.

**The file panel doesn't follow my `cd`.**
Check that the chain icon in the panel is on and that the option is on for the connection. It works on Linux, macOS, BSD
and Windows servers (in cmd, not in PowerShell). It doesn't follow after `sudo -i`, or if the server doesn't allow
running commands.

**The status bar doesn't appear.**
It is only available on Linux servers, because it reads the information from `/proc`. The connection also needs the file
panel (SFTP) turned on.

**I get a red warning that the server's key has changed.**
If you reinstalled the server, this is expected: forget it under **Trusted Hosts** and connect again. If you weren't
expecting the change, don't continue.

**Can I sync my connections between devices?**
Yes, and it's optional. Between Mac, iPhone and iPad, **Sync with iCloud** is on by default; you can turn it off in
Settings. To include Windows too: in Settings, **Sync with Other Computers** → **Turn On…**, and choose a folder all of
them can see (OneDrive, iCloud Drive, Dropbox or a network drive). The folder is end-to-end encrypted; to add another
device you type on it the recovery code shown by the first one. Passwords and private keys only travel if you turn on
**Include passwords and private keys** on each device (off by default; they are encrypted too).
