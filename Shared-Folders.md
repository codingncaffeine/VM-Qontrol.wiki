# Shared Folders

Share a folder of this computer with a machine, and it appears inside the machine by itself. You don't install anything or type anything inside it. Files saved on either side show up on the other at once.

## Share a folder
**Settings → Shared folders → Share a folder…**, pick the folder, then **Save**. The machine sees it from its next power on. **Read only** lets the machine read the folder but not change it.

From the command line:
```
vmq share "My Machine" ~/Downloads             # --read-only, --name NAME
vmq unshare "My Machine" downloads
vmq status "My Machine"                        # where each folder is in the machine
```

## Where it appears
| System | Where |
|---|---|
| Windows | A drive in **This PC** named after the folder, from Z: down |
| Linux | `/mnt/shared/NAME`, where NAME is the folder's name in lower case |

About a minute after the machine has started, VM Qontrol sets the folders up through the guest tools. On Windows it installs WinFsp, which the Windows driver needs, without asking you to do anything. Every start after that mounts the folders again by itself.

## What the machine needs
- **This computer:** `virtiofsd` (`vmq doctor` names the package).
- **Windows:** the guest tools from the VirtIO driver disc ([[Guest Tools]]). Machines made with Easy Install have them.
- **Linux:** the guest agent (`qemu-guest-agent`) and Linux 5.4 or newer. Ready-made Linux and Easy Install machines have both, along with their own mounter.

## Who owns the files
Inside the machine, shared files belong to the machine's own account. Whatever the machine saves, its administrator included, is yours on this computer.

## If a folder does not appear
- **Check the status:** the Shared folders page in Settings, `vmq status`, or `shares.log` on the machine's **Log** tab says what happened.
- **"Waiting for the guest tools":** install them ([[Guest Tools]]), then power the machine off and on.
- **Fedora or RHEL installed outside VM Qontrol:** SELinux keeps the guest tools from mounting. The status shows the one command to run in the machine once.
- **The machine's account is not its first user** (the Alpine cloud image has its own `alpine` user): the files belong to your account after one power off and on.
- **macOS and the BSDs:** shared folders are not supported.
