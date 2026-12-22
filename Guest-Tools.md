# Guest Tools

Guest tools are small programs that run inside the machine and talk to VM Qontrol. They bring:

- Copy and paste between this computer and the machine
- Dragging files in
- A screen that follows the window's size (and your monitor's resolution in full screen)
- The machine's address, shown in the app
- A clean shut down from the app

Without them the machine still works, but these features do not.

## How the app shows it

Open the machine's **Summary** page. The **GUEST TOOLS** card has a colored dot and a status line:

| Status | Meaning |
|--------|---------|
| Power the machine on to check for them. | The machine is off. |
| Running: the address, a clean shut down and the clock work through them. | All good. |
| Not answering yet: the system is still starting (or the tools are not installed). | Wait a moment. |
| Not installed. Copy and paste ... needs them ... | Install them (below). |

When the tools are missing, a **Guest tools not installed** badge also appears near the top of the machine's page. Click it to jump to the card. **How to install** opens the steps right there.

## Windows

1. Open the machine's **Summary** page, then the **GUEST TOOLS** card, then **How to install**.
2. Press **Download and insert the guest tools**. VM Qontrol downloads the VirtIO driver disc once (from the virtio-win project, checked before use) and reuses it for every machine. If you already have a `virtio-win.iso`, press **Use my own disc image…**. Once the disc is on this computer, the button reads **Insert the guest tools**.
3. In the machine, open File Explorer, then This PC, then the CD drive named "virtio-win".
4. Run `virtio-win-guest-tools.exe` as administrator (right-click it and choose Run as administrator). Accept its steps. It installs the drivers, the guest agent and the SPICE agent.
5. Let it finish, then restart the machine when it asks.
6. To check the display driver, open Device Manager. Under Display adapters you should see Red Hat QXL controller.

A Windows machine made with Easy Install and **Recommended: install them** gets the tools for you.

The guest tools are made for Windows 10 and newer. Windows 7 and 8 have none to install: those machines run on the disk, network, sound and display drivers Windows carries itself, without copy and paste or a screen that follows the window, and the machine's page says so.

## Linux

Open the same card. It shows one command for your distribution, with a **Copy** button. Paste it into a terminal in the machine. It installs `qemu-guest-agent` and `spice-vdagent` and turns the agent on. Then log out and back in (or restart) so the desktop picks up copy and paste.

| Distribution | Command |
|--------------|---------|
| Debian, Ubuntu and relatives | `sudo apt install -y qemu-guest-agent spice-vdagent && sudo systemctl enable --now qemu-guest-agent` |
| Fedora, RHEL and relatives | `sudo dnf install -y qemu-guest-agent spice-vdagent && sudo systemctl enable --now qemu-guest-agent` |
| Arch and relatives | `sudo pacman -S --needed qemu-guest-agent spice-vdagent && sudo systemctl enable --now qemu-guest-agent` |
| openSUSE | `sudo zypper install -y qemu-guest-agent spice-vdagent && sudo systemctl enable --now qemu-guest-agent` |
| Alpine | `doas apk add qemu-guest-agent spice-vdagent && doas rc-update add qemu-guest-agent && doas rc-service qemu-guest-agent start` |
| Void | `sudo xbps-install -y qemu-guest-agent spice-vdagent && sudo ln -s /etc/sv/qemu-ga /var/service/` |
| Gentoo | `sudo emerge app-emulation/qemu-guest-agent app-emulation/spice-vdagent && sudo rc-update add qemu-guest-agent default` |
| NixOS | In `configuration.nix`: `services.qemuGuest.enable = true; services.spice-vdagentd.enable = true;` then `sudo nixos-rebuild switch` |

For another system the card tells you to install `qemu-guest-agent spice-vdagent` with its package manager and enable the agent.

## FreeBSD

Run as root in the machine: `pkg install -y qemu-guest-agent && sysrc qemu_guest_agent_enable=YES && service qemu-guest-agent start`, then restart.

## macOS

macOS has no SPICE guest tools. Copy and paste and the guest agent are not available. Shared folders and the network work without them.

See also [[Troubleshooting]].
