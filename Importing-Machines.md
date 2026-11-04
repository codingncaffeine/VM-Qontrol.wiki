# Importing Machines

Use **Import a machine** (Ctrl+O, or the welcome page's **Import a machine…**), or `vmq import FILE [--name NAME]`. The original is only read. VM Qontrol works on its own copy, and converts each disk to qcow2.

## What you can bring over

| Source | What to pick | What comes across |
|--------|--------------|-------------------|
| VMware Workstation, Player or Fusion | the `.vmx` file | processors, memory, firmware (Secure Boot, TPM), disks, network, the system |
| VirtualBox | the `.vbox` file | processors, memory, firmware (Secure Boot, TPM), disks, discs, network, the system |
| An OVF appliance | the `.ova` or `.ovf` file | processors, memory, firmware, disks, the system |
| Hyper-V (an export) | the `.vmcx` file in its `Virtual Machines` folder | its disks; firmware and system recognized from the disk (only Hyper-V reads its settings file) |
| virt-manager or GNOME Boxes (libvirt) | **From virt-manager** lists the machines libvirt keeps; or pick a libvirt `.xml` file | processors, memory, firmware (Secure Boot, TPM), disks, network, the system |
| A disk on its own | `.vmdk`, `.vdi`, `.vhdx`, `.vhd`, `.qcow2`, `.qcow`, `.qed`, `.hdd`, `.img` or `.raw` | firmware and system recognized from the disk's partitions |
| A VM Qontrol export | the `.tar` file made by **Export** | everything: disks, firmware, TPM, snapshots, history |

**A disk on its own is recognized.** VM Qontrol reads its partition table, as a computer's firmware would. An EFI system partition means UEFI, and a plain MBR or a BIOS boot partition means BIOS. Windows, Linux, the BSDs and macOS each leave partitions of their own kind. The review page says what it found, and you can change either before importing.

Open it from **Import a machine…** on the welcome page (or Ctrl+K, Import a machine), by dropping the file on the window, or by putting the file in the New machine wizard's disc box.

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
