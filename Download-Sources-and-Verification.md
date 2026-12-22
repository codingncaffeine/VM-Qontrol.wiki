# Download Sources and Verification

This page lists everything VM Qontrol downloads, where each file comes from, and how it is checked before use. It
also lists the programs VM Qontrol uses and where those come from.

VM Qontrol makes no connection of its own. It downloads only when you ask, for example when you pick a system in the
New machine wizard, press **Download and insert** for guest tools, or press **Check for updates**. Every download
first goes to a temporary file or folder. If a check fails, it is deleted and the app says why. A file that fails a
check is never used.

## Two kinds of check

- **Checksum:** the file's SHA-256 (or SHA-512) must equal the one its publisher lists. This catches a damaged
  download or a file changed on the way.
- **Signature:** the checksum list itself (or the file) carries the publisher's OpenPGP signature. VM Qontrol checks it
  with `gpgv`, GnuPG's verify-only tool (the one apt uses), against **publisher keys built into VM Qontrol**. Each
  key's fingerprint is pinned in the code and was taken from the publisher's own page. This also catches a file
  changed on a mirror or on the publisher's web server, because only the publisher's key can make that signature.

`gpgv` runs in an empty, throwaway home folder, so keys in your own keyring never count. A signature passes only when
`gpgv` calls it good and it was made by one of that publisher's pinned keys.

## Built-in publisher keys

