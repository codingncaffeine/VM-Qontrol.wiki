# FAQ

**Does it need root or a daemon?**
No. Machines run as your user. A few host changes (host drives, PCI handover, huge pages) ask for a password through polkit when you use them.

**Where are my machines?**
In your library folder (change it in Preferences, under **LIBRARY**). Each machine is one folder with its disks and settings. **Show in file manager** opens it.

**Does it send data anywhere?**
No usage data, and no update checks. It goes online only to download a system you chose, Windows from Microsoft, or the guest tools.

**Which operating systems work?**
Windows (10 and 11 downloads from Microsoft's catalog), the major Linux distributions, macOS and many others from the quickget catalog (needs `quickemu`), or any system from your own disc image. Easy Install covers Windows, Ubuntu, Fedora and Debian.

**Can I use my quickemu machines?**
Yes. They are listed in place and stay usable with quickemu. See [[Importing Machines]].

**Can I try it without touching my real machines?**
Yes. Start it with `VMQONTROL_HOME=DIR` and it keeps everything under `DIR`.

**Closing the window: do my machines stop?**
Ctrl+Q quits the app, and running machines keep running.

**What do the [[Guest Tools]] do?**
Copy and paste, dragging files in, a screen that follows the window, the machine's address and a clean shut down.

**How do I get the mouse back?**
Press Ctrl+Alt. See [[Keyboard Shortcuts]].

**Can I use it from a script?**
Yes. See [[Command Line vmq]].

**What license is it?**
GPL-3.0-or-later.
