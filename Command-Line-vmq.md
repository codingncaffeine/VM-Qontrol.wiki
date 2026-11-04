# Command Line: vmq

`vmq` controls machines from a terminal. It is installed beside the app (`/usr/bin/vmq` in the `.deb`, or `./vmq` in a tarball). Run `vmq help` for this list.

`MACHINE` is a name in the library, a `vm.json`, a machine folder or a quickemu `.conf`. `list`, `inspect` and `detect` only read. `VMQONTROL_HOME=DIR` keeps every setting, log and machine under `DIR` instead of the usual folders.

```
Usage: vmq <command> [options]

  list [FOLDER]       List the machines in a library folder (default: the library).
  inspect MACHINE     Show a machine's settings, anything missing, and the QEMU command it would start.
  detect FILE.iso     Name the operating system on an installer disc.
  create NAME [--iso FILE] [--os OS] [--disk-gib N] [--memory-mib N] [--cores N] [--bios] [--tpm] [--[no-]secure-boot]
         [--easy-install --user NAME [--password-file FILE|-] [--edition N] [--key KEY] [--lean] [--drivers virtio-win.iso] [--first-logon CMD]]
                      Make a new machine in the library (the system is detected from --iso when --os is left out).
                      --easy-install installs Windows, Ubuntu, Fedora/RHEL or Debian with no questions
                      (Linux needs a password; --power-off-when-done stops the machine after installing).
                      --password-file reads the account's password from FILE, or from standard input with "-";
                      --password P still works, but every user of this computer can read it in the process list.
                      --lean (Windows) removes the bundled promotions, games and ads while installing.
  template MACHINE [--undo]
                      Make a machine that is off into a template (never started, only cloned), or back.
  clone MACHINE NEW [--linked]
                      Copy a machine that is off. --linked shares its disks as they are now instead of copying
                      them (seconds, almost no space); both machines keep their own changes from then on.
  start MACHINE [--headless] [--paused]
                      Power the machine on. With a screen, the viewer opens.
  status MACHINE      Whether the machine is running, its process and its SSH port.
  shutdown MACHINE    Ask the guest to shut down (the power button).
  poweroff MACHINE    Turn the machine off at once (unsaved work in the guest is lost).
  suspend MACHINE     Save the running machine's state to its folder and turn it off; start carries on from it.
  keep-changes / discard-changes MACHINE
                      For a machine whose changes are not kept at power off (Settings -> Hard disks): write the
                      last session's changes into its disks, or throw them away.
  discard-suspended MACHINE
                      Throw the saved state away: the next start begins afresh, as after a power cut.
  pause / resume / reset MACHINE
  screenshot MACHINE FILE.png
  exec MACHINE PROGRAM [ARG...]
                      Run a program inside the guest and print what it printed (needs the guest agent; Windows'
                      agent runs programs only when allowed). The exit code is the program's.
  share MACHINE FOLDER [--read-only] [--name NAME] / unshare MACHINE NAME|FOLDER
                      Share a folder of this computer with the machine, from its next power on. It appears in the
                      machine by itself once the guest tools answer: /mnt/shared/NAME in Linux, a drive named after
                      the folder in Windows; every start after that mounts it again.
  copy-to MACHINE FILE GUEST-PATH / copy-from MACHINE GUEST-PATH FILE
                      Copy a file into or out of the guest through its agent, with no shared folder or network.
  cable MACHINE on|off
                      Plug the machine's network cable in or pull it out while it runs.
  capture MACHINE FILE.pcap / capture MACHINE --stop
                      Write every packet of the machine's network adapter to a file Wireshark opens.
  import FILE [--name NAME]
              Copy a machine from VMware (.vmx), VirtualBox (.vbox), an OVF appliance (.ovf, .ova), libvirt
              (.xml), a disk on its own, or a VM Qontrol export (.tar) into the library. The original is only read.
  support FILE.tar.gz Collect what someone helping you needs (system, QEMU, checks, logs, machine settings) into
                      one file, with your home folder, user name, notes and account names left out.
  doctor              Check this computer: what VM Qontrol needs, what is missing, and the command that installs it.
  version             Print the version and license.
  help                Show this help.
```

## Examples

Check this computer, then make and start a Linux machine that installs itself:

```
vmq doctor
read -rs pw && printf %s "$pw" | vmq create demo --iso ~/Downloads/ubuntu.iso --easy-install --user me --password-file -
vmq start demo
vmq status demo
```

Make a template and a linked copy of it:

```
vmq template base
vmq clone base test1 --linked
```

Run a command in a guest that has the [[Guest Tools]]:

```
vmq exec demo uname -a
```

## Exit codes

Commands return 0 on success, 1 when they fail, and 2 for a missing argument or unknown command. `inspect` returns 3 when the machine has problems or cannot start. `exec` returns the program's own exit code (124 if it was still running).

See also [[Importing Machines]] and [[Networking]].
