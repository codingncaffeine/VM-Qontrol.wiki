# VM Qontrol

VM Qontrol is a Linux desktop app that creates, runs and fine-tunes virtual machines with QEMU and KVM. It runs as you, with no background service, and each machine lives in one portable folder. A few host changes (PCI handover, nested virtualization, huge pages, host drives, serial port access) ask for your password once through the desktop's own prompt; USB passthrough needs none.

It is for people who want a library of machines with guided setup, and a settings dialog that explains every option and shows the recommended value. If you know VMware Workstation, many keys will feel familiar (Ctrl+B to power on, Ctrl+E to shut down).

## What you can do

- Make a machine from your own disc image, from a download catalog, or from Microsoft's catalog (Windows 10 and 11).
- Let Easy Install answer the installer for Windows, Ubuntu, Fedora and Debian.
- Change memory, processors, disks, network, USB, display and more. Some changes apply while the machine runs.
- Take snapshots, suspend and resume, clone, and make templates.
- Hand USB devices, host drives and serial ports to a machine.
- Open Windows programs as their own windows on your Linux desktop.
- Control machines from a terminal with the `vmq` command.

## Pages

| Page | What is in it |
|------|---------------|
| [[Getting Started]] | From nothing to a running machine in three steps |
| [[Installing]] | Packages, tarballs, and the host check |
| [[Your First Machine]] | The New machine wizard |
| [[Guest Tools]] | Copy and paste, screen resizing, clean shutdown |
| [[Library and Folders]] | Library roots, folders, favorites, search |
| [[Machine Settings]] | A tour of every Settings page |
| [[Snapshots-Suspend-and-Clones]] | Going back, saving state, copies, templates |
| [[Shared Folders]] | Folders from this computer inside a machine |
| [[Windows Apps]] | Windows programs as their own windows on your desktop |
| [[USB and Device Passthrough]] | USB, host drives, serial ports, PCI |
| [[Networking]] | NAT, SSH, private segments, bridges, capture |
| [[Keyboard Shortcuts]] | Every shortcut and the command palette |
| [[Command Line vmq]] | The `vmq` command reference |
| [[Importing Machines]] | From VMware, VirtualBox, OVA, libvirt |
| [[Troubleshooting]] | Fixes for common problems |
| [[Security and Safety]] | What runs as you, what asks for a password, how files from others are checked, and how your data survives failures |
| [[Download Sources and Verification]] | Where every download and program comes from, and how each is checked |
| [[FAQ]] | Short answers |

## License

GPL-3.0-or-later.
