# Getting Started

From nothing to a running machine in three steps. Each step links to the page with the details.

## 1. Check this computer

Install VM Qontrol (see [[Installing]]) and open it. The welcome page checks this computer: what VM Qontrol needs, what is optional, and what is missing. A missing piece is named with the package that brings it. `vmq doctor` prints the same list in a terminal.

Your account needs access to `/dev/kvm`, which most distributions give to every desktop user. Without it, machines run very slowly; the check says so.

## 2. Make a machine

Click **+  New machine** (Ctrl+N). The wizard asks where the system comes from:

- **Installer disc image**: an `.iso` you downloaded. VM Qontrol recognizes what is on it (Windows editions and builds, the common Linux distributions). You can also drop the file on the window.
- **Download a system**: Windows 10 and 11 straight from Microsoft's catalog, and other systems, macOS among them, from the quickget catalog.
- **Ready-made Linux**: Ubuntu, Debian, Fedora or Alpine, ready in seconds with your user name and SSH key and no installer.
- **Install later**: an empty machine. Add a disc in Settings when you are ready.

For Windows and the major Linux distributions, **Easy Install** answers the installer for you. Type a user name and a password and the machine installs itself. A card on the machine's page shows the progress and says when it has finished. See [[Your First Machine]].

## 3. Use it

- **Power on** (Ctrl+B) starts the machine, and **Open screen** shows it in a viewer window.
- Install the **guest tools** inside the machine for copy and paste, a screen that resizes with the window, and a clean shutdown. See [[Guest Tools]].
- **Settings** (Ctrl+D) changes the hardware. Each setting says what it does, what is recommended, and whether it applies now or at the next power on. See [[Machine Settings]].
- **Snapshots** let you go back to any moment, and **Suspend** saves a running machine to carry on later. See [[Snapshots, Suspend and Clones|Snapshots-Suspend-and-Clones]].
- **Share a folder** of this computer with the machine. It appears inside the machine by itself. See [[Shared Folders]].
- **Ctrl+K** opens a palette of every command, and **Ctrl+?** lists the shortcuts.

## macOS

A macOS machine starts in OpenCore's boot picker. The first time, it boots Apple's recovery image:

1. Choose **Reinstall macOS**.
2. Pick the empty disk. If it is not listed, erase it with **Disk Utility** first.
3. Leave it be. The install restarts several times, and VM Qontrol picks the right disk each time. The disk shows as **macOS Installer** until the last stage is done, then by the name you gave it.

macOS has no driver for any virtual graphics card, so its interface is drawn by the processors and feels slower than other systems. Inside macOS, System Settings → Accessibility → Display → **Reduce transparency** and **Reduce motion** help most. The first hour after setup is the slowest, while macOS indexes its disk.

## When something goes wrong

[[Troubleshooting]] covers the common problems. Each machine's page also has a **Log** tab, and `vmq doctor` checks this computer again.
