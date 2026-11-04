# Machine Settings

Open **Settings** on the machine's page (Ctrl+D). Every setting shows when it takes effect: **Applies at next power on** (shut down and start again; a restart inside the system is not enough) or **Applies now**. Press **Save** (Ctrl+S) to keep your changes.

| Page | What it does |
|------|--------------|
| **General** | **Name**, **Operating system** (decides the virtual hardware; change it only if the machine was made with the wrong one) and **Notes**. |
| **Memory** | How much memory the machine gets, with a recommended amount. **WHILE IT RUNS**: **Memory it may use now** can be lowered to give memory back, then raised up to the start amount. Press **Apply now**. |
| **Processors** | Core count. **Add processors while it runs** lets you add cores without shutting down (set **Up to**). **Nested virtualization** lets the guest run its own virtual machines (WSL 2, Hyper-V, Docker Desktop). **ADVANCED**: **Processor model**; leave it empty for this computer's own processor. |
| **Hard disks** | **Changes at power off**: keep them (recommended) or discard. **Size** (disks grow, never shrink), **Connected as** (bus), **Speed limit** (MB/s and IOPS), **Compact** (machine off, no snapshots), **Add a disk**. |
| **CD/DVD and floppy** | **Change disc…**, **Eject**, **Remove**, **Add a CD/DVD drive**. Discs can be changed while it runs. "Until the system is installed" keeps an installer in the drive only while the disk is empty. |
| **Network** | **Connection** (NAT, bridged, private segment), **Adapter**, **MAC address**, **Cable connected at power on**, **SSH port**, **Port forwards**. See [[Networking]]. |
| **USB** | **Controller** (USB 3 suits current systems) and **ALWAYS CONNECTED** devices. See [[USB and Device Passthrough]]. |
| **Host drives** | A disk, partition or disc drive of this computer, handed over as a USB drive. **Choose host drives…**. |
| **Sound** | **Sound card** and **Microphone**. Sound plays through the viewer window. |
| **Display** | **Where the screen is shown**, **Viewer program**, **Open full screen**, **Copy and paste**, **Drag files in**, **Graphics adapter**, **3D acceleration**, **Starting resolution**, **Monitors**. Copy and paste and dragging files need the [[Guest Tools]]. |
| **Keyboard and mouse** | **Keyboard**, **Pointer** (a tablet pointer follows your mouse exactly), **Keyboard layout**. |
| **Firmware and TPM** | **UEFI firmware**, **Secure Boot** (Windows 11 needs it to install), **TPM 2.0**. Changing UEFI on an installed system stops it starting. |
| **Serial port** | The console shown on the machine's **Console** tab. Also lists **THIS COMPUTER'S SERIAL PORTS** to hand over. |
| **Performance** | Off until you choose it. **Set up for gaming**, **Pin processors**, **An I/O thread for each disk**, **Huge pages**, **LOOKING GLASS** shared memory, and **PCI DEVICES** (**Show every device**, **Hand over**). |
| **Boot and devices** | **Boot order** (BIOS machines), **Boot menu at every power on**, **Random-number generator**, **Memory ballooning**, **Watchdog**, **Report crashes (pvpanic)**, **VirtIO socket (vsock)**. |
| **Shared folders** | Share a folder of this computer with the machine. **Share a folder…**, **Read only**, **Stop sharing**. It appears in the machine by itself: a drive named after the folder in Windows, `/mnt/shared/NAME` in Linux. See [[Shared Folders]]. |
| **AutoProtect** | Take snapshots automatically while the machine runs: **How often** and **How many to keep**. Off by default. |
| **Advanced** | **Extra QEMU arguments**, one per line, added at the end of the command. A wrong argument stops the machine starting, and the reason is shown. |
| **Change history** | Every saved change, newest first. **Restore** puts the settings back as they were before that change. |

Tip: **Copy the QEMU command line** in the machine's ⋯ menu shows exactly what will run.

## What each page's "recommended" means

Where a setting has a recommended value, the page says so beside it. Memory and processor defaults depend on the system and on this computer.

See also [[Networking]], [[Snapshots, Suspend and Clones|Snapshots-Suspend-and-Clones]].