| Publisher | Signs | Key fingerprint | Taken from |
|-----------|-------|-----------------|------------|
| Ubuntu (cloud images) | `SHA256SUMS` on cloud-images.ubuntu.com | `D2EB 4462 6FDD C30B 513D 5BB7 1A5D 6C4C 7DB8 7C81` | Ubuntu's keyserver |
| Ubuntu (installer discs, every flavor) | `SHA256SUMS` beside each disc | `8439 38DF 228D 22F7 B374 2BC0 D94A A3F0 EFE2 1092` | [ubuntu.com: How to verify Ubuntu](https://ubuntu.com/tutorials/how-to-verify-ubuntu) |
| Debian (installer discs) | `SHA512SUMS` beside each disc | `DF9B 9C49 EAA9 2984 3258 9D76 DA87 E80D 6294 BE9B`, `F41D 3034 2F35 4669 5F65 C669 4246 8F40 09EA 8AC3`, `1046 0DAD 7616 5AD8 1FBC 0CE9 9880 21A9 64E6 EA7D` | [debian.org/CD/verify](https://www.debian.org/CD/verify) |
| Fedora 43 to 46 | the `CHECKSUM` file beside each image and disc | `C6E7 F081 CF80 E131 4667 6E88 829B 6066 3164 5531` (43), `36F6 12DC F27F 7D1A 48A8 35E4 DBFC F71C 6D9F 90A6` (44), `4F50 A611 4CD5 C697 6A7F 1179 655A 4B02 F577 861E` (45), `D924 B10D 3E81 0DAB DD8B 56B5 96E7 E914 9121 1FCE` (46) | [fedoraproject.org/fedora.gpg](https://fedoraproject.org/fedora.gpg) |
| Alpine (cloud images) | each image (`.asc`) | `F26A DFAD BAE7 02EF 7AF6 3745 9DA7 EF23 BFFC DF22` | [alpinelinux.org/cloud](https://alpinelinux.org/cloud/) |
| Arch Linux (cloud images) | each build's checksum file (`.SHA256.sig`) | `1B9A 1698 4A4E 8CB4 4871 2D2A E0B7 8BF4 326C 6F8F` | [arch-boxes README](https://gitlab.archlinux.org/archlinux/arch-boxes) |
| Omarchy (installer discs) | each disc (`.sig`) | `40DF B630 FF42 BCFF B047 046C F013 4EE6 80CA C571` | [omarchy-iso README](https://github.com/omacom-io/omarchy-iso#verify-the-download) |

The key files are in the source code under `src/VmQontrol.Core/Downloads/Keys/`. When Fedora starts signing with a key
newer than Fedora 46's, a newer VM Qontrol is needed for its downloads. Until then, such a download is refused, never
taken unchecked.

## Operating systems

| What | Where it comes from | How it is checked |
|------|---------------------|-------------------|
| **Windows 10 and 11** (Download a system → Windows) | Microsoft's own Media Creation Tool catalog. A small catalog file at a fixed Microsoft link (`go.microsoft.com/fwlink/?LinkId=2156292` for 11, `LinkId=841361` for 10) lists every language and edition, each as one `.esd` file on Microsoft's download network. | The catalog comes over **HTTPS** and must be a real Microsoft cabinet file. Each `.esd` must be on a `*.microsoft.com` server. Its **SHA-1 must match the catalog's**. The image itself comes over plain HTTP, because Microsoft's download network serves no valid HTTPS certificate for it, so this SHA-1 from the HTTPS catalog is what protects it. Then wimlib and xorriso turn it into an installer disc. |
| **Ready-made Linux: Ubuntu 26.04 and 24.04** | `https://cloud-images.ubuntu.com/releases/<version>/release/`, the server image | **Signature** on `SHA256SUMS`, then the image's **SHA-256** |
| **Ready-made Linux: Debian 13 and 12** | `https://cloud.debian.org/images/cloud/<trixie or bookworm>/latest/`, the `generic` image | **SHA-512** from `SHA512SUMS` over HTTPS. Debian does not sign its cloud images' checksum lists. |
| **Ready-made Linux: Fedora Cloud** | The newest Cloud Base image named in `https://fedoraproject.org/releases.json`, the list Fedora Media Writer reads | **Signature** on the `CHECKSUM` file beside the image, whose SHA-256 must also equal the release list's, then the image's **SHA-256** |
| **Ready-made Linux: Alpine** | `https://dl-cdn.alpinelinux.org/alpine/latest-stable/releases/cloud/`, the newest `cloudinit` image | The image's **SHA-512**, then the **signature** on the image itself |
| **Ready-made Linux: Arch** | `https://geo.mirror.pkgbuild.com/images/latest/`, the newest dated `cloudimg` build | The **signature** on the build's checksum file, then the image's **SHA-256** |
| **Omarchy** (Download a system → Omarchy) | `https://iso.omarchy.org/omarchy-<version>-x86.iso`, where the version is the latest release of [omacom/omarchy](https://github.com/omacom/omarchy/releases), as Omarchy's own instructions find it | The disc's **SHA-256** must match the `.sha256` file beside it, then the **signature** in the `.sig` file beside it must be a good one from Omarchy's release key. A disc that fails either is deleted. |
| **Ubuntu (every flavor), Debian and Fedora** in Download a system | [quickget](https://github.com/quickemu-project/quickemu), which downloads from the publisher or one of its mirrors | quickget checks the checksum. Then VM Qontrol reads the publisher's signed checksum list from beside the disc, checks its **signature**, and the disc's own hash must be the one it lists. All 155 release entries for these systems in quickget's catalog have one. |
| **Everything else in Download a system** (other Linux distributions, the BSDs, macOS and more, about 80 systems) | quickget, from each system's own servers. VM Qontrol does not change quickget's addresses. | quickget checks the **checksum** the system publishes. Then VM Qontrol checks that every disc is a real disc image, not a saved error page, and that the machine has everything it needs to boot. |

Ready-made Linux images are kept in VM Qontrol's data folder, so the next machine from the same image takes seconds.
A kept image is checked against the publisher's checksum again each time it is used. When the publisher has a newer
build, the old file is replaced.

## Guest tools and helpers

| What | Where it comes from | How it is checked |
|------|---------------------|-------------------|
| **VirtIO driver disc for Windows** (`virtio-win.iso`: drivers, the SPICE agent, the QEMU guest agent and the virtio-fs client) | The virtio-win project's stable release: `https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso` | Every redirect is followed over **HTTPS**, never plain HTTP. The file must be the size the server announced, its volume label must start with `virtio-win`, and it must hold `virtio-win-guest-tools.exe`. The project signs nothing (its own package repository is set to `gpgcheck=0`), and its checksum file covers only its RPM packages. Windows itself checks the drivers' signatures when it installs them. |
| **WinFsp** (needed by Windows for shared folders) | Its official GitHub release: `https://github.com/winfsp/winfsp/releases/download/v2.1/winfsp-2.1.25156.msi` | The version is **pinned**, and the file's **SHA-256 must match the value built into VM Qontrol** (`073A70E0…DB9F7A`). Any other file is refused. |
| **Guest agents in ready-made Linux machines** (`qemu-guest-agent`, `sudo`) | The guest distribution's own package repositories, installed by cloud-init on first boot | The guest's package manager checks its own signatures |
| **Guest tools commands for Linux guests** (Summary → Guest tools) | The guest distribution's own package repositories. VM Qontrol shows a command such as `sudo apt install qemu-guest-agent spice-vdagent`; you run it in the guest. | The guest's package manager checks its own signatures |

## The programs VM Qontrol uses

VM Qontrol bundles no virtualization programs. QEMU, the UEFI firmware (OVMF), swtpm, the SPICE viewer, virtiofsd,
passt, osinfo-db, wimlib, xorriso, gpgv, FreeRDP, quickemu and the rest come **from your distribution's packages**,
which your package manager checks with the distribution's signatures. [[Installing]] lists the package names for each
distribution, and `vmq doctor` shows what is installed and what is missing.

When VM Qontrol offers to install a missing package for you, it runs your distribution's own package manager (`pacman`,
`apt-get`, `dnf`, `apk` or `zypper`) through your desktop's password prompt. It installs only package names from its own
fixed list and adds no extra repositories.

What VM Qontrol ships itself is only its own code and the .NET runtime it is built with.

## Update check

**Check for updates** sends one request to GitHub's public API
(`https://api.github.com/repos/codingncaffeine/VM-Qontrol/releases/latest`) and only reads the version number. It
downloads nothing. It runs only when you press the button.

## Checking a VM Qontrol download

- **AUR (`vm-qontrol-bin`)**: the package recipe pins the release tarball's SHA-256, so `makepkg` refuses a different file.
- **GitHub releases** (from 0.0.7): each release carries a `SHA256SUMS` file. Download it next to the package you chose
  and run:

  ```sh
  sha256sum -c --ignore-missing SHA256SUMS
  ```

## What cannot be checked

These are the publishers' limits. VM Qontrol checks everything they publish:

- **Debian's cloud images** have a checksum list but no signature.
- **The VirtIO driver disc** has neither a checksum nor a signature (see above).
- **Windows images** have only a SHA-1 in Microsoft's catalog, and Microsoft's download network serves them over plain
  HTTP. The catalog itself comes over HTTPS from Microsoft.
- **Ubuntu daily builds** are not signed where quickget downloads them. Their checksum still decides, and the app's log
  says so.
- **Other systems in quickget's catalog** are checked by checksum only. Azure Linux, Batocera, CrunchBang++, Endless
  OS, GNOME OS, Guix, macOS and ReactOS publish no checksum at all (quickget 4.9.9). For those, VM Qontrol can only
  check that the result is a real disc image. If that is not enough for you, download the system yourself, check it
  the way its publisher says, and choose the file as an **Installer disc image**.
- **Without `gpgv`** (possible with the tarballs), signatures are not checked. Checksums still decide, the app's log
  says so, and `vmq doctor` names the package. The `.deb`, AUR and Alpine packages install `gpgv`.

## Reporting a problem

If a download fails a check again and again, or you find a source that should be listed here, please open an issue on
[GitHub](https://github.com/codingncaffeine/VM-Qontrol/issues).
