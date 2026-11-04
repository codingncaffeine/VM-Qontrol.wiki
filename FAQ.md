# FAQ

**Does it need root or a daemon?**
VM Qontrol and its machines run as you, with no background service. Your account needs access to `/dev/kvm` (most
distributions give it by default, or through the `kvm` group). A few host changes ask for your password once, through the
desktop's own prompt, and only when you use them: PCI handover, turning on nested virtualization, huge pages, host drives,
serial port access (it adds you to the `uucp` group), and reading a root-only libvirt disk on import. USB passthrough
needs no password.

**Where are my machines?**
In your library folder (change it in Preferences, under **LIBRARY**). Each machine is one folder with its disks and settings. **Show in file manager** opens it.

**Does it send data anywhere?**
No usage data, and no update checks of its own. It goes online only to download a system you chose, Windows from Microsoft, or the guest tools, and asks GitHub for the newest release only when you press **Check for updates** (Preferences → About, or Ctrl+K → About VM Qontrol).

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

## How do I copy files out of a machine, or into one that will not boot?

Turn the machine off, then use ⋯ → **Open its disk here**. The disk opens in your file manager, read-only, so nothing
in the machine can change. To add or fix files (a broken configuration file, for example), use **Open its disk here
for changes…**, and take a snapshot first. The machine page shows the open disk with a **Close** button; the machine
cannot start until it is closed. From a terminal: `vmq open-disk NAME [--write]` and `vmq close-disk NAME`.

This needs libguestfs (Host check names the package). It reads the disk inside a small helper machine of its own, so
a damaged disk cannot affect this computer. A suspended machine opens read-only only; encrypted disks (BitLocker,
LUKS) cannot be opened.
