# Installing

VM Qontrol ships with .NET inside. QEMU and its helpers come from your distribution.

## Ways to install

| Way | For | Notes |
|-----|-----|-------|
| AUR package `vm-qontrol-bin` | Arch and derivatives | Installs `vmqontrol` and `vmq`. |
| `.deb` (`vm-qontrol_<version>_amd64.deb`) | Debian, Ubuntu | Installs to `/usr/lib/vm-qontrol`, with `vmqontrol` and `vmq` in `/usr/bin`. |
| glibc tarball (`VMQontrol-<version>-linux-x64.tar.gz`) | Other glibc distributions (Fedora and others) | Extract it and run `./vmqontrol`. |
| musl tarball (`VMQontrol-<version>-linux-musl-x64.tar.gz`) | Alpine and other musl distributions | Extract it and run `./vmqontrol`. |

In a tarball, `./vmq help` shows the command line. All packages are for x86_64.

The `.deb` depends on QEMU (`qemu-system-x86`, `qemu-utils`), `ovmf` and `gpgv` (which checks download signatures), and recommends `swtpm`, `swtpm-tools`, `virt-viewer`, `osinfo-db`, `virtiofsd`, `passt`, `spice-client-glib-usb-acl-helper` and `freerdp3-x11`. The AUR package depends on `qemu-desktop`, `edk2-ovmf`, `freerdp` and `gnupg`, with the rest optional.

## What it needs from your distribution

| Need | Arch | Debian / Ubuntu | Fedora | Alpine |
|------|------|-----------------|--------|--------|
| QEMU | `qemu-desktop` | `qemu-system-x86 qemu-utils` | `qemu-system-x86 qemu-img` | `qemu-system-x86_64 qemu-img` |
| UEFI firmware | `edk2-ovmf` | `ovmf` | `edk2-ovmf` | `ovmf` |
| TPM (Windows 11) | `swtpm` | `swtpm swtpm-tools` | `swtpm swtpm-tools` | `swtpm` |
| Viewer | `virt-viewer` or `spice-gtk` | `virt-viewer` or `spice-client-gtk` | `virt-viewer` or `spice-gtk-tools` | `virt-viewer` |
| OS detection | `osinfo-db` | `osinfo-db` | `osinfo-db` | `osinfo-db` |

Optional:

| Feature | Arch | Debian / Ubuntu | Fedora |
|---------|------|-----------------|--------|
| Shared folders | `virtiofsd` | `virtiofsd` | `virtiofsd` |
| Faster user networking | `passt` | `passt` | `passt` |
| Windows downloads | `wimlib libisoburn` | `wimtools xorriso libarchive-tools` | `wimlib-utils xorriso bsdtar` |
| OS download catalog | `quickemu` | `quickemu` | `quickemu` |
| Download signatures | `gnupg` | `gpgv` | `gnupg2` |

On Alpine, Windows downloads use `wimlib xorriso libarchive-tools`, and download signatures use `gpgv`. Alpine has no Secure Boot firmware build, and quickget is not packaged there, so the download catalog is unavailable unless you install quickemu yourself.

Your account needs access to `/dev/kvm`, through the `kvm` group or your distribution's default rule.

## Run the host check

Open the app and look at the welcome page, or run this in a terminal:

```
vmq doctor
```

It lists what is installed, what is missing, and the command that installs each missing piece for your distribution. It checks QEMU, `qemu-img`, UEFI firmware, Secure Boot firmware, the TPM emulator, the screen viewer, USB helper, the OS database, shared folders, fast networking, Windows download tools, the download catalog, bridged networking, and hardware acceleration (KVM).

After you install something, press **Check again** on the welcome page.

## Trying a build safely

Set `VMQONTROL_HOME=DIR` to keep every setting, log and machine under `DIR` instead of your usual folders.

## Building from source

You need the .NET 10 SDK.

```
dotnet build VmQontrol.slnx -c Release
src/VmQontrol.App/bin/Release/net10.0/vmqontrol
```

Next: [[Your First Machine]].
