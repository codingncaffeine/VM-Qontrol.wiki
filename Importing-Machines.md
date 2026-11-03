# Importing Machines

Use **Import a machine** (Ctrl+O, or the welcome page's **Import a machine…**), or `vmq import FILE [--name NAME]`. The original is only read. VM Qontrol works on its own copy, and converts each disk to qcow2.

## What you can bring over

| Source | What to pick |
|--------|--------------|
| VMware Workstation | the `.vmx` file |
| VirtualBox | the `.vbox` file |
| An OVF appliance | the `.ova` or `.ovf` file |
| virt-manager or GNOME Boxes (libvirt) | **From virt-manager** lists the machines libvirt keeps; or pick a libvirt `.xml` file |
| A disk on its own | a `.vmdk`, `.vdi`, `.vhdx`, `.qcow2` or `.img`; a new machine is made around it |
| A VM Qontrol export | the `.tar` file made by **Export** |

Libvirt keeps its disks readable only by root. VM Qontrol reads such a disk once through a polkit password prompt.

## The wizard

1. **Where is the machine?** Choose a file, a libvirt machine, or a disk.
2. Check what VM Qontrol will make of it: **Name**, **System**, and **Firmware** (UEFI, or BIOS for older systems). A **Good to know** list shows what could not be carried over. If the page says "This machine cannot be imported yet", it names why.
3. Press **Import**. Everything can be changed later in [[Machine Settings]].

For a disk on its own, the system is yours to choose, and firmware is UEFI unless you say otherwise.

## quickemu machines

Machines made with quickemu need no import. If they are in a library folder, they are listed and stay usable with quickemu. VM Qontrol reads them in place and never writes to them. Add their folder with **Add machines from a folder…** or in Preferences.

## Exporting

A machine that is off can be exported from its page: **As one file (.tar)…** (a portable copy to move or back up, with a checksum of every file), **As a folder…**, or **As a quickemu .conf**.
