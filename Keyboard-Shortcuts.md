# Keyboard Shortcuts

Press Ctrl+? (or Ctrl+/) in the app to see this list. Shortcuts wait while a dialog is open. In a text box, Enter, Delete and Ctrl+Z keep their usual meaning.

The choices follow the desktop's own keys and VMware Workstation's machine keys (Ctrl+B power on, Ctrl+E shut down), which people moving over already know.

## The app

| Keys | Action |
|------|--------|
| Ctrl+N | New machine |
| Ctrl+Shift+N | New folder |
| Ctrl+O | Import a machine |
| Ctrl+, | Preferences |
| Ctrl+F | Search machines |
| Ctrl+K | All commands |
| F5 | Look for machines again |
| F1 | Help: getting started |
| Ctrl+? or Ctrl+/ | Keyboard shortcuts |
| F11 | Full screen |
| Ctrl+Q | Quit (running machines keep running) |

## The selected machine

| Keys | Action |
|------|--------|
| Ctrl+B | Power on |
| Ctrl+Shift+B | Power on in the background |
| Enter | Power on, or open the screen of a running machine |
| Ctrl+E | Shut down |
| Ctrl+Shift+P | Pause or resume |
| Ctrl+Z | Suspend (save its state and turn off) |
| Ctrl+R | Reset (asks first) |
| Ctrl+Shift+E | Power off (asks first) |
| Ctrl+Alt+Insert | Send Ctrl+Alt+Del |
| Ctrl+D | Settings |
| Ctrl+U | USB devices |
| Ctrl+M | Take a snapshot (type its name, then Enter) |
| Ctrl+Shift+S | Save a screenshot |
| Delete | Delete the machine (asks first) |

## Moving around

| Keys | Action |
|------|--------|
| Alt+↓ | Next machine |
| Alt+↑ | Previous machine |
| Ctrl+1 | Summary |
| Ctrl+2 | Snapshots |
| Ctrl+3 | Performance |
| Ctrl+4 | Console |
| Ctrl+5 | Log |
| Ctrl+PgDn | Next tab |
| Ctrl+PgUp | Previous tab |
| Ctrl+S | Save (in a machine's Settings) |

Some of these only work when they make sense: for example Ctrl+E needs a running machine, and Delete needs a machine that is off.

## Command palette (Ctrl+K)

Ctrl+K opens a box: "Type a command or a machine name". It finds every action by name, shows the keys beside each, and lists the machines ("Go to <name>"). Enter runs the choice, the arrow keys move, and Esc closes it.

It offers app commands (New machine, Preferences, Import a machine, Refresh the library, Show the host check, Virtual networks, New folder, Keyboard shortcuts), folder commands (fold or open a folder, power on everything in it), and, for the selected machine, power and settings commands, **Power on to firmware setup**, **Clone**, **Make into a template**, **Add to favorites**, **Copy command line**, and the tab switchers.

## In the viewer window

The viewer holds your mouse and keyboard while the system inside cannot use the tablet pointer yet (firmware, boot pickers, installers). Press Ctrl+Alt to give them back to this computer. Once the system has loaded its mouse driver, the mouse moves freely in and out. Leave full screen with the viewer's own key (Shift+F11 for virt-viewer; the Settings page says so).

The ⋯ menu's **Send a key combination** sends keys this computer keeps for itself, such as Ctrl+Alt+F1 to switch consoles or Print Screen.
