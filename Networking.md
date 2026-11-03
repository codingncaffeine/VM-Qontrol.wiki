# Networking

Set the connection in the machine's Settings, **Network**. It applies at the next power on.

## Connection types

| Choice | What it does |
|--------|--------------|
| NAT: share this computer's connection (recommended) | The machine reaches the internet through this computer and is invisible to your network. |
| NAT without internet: this computer only | The machine and this computer can talk; nothing else. |
| Bridged: a device on your own network | The machine appears on your network like another computer. |
| Private network between machines (a LAN segment) | Machines with the same segment name see each other and nothing else. |
| No network | None. |

Other options: **Adapter** (the card the system sees), **MAC address** (leave empty unless your network hands out addresses by MAC) and **Cable connected at power on**.

## Reaching the machine (NAT)

- **SSH port**: a port on this computer that reaches the machine's SSH port (22). `0` picks the first free port from 22220. With it set, the machine's page offers **Open in terminal**.
- **Port forwards**: **Add a port forward** maps a port on this computer to a port in the machine, for example 8080 to a web server on 80.

The `vmq status` command shows the SSH port and, once the [[Guest Tools]] are in, the guest's addresses.

## Private segments and the virtual network editor

Open **Virtual networks** (the welcome page's **Open** button, or Ctrl+K and "Virtual networks"). There you can:

- See **PRIVATE SEGMENTS** and the addresses machines were given. Add a new segment with its name, and optionally a **Subnet**. Empty means the subnet its name gives, the same on every computer.
- Turn **Hand out addresses** off for a segment whose machines are set up by hand, or that runs its own DHCP server.
- See the **NAT** network inside machines and change its subnet. Each machine has its own; change it only when a network the guest must reach uses the same addresses (for example an office VPN on 10.0.2.x).
- See **BRIDGES ON THIS COMPUTER**.

Changes apply at each machine's next power on. In a machine's Settings, **Virtual networks…** opens the same editor.

## Bridges

Bridging needs a one-time setup. QEMU's bridge helper must be installed, set up with the setuid bit, and your bridge (for example `br0`) must be allowed in `/etc/qemu/bridge.conf`, for example `allow br0`. `vmq doctor` shows the exact commands for your computer. Enter the bridge's name in the **Bridge** box.

## Cable switch

Pull the machine's network cable while it runs: ⋯ then **Disconnect the network cable**, and **Connect the network cable** to plug it back. The guest sees its network go away. From a terminal: `vmq cable MACHINE on|off`.

## Traffic capture

⋯ then **Capture network traffic** writes every packet the machine sends and receives to a `.pcap` file in its folder, for Wireshark. Stop from the mark beside its state. From a terminal: `vmq capture MACHINE FILE.pcap`, then `vmq capture MACHINE --stop`.

The **NETWORK** card on the Performance tab shows traffic In and Out. It is reported by the guest tools.
