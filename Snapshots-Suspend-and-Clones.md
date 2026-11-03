# Snapshots, Suspend and Clones

## Snapshots

A snapshot keeps this moment so you can come back to it: before an update, before trying something risky. Taken while the machine runs, it keeps the open programs too.

1. Open the machine's **Snapshots** tab (Ctrl+2).
2. Optionally describe the moment ("What is special about this moment (optional)").
3. Type a name and press Enter, or press **Take snapshot**. Ctrl+M jumps to the name box.

The list shows **You are here** for the current state. **Go back to this** returns to a snapshot. **Delete** removes one.

### AutoProtect

In Settings, **AutoProtect** takes snapshots on a timer while the machine runs. You choose **How often** and **How many to keep**; the oldest automatic one is deleted past that number. Your own snapshots are not touched. It is off by default.

## Suspend and resume

**Suspend** (Ctrl+Z) saves everything the machine is doing and turns it off. Starting it again carries on from there, programs and all.

**Pause** (Ctrl+Shift+P) freezes the machine in memory; **Resume** carries on. Closing the app does not stop running machines.

To throw a saved state away, use ⋯ then **Discard suspended state…**. The next start begins afresh, as after a power cut.

## Clones

A machine must be off to be cloned. Use **Clone…** in the ⋯ menu.

| Kind | Result |
|------|--------|
| Linked | Ready in seconds, almost no space. The two machines share the disks as they are now; each keeps its own changes from then on. |
| Full | An independent copy. Needs as much free space as the disks use. |

From a terminal: `vmq clone MACHINE NEW [--linked]`.

## Templates

**Make into a template…** (in ⋯) turns a machine that is off into a template. A template is never started, only cloned. Its page offers **New machine from this template**. **Turn back into a machine** undoes it. You can also pick **From a template** in the New machine wizard.

Linked machines depend on the template's disks, so they stay until neither the template nor any machine made from it is left.

## Moving and exporting

- **Move to…** moves the machine's folder to another folder or drive (the machine must be off).
- **Export** makes a portable copy: **As one file (.tar)…**, **As a folder…**, or **As a quickemu .conf**.

See also [[Importing Machines]].
