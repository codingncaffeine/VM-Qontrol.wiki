# Your First Machine

Click **+  New machine** (or press Ctrl+N, or **Create a virtual machine** on the welcome page). The wizard asks where the system comes from.

## Choose a source

| Choice | What it does |
|--------|--------------|
| **Installer disc image** | Pick an `.iso` you downloaded (**Choose disc image…**, or drop the file on the page). The system on it is detected. |
| **Download a system** | Pick from the catalog. VM Qontrol downloads and checks it. |
| **Ready-made Linux** | Ubuntu, Debian, Fedora, Alpine or Arch from the distribution's own cloud image, ready in seconds with no installer. See below. |
| **Install later** | Makes the machine now with an empty disk. Attach an installer from Settings later. |
| **From a template** | Makes a copy of a template. See below. |

If the detection is wrong, choose the right system under **Which system is this?**. The system decides the virtual hardware: processor features, disk and network adapters, and firmware.

## Windows from Microsoft

In **Download a system**, Windows 10 and Windows 11 come straight from Microsoft's own catalog. VM Qontrol checks the download and turns it into an installer disc. This needs the Windows download tools (see [[Installing]]; `vmq doctor` names them). Pick the **Edition to install**. Pro suits most people, and your license key decides which edition you may activate.

Other systems, including macOS, come from the quickget catalog, which needs `quickemu` installed.

**Lean Windows** (**Recommended: without the extras**) leaves out Xbox, news, Teams, Copilot, ads and suggested apps. Store, Edge and the everyday apps stay. You can set the default in **Preferences**.

## Easy Install (unattended)

For Windows, Ubuntu, Fedora and Debian, the wizard asks **Yes: install it with no questions** or **No: I will answer the installer myself**. If you say yes, you give:

- **User name** and **Password**
- **Product key** (optional, Windows)
- **Language and region** and **Time zone**
- **Guest tools**: **Recommended: install them** or **Without them** (Windows)

The machine then installs itself. A card on the machine's page shows progress and says when it is done. Linux Easy Install needs a password. The command line has the same feature: see [[Command Line vmq]].

If you did not set it up in the wizard, the machine's page offers **Set up Easy Install…**, **Power on and install**, **I will install it myself** and **Use my own disc image…**.

If a product key, edition, name or password turns out wrong after the installation has started, press **Change answers…** on that card. The pages open with what you entered; nothing changes until the last page, where the machine is turned off, what Setup has installed so far is erased, and the installation starts again.

Easy Install answers installer discs. A live disc that starts a desktop (Fedora Workstation Live, Bazzite) is installed from that desktop by hand, and Easy Install is not offered for it.

## Bazzite

A Bazzite disc is recognized by its label or file name. Bazzite runs on UEFI firmware only, so UEFI is set and choosing BIOS shows a warning; the machine gets a 120 GB disk (50 GB is Bazzite's minimum) and at least 8 GB of memory. Use the live disc from bazzite.gg and install from its desktop.

## Windows 7

A Windows 7 disc installs itself too. The wizard chooses the edition the disc was made for (a Windows 7 Ultimate disc also holds the Home and Professional editions) and, when you enter no product key, installs with the disc's own setup key; Windows then asks for your license in the usual 30 days. A key you enter must be for the edition chosen.

The machine gets **BIOS** firmware, a SATA disk and an Intel network adapter, because Windows 7 has its own drivers for those. The guest tools are made for Windows 10 and newer and are left out, so copy and paste with this computer and a screen that follows the window's size are not available in Windows 7.

## Firmware

The **Hardware** page marks one firmware as **(recommended)** and says why: UEFI for current systems, BIOS for Windows 7 and older and for a 32-bit Windows disc, UEFI with Secure Boot and a TPM for Windows 11. You can choose the other one; when the system is known not to start on it, a warning says what goes wrong. A machine's **Settings → Firmware and TPM** shows the same advice.

## Ready-made Linux

Pick an image (Ubuntu 26.04 or 24.04 LTS, Debian 13 or 12, the newest Fedora Cloud, Alpine, or Arch Linux). It comes from the
distribution's own server, is checked against the checksum the distribution publishes, and is kept, so the next machine
from it takes seconds. The machine gets its own copy of the disk, grown to the size you choose.

There is no installer: the account page asks only for a user name and, optionally, a password. Your public keys in
`~/.ssh` sign you in over SSH; with no key there, the password is required. Without a password, the machine's own
screen signs you in by itself (only you see it, on this computer); with one, the screen asks for it. On first start the machine installs the
guest tools, so its address, clean shutdown and the SSH command on its page work straight away.

From a terminal: `vmq cloud-images` lists the images; `vmq create NAME --cloud ubuntu-26.04 [--user NAME]
[--password-file FILE|-] [--ssh-key FILE.pub] [--disk-gib N]` makes one.

## From a template

Choose **From a template**, pick the **Template**, then the **Kind of copy**:

- **Linked (recommended)**: ready in seconds, almost no space. The new machine shares the template's disks, kept read-only, and keeps its own changes.
- **Full**: its own copy of everything. Choose it for a machine that will live long or move to another computer.

See [[Snapshots, Suspend and Clones|Snapshots-Suspend-and-Clones]] for how to make a template.

## Name and hardware

Name the machine. It is stored under your library folder (**Keep it somewhere else…** changes that). The **Hardware** page shows the recommended **Memory (GB)**, **Processors** and **Disk (GB)**, plus **UEFI firmware**, **Secure Boot** and **TPM 2.0**. All of it can be changed later in [[Machine Settings]].

On the last page, **Ready to create**, you can power the machine on right away. If you want the same choice every time, set **Power on when created** in Preferences.

## After it is made

Press **Power on**, then **Open screen**. Install the [[Guest Tools]] if you did not choose them in the wizard.

macOS note: the first start shows OpenCore's boot picker, which boots Apple's recovery image. Choose **Reinstall macOS** and pick the empty disk. See [[Troubleshooting]] if it feels slow.
