# Security and Safety

VM Qontrol was audited before its first release (v0.0.5) for three things: what it runs and stores, what happens with
damaged or hostile files, and what happens when something fails halfway. This page says what it does about each.

## What runs, and as whom

- VM Qontrol and every machine run **as you**. There is no background service and nothing runs as root by default.
- Your account needs access to `/dev/kvm` (most distributions allow it by default, or through the `kvm` group).
- A few host changes ask for your password **once, through your desktop's own prompt**, and only when you use them:
  PCI handover, turning on nested virtualization for the computer, huge pages, host drives, serial port access (adds
  you to the `uucp` group), and reading a root-only libvirt disk when you import it.
- USB passthrough needs no password: it uses spice-gtk's USB helper, the same one virt-viewer uses.
- Every program VM Qontrol starts gets its arguments as a list, never through a shell command line built from your
  settings, and the scripts behind a password prompt are fixed text that only receives checked values (for example, a
  PCI address must look like `0000:0b:00.0`).

## Your secrets

- Easy Install's answer disc holds the Windows password and product key (Linux installs hold only a password hash). It
  is created readable **by your account only**.
- Each running machine's sockets live in a folder only you can open (`$XDG_RUNTIME_DIR`). If your session has no
  `XDG_RUNTIME_DIR`, VM Qontrol uses `/tmp/vmqontrol-<you>`, and refuses to if another account made that folder or it is a link.
- **Collect support data** leaves out notes, account names and your home folder's name.

## Files from other people

Treat a machine someone sent you like any other download. VM Qontrol checks it like one:

- **Imported VMware, VirtualBox and OVF machines** may only name disk and disc *images* (`.vmdk`, `.vdi`, `.qcow2`,
  `.iso` and so on) that are ordinary files outside the system's own folders. A descriptor that names `/etc/…`, a device
  or a link to one is refused. A disk your account cannot read is never copied with a password prompt unless you picked
  it yourself or it is in libvirt's own image folder.
- **An OVA** is unpacked with plain file names only.
- **A VM Qontrol machine shared as a `.tar`** is unpacked as plain files and folders (no links, nothing outside its own
  folder) and checked against its checksums. Anything in it that reaches outside the machine is **removed**: extra QEMU
  arguments, host drives, serial ports, shared folders, PCI devices, USB devices it would take at power on, and discs
  from outside its folder. The machine's notes list what was removed, so you can add back what you trust.
- **Paths and names with commas** (for example a machine called "Ubuntu, test") are escaped for QEMU, so a value can
  never add QEMU options.
- **An exported quickemu `.conf`** quotes every value, because quickemu reads the file as a bash script.
- **Damaged disc images** end with a message in the wizard, never a hang; the disc readers check every size they read.

## What the guest can and cannot do

- What a guest's agent sends back is read by type and size: a wrong type reads as missing, an answer over 64 MiB is cut
  off, and the install-progress log a guest writes is only read in part. A guest cannot make VM Qontrol hang or run
  out of memory this way, and nothing a guest sends is used as a file path or a command.
- In Settings → Display, **Copy and paste** and **Drag files in** can be turned off to keep a machine apart from your desktop.

## Your data when something fails

- **Settings, machine files and snapshot lists are written whole or not at all**: a new file is written, flushed to
  disk, then renamed over the old one. A crash or a full disk mid-save leaves the old file intact.
- **A damaged file is kept, never overwritten.** A settings file that cannot be read is kept as `settings.json.bad-<date>`
  and the app tells you at start; a damaged snapshot list is kept as `snapshots.json.bad-<date>` (the snapshots
  themselves stay on the disks). A machine file with a missing section shows an error card instead of crashing the app.
- **Two starts at once** (a double click, another window, or `vmq`) cannot step on each other: the second is refused.
  A start that fails halfway stops what it started, so no machine keeps running where the app cannot see it.
- **Delete, clone, move and compact** check whether the machine runs, wherever it was started. **Delete refuses** a
  folder that is a library folder or holds other machines (a quickemu `.conf` can name a disk right beside the library).
- **A used machine whose disk has gone missing is not given a blank disk**: it says the disk is missing and where a
  shared copy may be.
- **Moving a machine to another drive** copies into a hidden folder, checks it, then renames it into place; an
  interrupted move never leaves two copies of the same machine.
- **Snapshots on machines with several disks** are all-or-none.
- **Cancelling** a clone, compact, move or export stops the copying program and removes the half-made copy. Staging
  folders left by a crash (`.importing`, `.downloads` in the library) are cleared after a week.
- A machine whose guest ignores the power button goes back from "Shutting down…" to "Running", and a frozen QEMU or a
  control connection held by another program is reported instead of waited on for ever.

## Downloads

- Windows comes from Microsoft's own catalog. The catalog is fetched over HTTPS, and every image file is checked against
  the catalog's checksum before use.
- Ready-made Linux images are checked against the checksum their distribution publishes, and WinFsp against a checksum
  built into VM Qontrol.
- Where the publisher signs its downloads (Ubuntu, Debian, Fedora and Alpine), the signature is checked against the
  publisher's key built into VM Qontrol, including discs downloaded through quickget.
- The VirtIO driver disc is fetched over HTTPS and checked to be a real driver disc (size, label and contents) before use.
- [[Download Sources and Verification]] lists every source, how each one is checked, and what is not checked yet.

## Reporting a problem

If you find a security problem, please open an issue on
[GitHub](https://github.com/codingncaffeine/VM-Qontrol/issues) with the steps to reproduce it (leave out anything
private).
