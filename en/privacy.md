---
layout: page
title: Privacy Policy
permalink: /en/privacy
---

*[NexoCMD in English](./) · [What’s new](whats-new) · [Support](support) · [Privacy](privacy) · [Español](../)*

_Last updated: December 24, 2026_

This policy applies to NexoCMD for Mac, iPhone, iPad and Windows.

**In short:** the app is free, with no ads or purchases. It collects no data about you and we have no servers. What you
save stays on your devices, except what is synced (on Mac, iPhone and iPad, iCloud is on by default) and what you export
or save elsewhere.

## Who is responsible

NexoCMD is made by one person, **Borja Gonzalez Cora** (Spain), as a hobby, in their spare time and without making money from it.
They are responsible for this policy; "we" on this page means that person. Contact: **{{ site.contact_email }}**.

## Data we collect

**The app collects none.** NexoCMD does not collect, store on our servers, sell or share any personal or usage data. It
contains no analytics, advertising, tracking or third-party tools that do so. No account is required. The only personal
data we handle is in the emails you send us (see "Emails you send us").

Apple and Microsoft may give us download statistics and crash reports for the app, under their own policies and your
device's settings. They collect them, not the app, and they don't tell us who you are.

This website is hosted on GitHub Pages. It uses no cookies or analytics of ours, but GitHub may log your IP address when
you visit it, under its [privacy
statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Emails you send us

If you write to us, we use your address and what you tell us **only to reply** and resolve your query. The legal basis
is our legitimate interest in answering people who contact us. The mailbox is on iCloud, so Apple stores the messages as
our email provider. We don't use them for advertising or give them to anyone else, unless the law requires it. We delete
them no later than **12 months** after the last message.

You can ask us for access to that data, to correct or delete it, to restrict its use or to object to it, by writing to
the same address. If you think we are not handling it properly, you can complain to the [Spanish Data Protection
Agency](https://www.aepd.es) or to the authority in your country.

## Data stored on your device

- **Connections and settings** (names, hosts, usernames, folders, tags, notes, templates, saved commands, credentials
  without their password, trusted hosts and date of last connection): in the app's storage on your device.
- **Passwords, private keys and passphrases**: in your device's Keychain, encrypted by the system. They are never
  included in exports.
- **Last server status**: for each SSH connection to a Linux server with the file panel (SFTP) turned on, a summary of
  that visit (dates, CPU, memory and disk use, load and uptime), to show it in the connection's details. By default only
  the last one is kept; if you turn on the history, the last 20. If you turn on "Report what changed since your last
  visit", failed services and pending updates are kept too. Anything older than 90 days is removed the next time
  something is saved for that connection. It is never included in exports. You can turn it off in Settings or for each
  connection. Turning it off does not delete what is already in iCloud: use "Clear History…" first.

**On Windows**, connections and settings are stored in the app's data folder for your user, and passwords, private keys
and passphrases are encrypted by the system and, unless you choose to include them in folder sync, kept only on that
computer: up to version 1.5.2, in **Windows Credential Manager**; from 1.5.3, in a **file encrypted by Windows for your
user**, next to the app’s data.

This data never leaves your device unless you export it or use sync (iCloud or folder sync). Your system's backups may
also include it.

If you use sessions that survive a dropped connection, the app creates a random code and uses it on the server to
recognize your sessions. It doesn't say who you are. On Mac, iPhone and iPad it is kept in iCloud Keychain, if you have
it on, so your other devices can find them; on Windows, in Credential Manager on that computer.

## Session recording (optional)

Off by default. If you turn it on, NexoCMD saves one text file per session with **everything shown in the terminal**.
That includes the commands you type, because the server echoes them on screen, and it may include confidential data or
other people's data. Passwords typed at a prompt that doesn't show them do not appear. Each file also carries the
connection's name, the user and the server.

The files are **not encrypted by the app** and are saved in the folder you choose (on Windows, by default,
`Documents\NexoCMD\Registros`). If that folder is copied to the cloud, for example with OneDrive or iCloud Drive, the
files are copied too. You can have files older than 7, 30 or 90 days deleted when a new recording starts, or delete them
yourself at any time.

## iCloud sync

On Mac, iPhone and iPad it is **on by default** if you use iCloud on the device, and you can turn it off in Settings.
With it, your connections, folders, credentials and keys (only their names and details, without passwords or private
keys), templates, saved commands, the last status or history of each server and, unless you leave them out, trusted
hosts are stored in the **private database of your own iCloud account**, so you have them on your Mac, iPhone and iPad.
They are stored **encrypted**, and we cannot read them: we run no servers and never receive this data.

Who holds the keys to that encryption depends on your Apple account. With standard iCloud protection, Apple holds them.
If you turn on Apple's [Advanced Data Protection](https://support.apple.com/en-us/102651), the encryption becomes
end-to-end and only your devices can read the content. The address and port of trusted hosts are part of each record's
internal name, which is not in that encrypted part.

Passwords, private keys and passphrases are **not synced** unless you also choose to keep them in **iCloud Keychain**,
which Apple end-to-end encrypts and syncs across your devices.

Folders you mark as "only on this device" are not synced. You can turn sync off at any time, and delete NexoCMD's data
from iCloud in your device's iCloud settings.

## Sync with other computers through a folder (optional)

To keep your library in step across Windows, Mac, iPhone and iPad, you can choose **a folder of your own** in Settings:
a OneDrive, iCloud Drive or Dropbox folder, a network drive or a NAS. Each device keeps one **end-to-end encrypted**
file there (AES-256-GCM) with your connections, folders, credentials and SSH keys (only their names and details),
templates, saved commands, the name of each device and, unless you leave them out, trusted hosts. The key is created on
your device, stored only on it (in the Keychain; on Windows, in Credential Manager), and never sent to anyone: to add
another device you type the recovery code yourself (on iPhone and iPad you can also scan its QR code). We run no servers
and never receive this data.

Passwords, private keys and passphrases **don't go to the folder** unless you turn on **Include passwords and private
keys** on each device (from version 1.5.16 on Mac, iPhone and iPad and 1.5.3 on Windows; off by default, and it asks you
to identify yourself). Then they travel inside the same end-to-end encrypted file, only between devices that also have
it on; anyone with the recovery code could read them. You can turn it off at any time (those already copied stay on the
other devices). The service that holds the folder stores the encrypted files and cannot read them; it can see that you
use NexoCMD, how many devices use it, the size of each file and when it changes. You can stop syncing at any time and
delete the folder whenever you like.

Anything you delete on one device can be recovered on the others for 30 days (the 200 most recent, and while you keep
syncing); until then, each of them also keeps its passwords and keys.

## Update check

When it opens, and every 2 hours while it is open, the app asks the App Store (on Mac, iPhone and iPad) or the Microsoft
Store (on Windows) whether a newer version is available. The request carries the app's public identifier and, like any
internet connection, your IP address and technical details such as the app and system versions. It carries nothing from
your library and never goes through any server of ours. It cannot be turned off in current versions.

## Clipboard

In Remote Desktop sessions, if "Share clipboard" is on (it is by default), the text and files you copy are shared
between your device and the remote computer you are connected to. It never goes through any server of ours. If you
choose to share a folder (Mac, iPhone and iPad) or your drives (Windows), the remote computer can read and change what
is in them while the session lasts. On Windows you can also let it use your smart cards.

In the terminal, the app reads the clipboard when you paste, and writes to it when you copy (or select text, if "Copy on
select" is on). On Mac, iPhone and iPad a server can ask to copy some text: by default you are asked, and you can always
allow or block it. On Windows they can't.

## Permissions

- **Files**: only the ones you choose to upload or import (for example, an export from another connection manager), and
  the Downloads folder on Mac to save downloads, screenshots and terminal text.
- **Files on Windows**: the ones you choose to upload, import or export, and the folder where your downloads,
  screenshots and recordings are saved.
- **Camera** (iPhone and iPad): only to read the QR code when you add a device to folder sync. No image is saved or
  sent.
- **Face ID, Touch ID and Windows Hello**: to unlock the app or show a password, if you use them. The system does the
  check; the app is only told whether it is you, and never gets your face or fingerprint.
- **Notifications**: to tell you that a long command has finished. Your own device creates the notification, with the
  name of the connection and the program. You can turn it off in Settings.
- **Photos** (iPhone and iPad): only to **add** a screenshot when you choose to save it there. The app never reads your
  photo library.
- **iCloud**: for sync, if you have it on.
- **Sync folder**: only the one you choose to sync with other computers.
- **Network**: to connect to your servers, including those on your local network.

## Network connections

Apart from sync and the checks described on this page, the app only connects to the servers you configure, for the
features you use (terminal, files, tunnels, server status, remote desktop), and to the addresses you enter in the
network tools. If you sign in with a domain account, its domain controller is contacted too. Links you open go to your
browser. Traffic goes directly from your device to its destination, never through any server of ours, and is encrypted
unless you use a protocol that isn't, such as Telnet or FTP without TLS. The status bar runs **read-only** commands on
your server to display CPU, memory, disk and network usage; a summary is kept on your device (see "Last server status")
and, with iCloud sync, travels encrypted to your other Apple devices. On Windows it stays on your computer. We never
receive it.

**Certificates:** when you connect over FTPS, the system may ask the authority that issued the server's certificate
whether it is still valid. Whoever receives that request sees your IP address and which certificate it is about. On
Windows, remote desktop uses Microsoft's component, which may make similar checks.

## Children

NexoCMD is a professional tool and is not directed at children.

## Changes

Any change to this policy will be published on this page with its date.

## Contact

**{{ site.contact_email }}**
