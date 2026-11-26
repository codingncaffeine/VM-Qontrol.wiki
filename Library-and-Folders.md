# Library and Folders

The library is the list of machines on the left of the window. Each machine is a folder on disk. Machines made with quickemu in a library folder are listed too, and stay usable with quickemu.

## Library folders

Open **Preferences** (Ctrl+,) and look under **LIBRARY**.

- **Add a folder…** lists the machines kept in another folder (a drive, a backup).
- **Make default** sets the folder where new machines are made.
- **Remove** stops listing a folder's machines. Nothing on the disk changes.

The welcome page also has **Add machines from a folder…**. Press F5 (**Look for machines again**) after you change things outside the app.

## Downloaded discs and images

Downloads are kept so the next machine of the same system can be made without downloading again:

- **Windows and Omarchy discs** are in the library folder's hidden `.discs` folder.
- **Systems from the quickget catalog** keep their disc in the folder of the machine made from it.
- **Ready-made Linux images** are in `~/.local/share/vmqontrol/cloud-images`.

**Disks and discs** (on the welcome page, or from the command palette) lists every one of them with its size and the machines that use it. **Show** opens its folder. **Delete…** deletes it after asking.

A disc a machine was made from can also be deleted from that machine's **Settings**: **Delete file…** on the disc. The question says how much space is freed and which machines use the disc. If a machine has not finished installing, the question says so. A machine that uses the disc must be shut down first. The disc comes out of each machine's settings, and the machines and their disks are kept. **Remove** only takes the disc out of the machine and leaves the file.

A machine made from a ready-made Linux image has its own copy of the disk, so deleting the cached image does not affect it.

## Folders (groups)

Folders sort machines into groups such as Windows, Linux or Work. They only organize the list. Nothing moves on disk.

Make one:

- Right-click the list between machines, then **New folder…**
- Or press the **+** button beside the library heading (tooltip: "New folder")
- Or press Ctrl+Shift+N

Type a name (up to 60 characters).

Use them:

- Click a folder heading to fold or unfold it. The app remembers which are folded.
- Drag a machine onto a heading to move it in. Drop it on the library heading to take it out.
- Right-click a machine: **Move to folder…** or **Take out of the folder**.
- Right-click a heading for its menu: power on everything in the folder that is off (without opening screens), shut down everything running in it, **Rename…**, **Move up**, **Move down**, **New folder…**, **Delete folder**. Deleting a folder keeps its machines in the library.

## Favorites

Right-click a machine and choose **Add to favorites** (or **Remove from favorites**). Favorites are listed first, with a star.

## Search

Press Ctrl+F or click the search box ("Search machines") to filter the list by name.

## The machine menu

Right-click a machine for more: **Show in file manager**, **Copy command line**, and the favorite and folder items above. Ctrl+K finds all of these by name; see [[Keyboard Shortcuts]].
