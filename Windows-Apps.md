# Windows Apps as Windows

Open a Windows program as its own window on your Linux desktop, with no Windows desktop around it. Each program can also get its own entry in your app menu, so Paint or Word opens like any other app.

## What it needs
- **Windows 10 or 11 Pro, Enterprise or Education.** Home editions have no Remote Desktop server, so they can't do this. VM Qontrol tells you when an edition can't.
- **The guest tools** inside Windows (see [[Guest Tools]]). Machines made with Easy Install already have them.
- **FreeRDP 3**, which draws each Windows program as a window here. VM Qontrol's packages (AUR, .deb, Alpine) bring it with them. A build or tarball run as is shows an **Install FreeRDP** button on the tab, which asks for your password once.

## Turn it on
Open the machine's page, then the **Windows apps** tab, then **Turn on Windows apps**. VM Qontrol powers the machine on if it's off, turns Remote Desktop on inside Windows, and reads Windows' Start menu with each program's icon. Nothing has to be typed inside Windows.

## Open a program
Press **Open** on any program. The first time, VM Qontrol asks for the Windows account's password and keeps it in your desktop's keyring (GNOME Keyring or KDE Wallet), never in its own files. A machine made with Easy Install already knows its password.

Tick **In app menu** to give the program its own entry in your app menu. That entry powers the machine on when needed and opens the program straight away.

From the command line:
```
vmq apps "My Windows" on              # set Windows up (Remote Desktop on)
vmq apps "My Windows" list            # Windows' Start menu, with ids
vmq apps "My Windows" open Paint      # open a program as a window here
vmq apps "My Windows" off             # Remote Desktop off again
```

## Good to know
- **Windows' own screen goes to its sign-in page** while programs are open. Windows Pro has one session, and the programs are using it. Signing in on its screen brings the programs back into the Windows desktop. Opening a program here again brings them back here.
- **All of one machine's programs share one connection.** A second program opens at once, without signing in again.
- **Store apps work too** (Paint, Terminal, Photos), as do ordinary programs.
- **It stays on this computer.** The connection goes through a private socket in VM Qontrol's own folder, not a network port. Windows' certificate is checked against the one Windows itself reported.
- **Turn off** on the tab turns Remote Desktop off again, removes the programs from your app menu and forgets the kept password.

## If something goes wrong
- *"is a Home edition"*: Windows Home can't share its programs. Upgrade to Pro, or use the machine's screen as usual.
- *"Windows' guest agent did not answer"*: install the guest tools (Settings → Guest tools), then power on again.
- *"Nobody is signed in to Windows"*: sign in on the machine's screen once, then **Refresh the list**.
- *"Windows refused the password"*: type the password the account uses to sign in to Windows. An account that signs in with a PIN only needs its full password here.
- The connection's log is in the machine's **Log** tab, or `windows-apps.log` in its runtime folder.
