# Troubleshooting

Each machine's page has a **Log** tab (Ctrl+5). The app's own log is in `~/.local/state/vmqontrol/logs/`. `vmq doctor` checks this computer again. To ask someone for help, press **Collect support data…** on the welcome page (or run `vmq support FILE.tar.gz`). It leaves out your home folder, user name, notes and account names.

## The mouse is stuck inside the machine's window

Press **Ctrl+Alt**. The viewer holds the mouse while the system inside cannot use the tablet pointer yet (firmware, boot pickers, installers). Once the system has started and loaded its mouse driver, the mouse moves freely in and out. While a viewer can hold it, VM Qontrol's status bar says so.

## Paste is grayed out, or copy and paste does nothing

Copy and paste needs the [[Guest Tools]] inside the machine. The machine's **Summary** page shows **Guest tools not installed** and how to install them. On Linux, log out and back in afterward.

## I can't change the screen resolution

This also needs the [[Guest Tools]]. With them, the screen follows the window's size. On Windows, check Device Manager: Display adapters should show Red Hat QXL controller. If not, run `virtio-win-guest-tools.exe` as administrator again and restart.

## macOS is slow

macOS has no graphics driver for any virtual graphics card, so its interface is drawn by the processors. In macOS, System Settings, Accessibility, Display: turn on **Reduce transparency** and **Reduce motion**. The first hour after setup is slowest while macOS indexes the disk.

## "Open screen" shows nothing, or no viewer

The screen needs a SPICE viewer: `virt-viewer` (remote-viewer) or `spicy` from spice-gtk. Install one (see [[Installing]]; the welcome page names the command), then press **Check again**. In Preferences, **Screen viewer** chooses the program. Automatic picks remote-viewer when it is installed, else spicy.

## KVM is missing or slow

If the host check shows "Hardware acceleration (KVM)" as a warning, machines run in slow software emulation. If `/dev/kvm` is missing, turn on virtualization in your BIOS or UEFI setup and load the module (`sudo modprobe kvm_intel` or `kvm_amd`). If it exists but your account cannot use it, add yourself to the kvm group (`sudo usermod -aG kvm $USER`), then log out and back in.

## A machine will not start and names another process

Another machine (or program) has one of its disks open; the message names it. Shut that one down, then power on again.

## "This machine cannot start yet"

Its page lists why in words: a missing disc, no disk, not enough memory. Power on asks before starting a machine when this computer is short of memory.

## Windows asks for a key, or does not install by itself

Easy Install needs the edition's own key for some discs; the wizard says when. Without Easy Install, answer Windows Setup in the viewer as on a real computer.

If Setup stops on a product key it does not accept, press **Change answers…** on the machine's install card, correct the key or the edition, and the installation starts again.

## "Windows could not apply the unattend answer file's DiskConfiguration setting"

Windows Setup sees no disk. This happened to Windows 7 machines made with version 0.0.8 or older, which gave them a disk Windows 7 has no driver for. Update, then press **Change answers…** on the machine's install card: the machine gets a disk and firmware Windows 7 can use, and the installation starts again. Making the machine again works too.

## A catalog download fails, or its machine stays on a black screen

The download catalog comes from quickget. When quickget cannot find a system's download (Manjaro, CachyOS, Zorin and Rocky Linux with quickget 4.9.10), VM Qontrol says so: download the disc from the system's own website and choose it as an installer disc image. The catalog's Bazzite entry fetches an older installer that stops on a black screen with current UEFI firmware; use the live disc from bazzite.gg.

## A setting did not change anything

Settings marked **Applies at next power on** take effect after the machine is shut down and started again. A restart inside the system is not enough.

## Bridged networking does not work

QEMU's bridge helper and an allowed bridge are needed once. See [[Networking]].

## USB devices cannot be handed over

The USB helper is missing. The USB devices panel offers **Set up…**. See [[USB and Device Passthrough]].
