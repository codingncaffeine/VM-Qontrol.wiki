# USB and Device Passthrough

## USB devices

Open the machine's **USB devices** (Ctrl+U, or the button on its page). The panel is titled "USB devices for <machine name>".

- While the machine runs, **Connect** hands a device to it at once. The device leaves this computer until you give it back or the machine stops.
- **Always connect** (a checkbox) connects that device at every power on, and whenever it is plugged in while the machine runs.
- **Offer it again when plugged in** brings the question back for a device you told the app not to ask about ("Don't ask about this device").
- The refresh button looks again after you plug something in.

The rules you set are listed in the machine's Settings under **USB**, **ALWAYS CONNECTED**, where you can **Remove** one or add one by its `vendor:product` ID.

The **Controller** setting (USB 3 suits every current system; USB 2 is for older ones) is on the same page.

### The USB helper

Handing devices to a machine needs spice-gtk's USB helper, the same one virt-viewer and GNOME Boxes use. If it is missing, the panel says so and shows **Set up…** to install it once. On Debian and Ubuntu the package is `spice-client-glib-usb-acl-helper`. `vmq doctor` names the right package for your distribution.

## Host drives

Open **Host drives…** from the machine's page. A disk, a partition or a CD/DVD drive of this computer is handed to the machine as a USB drive, which every guest has drivers for.

- Drives are read-only unless you tick **Writable**.
- **Always connect** keeps the drive attached at every power on. If it is not plugged in, it is left out with a note.
- Your password may be asked once, as when GNOME Disks opens a drive.

In Settings, the **Host drives** page lists them under **CONNECTED AT POWER ON** and has **Choose host drives…**.

## Serial ports

Settings, **Serial port**, lists **THIS COMPUTER'S SERIAL PORTS**. A port you switch on becomes the machine's next COM port. If your account has no access, **Give me access…** sets that up. A USB serial adapter can instead be passed whole from USB devices.

## PCI handover

For gaming and GPU workloads, Settings, **Performance**, has **PCI DEVICES** with **Show every device** and **Hand over**. Related options on that page: **Pin processors**, **Huge pages**, and **LOOKING GLASS** shared memory. **Set up for gaming** sets them together and says what this computer still lacks.

Handing a device over changes the host (polkit asks for an administrator's password), so read the page's notes first. Everything on this page is off until you choose it.

See also [[Machine Settings]] and [[Troubleshooting]].
