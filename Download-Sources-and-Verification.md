# Download Sources and Verification

This page lists everything VM Qontrol downloads, where each file comes from, and how it is checked before use. It
also lists the programs VM Qontrol uses and where those come from.

VM Qontrol makes no connection of its own. It downloads only when you ask, for example when you pick a system in the
New machine wizard, press **Download and insert** for guest tools, or press **Check for updates**. Every download
first goes to a temporary file or folder. If a check fails, it is deleted and the app says why. A file that fails a
check is never used.

## Operating systems

| What | Where it comes from | How it is checked |
|------|---------------------|-------------------|
| **Windows 10 and 11** (Download a system → Windows) | Microsoft's own Media Creation Tool catalog. A small catalog file at a fixed Microsoft link (`go.microsoft.com/fwlink/?LinkId=2156292` for 11, `LinkId=841361` for 10) lists every language and edition, each as one `.esd` file on Microsoft's download network. | The catalog comes over **HTTPS** and must be a real Microsoft cabinet file. Each `.esd` must be on a `*.microsoft.com` server. The image is downloaded from the address the catalog gives, which today is plain HTTP, and its **SHA-1 must match the catalog's**. Then wimlib and xorriso turn it into an installer disc. |
| **Ready-made Linux: Ubuntu 26.04 and 24.04** | `https://cloud-images.ubuntu.com/releases/<version>/release/`, the server image (`ubuntu-<version>-server-cloudimg-amd64.img`) | **SHA-256** from Ubuntu's `SHA256SUMS` in the same folder, over HTTPS |
| **Ready-made Linux: Debian 13 and 12** | `https://cloud.debian.org/images/cloud/<trixie or bookworm>/latest/`, the `generic` image | **SHA-512** from Debian's `SHA512SUMS` in the same folder, over HTTPS |
| **Ready-made Linux: Fedora Cloud** | `https://fedoraproject.org/releases.json`, Fedora's own list of release images (the list Fedora Media Writer reads). VM Qontrol takes the newest Cloud Base image. | **SHA-256** from that same list, over HTTPS |
| **Ready-made Linux: Alpine** | `https://dl-cdn.alpinelinux.org/alpine/latest-stable/releases/cloud/`, the newest `cloudinit` image | **SHA-512** from Alpine's `.sha512` file beside the image, over HTTPS |
| **Everything else in Download a system** (about 90 systems: other Linux distributions, the BSDs, macOS and more) | [quickget](https://github.com/quickemu-project/quickemu), part of quickemu, which you install from your distribution. Its recipe for each system downloads from that system's own servers. VM Qontrol does not change quickget's addresses. | quickget checks the checksum the system publishes. VM Qontrol then checks every file quickget made: each disc must really be a disc image and not a saved error page, and the machine must have everything it needs to boot. Otherwise nothing is added to your library. |

Ready-made Linux images are kept in VM Qontrol's data folder, so the next machine from the same image takes seconds.
A kept image is checked against the publisher's checksum again each time it is used. When the publisher has a newer
build, the old file is replaced.

Some systems in quickget's catalog have **no published checksum**: Azure Linux, Batocera, CrunchBang++, Endless OS,
GNOME OS, Guix, macOS and ReactOS (quickget 4.9.9). For these, quickget downloads from the system's own servers, and
VM Qontrol can only check that the result is a real disc image. If that is not enough for you, download the system
yourself, check it the way its publisher says, and choose the file as an **Installer disc image**.

## Guest tools and helpers

| What | Where it comes from | How it is checked |
|------|---------------------|-------------------|
| **VirtIO driver disc for Windows** (`virtio-win.iso`: drivers, the SPICE agent, the QEMU guest agent and the virtio-fs client) | The virtio-win project's stable release: `https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso` | Every redirect is followed over **HTTPS**, never plain HTTP. The project publishes no checksum for this disc, so VM Qontrol checks what it can: the file must be the size the server announced, its volume label must start with `virtio-win`, and it must hold `virtio-win-guest-tools.exe`. Windows itself checks the drivers' signatures when it installs them. |
| **WinFsp** (needed by Windows for shared folders) | Its official GitHub release: `https://github.com/winfsp/winfsp/releases/download/v2.1/winfsp-2.1.25156.msi` | The version is **pinned**, and the file's **SHA-256 must match the value built into VM Qontrol** (`073A70E0…DB9F7A`). Any other file is refused. |
| **Guest agents in ready-made Linux machines** (`qemu-guest-agent`, `sudo`) | The guest distribution's own package repositories, installed by cloud-init on first boot | The guest's package manager checks its own signatures |
| **Guest tools commands for Linux guests** (Summary → Guest tools) | The guest distribution's own package repositories. VM Qontrol shows a command such as `sudo apt install qemu-guest-agent spice-vdagent`; you run it in the guest. | The guest's package manager checks its own signatures |

## The programs VM Qontrol uses

VM Qontrol bundles no virtualization programs. QEMU, the UEFI firmware (OVMF), swtpm, the SPICE viewer, virtiofsd,
passt, osinfo-db, wimlib, xorriso, quickemu and the rest come **from your distribution's packages**, which your package
manager checks with the distribution's signatures. [[Installing]] lists the package names for each distribution, and
`vmq doctor` shows what is installed and what is missing.

What VM Qontrol ships itself is only its own code and the .NET runtime it is built with.

## Update check

**Check for updates** sends one request to GitHub's public API
(`https://api.github.com/repos/codingncaffeine/VM-Qontrol/releases/latest`) and only reads the version number. It
downloads nothing. It runs only when you press the button.

## Checking a VM Qontrol download

- **AUR (`vm-qontrol-bin`)**: the package recipe pins the release tarball's SHA-256, so `makepkg` refuses a different file.
- **GitHub releases**: from the next release on, each release carries a `SHA256SUMS` file. Download it next to the
  package you chose and run:

  ```sh
  sha256sum -c --ignore-missing SHA256SUMS
  ```

## What is not checked yet

These are honest limits, not plans that are already done:

- **Signatures on checksum files.** Ubuntu, Debian and Fedora also sign their checksum lists with their own keys.
  VM Qontrol reads the checksum lists over HTTPS from the publisher's own server, but it does not check those
  signatures yet. HTTPS protects against someone changing files on the way, but not against a break-in on the
  publisher's server.
- **Windows images use SHA-1.** That is the only checksum in Microsoft's catalog. The catalog itself comes over HTTPS
  from Microsoft.
- **The VirtIO driver disc has no published checksum** (see above).
- **Systems without a checksum in quickget** (see above).

## Reporting a problem

If a download fails a check again and again, or you find a source that should be listed here, please open an issue on
[GitHub](https://github.com/codingncaffeine/VM-Qontrol/issues).
