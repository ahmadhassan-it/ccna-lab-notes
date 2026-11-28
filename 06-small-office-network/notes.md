# Lab 06: Small Office Network

**Tool:** Cisco Packet Tracer
**Author:** Ahmad Hassan
**Topics:** VLANs, trunking, Router-on-a-Stick, DHCP, static and default routing, SSH

> These notes are written for revision. Every command has a short reason, so I can learn from this page later.
> All passwords in this lab are lab-only. Passwords are removed from the config files.

---

## 1. Goal

Build a small office network where:

1. Office PCs are split into 3 VLANs (Staff, Sales, Guests).
2. PCs get their IP address automatically (DHCP).
3. PCs in different VLANs can talk to each other (through the router).
4. PCs can reach a "server on the internet" behind a second router (ISP).
5. Devices are managed with **SSH only** (no Telnet).

---

## 2. Topology

![Topology](topology.png)

| Device | Model | Job |
|---|---|---|
| SW1, SW2 | Cisco 2960 switch | Connect PCs, carry VLANs |
| R1 | Cisco 2911 router | Office router: gateways, DHCP, default route, SSH |
| R2 | Cisco 2911 router | "ISP" router: return route, SSH |
| PC1 to PC4 | PC | Office users |
| Server | Server | Pretend internet server |

### Cables and ports

| From | Port | To | Port | Cable |
|---|---|---|---|---|
| PC1 | Fa0 | SW1 | Fa0/1 | Straight-through |
| PC2 | Fa0 | SW1 | Fa0/2 | Straight-through |
| PC3 | Fa0 | SW2 | Fa0/1 | Straight-through |
| PC4 | Fa0 | SW2 | Fa0/2 | Straight-through |
| SW1 | Gi0/1 | SW2 | Gi0/1 | Crossover |
| SW1 | Gi0/2 | R1 | Gi0/0 | Straight-through |
| R1 | Gi0/1 | R2 | Gi0/0 | Crossover |
| R2 | Gi0/1 | Server | Fa0 | Crossover |

**Cable rule:** same type of device = crossover (switch to switch, router to router, router to PC/server). Different type = straight-through (switch to PC, switch to router).

### Which PC is in which VLAN

| PC | Switch port | VLAN |
|---|---|---|
| PC1 | SW1 Fa0/1 | 15 Staff |
| PC2 | SW1 Fa0/2 | 25 Sales |
| PC3 | SW2 Fa0/1 | 15 Staff |
| PC4 | SW2 Fa0/2 | 35 Guests |

---

## 3. IP plan

| Network | Subnet | Mask | Gateway | Usable range | DHCP starts at |
|---|---|---|---|---|---|
| VLAN 15 Staff | 192.168.10.0/26 | 255.255.255.192 | 192.168.10.1 | .1 to .62 | .11 |
| VLAN 25 Sales | 192.168.10.64/26 | 255.255.255.192 | 192.168.10.65 | .65 to .126 | .75 |
| VLAN 35 Guests | 192.168.10.128/26 | 255.255.255.192 | 192.168.10.129 | .129 to .190 | .139 |
| Spare | 192.168.10.192/26 | 255.255.255.192 | not used | .193 to .254 | not used |
| R1 to R2 link | 192.168.20.0/30 | 255.255.255.252 | R1 .1, R2 .2 | .1 and .2 | not used |
| Server network | 192.168.30.0/24 | 255.255.255.0 | R2 192.168.30.1 | .1 to .254 | not used |

| Device | Address |
|---|---|
| SW1 (management) | 192.168.10.2 |
| SW2 (management) | 192.168.10.3 |
| Server | 192.168.30.10 |

### Why these sizes

- **/26 for each VLAN.** One /24 split into 4 equal parts: 64 addresses each (62 usable). Plenty for a small office, and one part is left spare.
- **/30 for the router link.** A link between two routers needs only 2 addresses. A /30 has exactly 2 usable ones, so nothing is wasted.
- **/24 for the server network.** The server needs only 2 addresses (server + gateway), so a /30 would also work. I picked /24 because it is easy to read and leaves room to add more servers. On real public addresses I would pick a smaller size.

### Subnetting reminder

| Prefix | Mask | Addresses | Usable hosts | Block size |
|---|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 | 256 |
| /26 | 255.255.255.192 | 64 | 62 | 64 |
| /30 | 255.255.255.252 | 4 | 2 | 4 |

Usable hosts = addresses minus 2 (one for the network address, one for the broadcast address).
For /26, the networks start at .0, .64, .128, .192.

### Why private addresses

All addresses here are private (RFC 1918). They are free, and any office can reuse them because they are not routed on the internet.

| Range | Mask | Used for |
|---|---|---|
| 10.0.0.0 | /8 | Big networks |
| 172.16.0.0 to 172.31.255.255 | /12 | Medium networks |
| 192.168.0.0 | /16 | Home and small office |

To reach the internet, a router uses NAT to change the private address to a public one (not part of this lab).

---

## 4. Concepts I learned (revision notes)

### 4.1 CLI modes (where am I?)

| Prompt | Mode | What I can do |
|---|---|---|
| `Switch>` | User mode | Look at very little |
| `Switch#` | Privileged mode | See everything (`show` commands) |
| `Switch(config)#` | Global config | Change settings of the whole device |
| `Switch(config-if)#` | Interface config | Settings of one port |
| `Switch(config-vlan)#` | VLAN config | Settings of one VLAN |
| `Switch(config-line)#` | Line config | Settings of a login line (console, SSH) |

- `exit` goes back **one** level.
- `end` goes back to `#` from **any** level.
- `show` commands work only in `#`. From config mode, use `do show ...`.
- `write memory` (or `copy running-config startup-config`) saves the config. Without it, the config is lost after a restart.

### 4.2 Small helper commands

| Command | Why |
|---|---|
| `hostname R1` | Gives the device a name. Also needed for SSH keys. |
| `no ip domain-lookup` | Stops the device from searching the network for a mistyped command, which freezes the screen for a minute. |
| `line console 0` | Opens the settings of the console line (the direct cable login). |
| `logging synchronous` | Stops system messages from cutting into the command I am typing. |

### 4.3 VLANs

- A VLAN splits one physical switch into separate networks. PCs in different VLANs cannot talk without a router.
- Each VLAN gets its own subnet.
- **Access port:** carries **one** VLAN, for a PC. Frames have no tag.
- **Trunk port:** carries **many** VLANs between switches or to a router. Each frame gets a VLAN tag (802.1Q) so the other side knows its VLAN.
- `switchport nonegotiate` turns off DTP, so the port does not try to negotiate its mode. Safer.
- `switchport trunk allowed vlan 15,25,35` limits the trunk to the VLANs I use. By default a trunk carries all 4094 VLANs, which wastes bandwidth and opens attack paths.
- VLANs are **not** copied between switches here (no VTP), so I created all 3 VLANs on both switches.
- The 2960 supports only 802.1Q, so I did **not** type `switchport trunk encapsulation dot1q`.

### 4.4 Router-on-a-Stick (inter-VLAN routing)

- R1 has only **one** cable to SW1 (Gi0/0), but it must be the gateway for 3 VLANs.
- Solution: split the port into **subinterfaces**, one per VLAN.
- Each subinterface has `encapsulation dot1Q <vlan>` and the gateway IP of that VLAN.
- The physical port has **no IP**. It only needs `no shutdown`. If it stays shut, all subinterfaces stay down.
- Order matters: `encapsulation dot1Q` **before** `ip address`.
- Traffic between VLANs goes up to R1 and back down on the same cable, like a stick.

### 4.5 DHCP

DHCP gives IP address, mask, gateway and DNS to PCs automatically.

DORA (4 steps):

1. **D**iscover: PC asks, "Is there a DHCP server?"
2. **O**ffer: server says, "You can have 192.168.10.11."
3. **R**equest: PC says, "Yes, I want it."
4. **A**cknowledge: server says, "It is yours."

R1 is the DHCP server. It picks the right pool by the subinterface the request arrived on, so no relay is needed.

| Command | Meaning |
|---|---|
| `ip dhcp excluded-address 192.168.10.1 192.168.10.10` | Never give out .1 to .10. (.1 is the gateway. The rest are kept for printers and switches.) |
| `ip dhcp pool STAFF` | Create a pool. |
| `network 192.168.10.0 255.255.255.192` | Addresses this pool gives out. |
| `default-router 192.168.10.1` | Gateway sent to the PC. |
| `dns-server 192.168.30.10` | DNS server sent to the PC. |

- Type the **exclusions first**, before the pools.
- If a PC shows `169.254.x.x`, DHCP failed.

### 4.6 Routing

A router only knows its **directly connected** networks. It must learn the rest.

| Route type | Where | Meaning |
|---|---|---|
| Connected (`C`) | Automatic | Networks on the router's own ports. |
| Local (`L`) | Automatic | The router's own address on that port. |
| Static (`S`) | I type it | A route I enter by hand. |
| Default (`S*`, 0.0.0.0/0) | R1 | "For any network I do not know, send to R2." |

- **Default route on R1:** `ip route 0.0.0.0 0.0.0.0 192.168.20.2`
- **Return route on R2:** `ip route 192.168.10.0 255.255.255.0 192.168.20.1`
- A ping needs a round trip. If R2 has no route back to the office, the reply is dropped and the ping times out. This is the most common mistake.
- `192.168.10.0/24` is a **summary route**: one line covers all 3 VLANs (and the spare subnet).
- A port that is `administratively down` has no connected route in the routing table.

### 4.7 SSH and device security

| Item | Telnet | SSH |
|---|---|---|
| Traffic | Plain text | Encrypted |
| Use | Never | Always |

SSH needs 4 things:

1. A hostname.
2. A domain name (`ip domain-name lab.local`).
3. An RSA key (`crypto key generate rsa`, 1024 bits). SSH version 2 needs at least 768 bits.
4. A local user (`username admin secret ...`).

Then on the login lines:

```
line vty 0 4
 login local
 transport input ssh
```

- **VTY lines** are the "doors" for remote logins. `0 4` = 5 sessions at once. Switches have `0 15`.
- `login local` = check the username and password stored on the device.
- `transport input ssh` = only SSH is allowed. Telnet connects but is closed at once, with no login prompt.
- `enable secret` is stored as a hash. `service password-encryption` scrambles the other passwords. `secret` is always stronger.
- A device refuses `enable` over SSH if no enable password exists (`% No password set`).
- Switches have no IP on their ports. They get a management address on a VLAN interface (SVI), plus `ip default-gateway` to reach other networks.
- `banner motd #...#` shows a warning at login.

---

## 5. Configuration walkthrough

The full config files are in the `configs/` folder.

### Step 1: Basic setup (all devices)

```
hostname <name>
no ip domain-lookup
line console 0
 logging synchronous
```

### Step 2: VLANs, access ports and trunks (SW1, SW2)

```
vlan 15
 name Staff
vlan 25
 name Sales
vlan 35
 name Guests
interface fa0/1
 switchport mode access
 switchport access vlan 15
interface gi0/1
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 15,25,35
```

- SW1: Fa0/1 in VLAN 15, Fa0/2 in VLAN 25, trunks on Gi0/1 (to SW2) and Gi0/2 (to R1).
- SW2: Fa0/1 in VLAN 15, Fa0/2 in VLAN 35, trunk on Gi0/1.

### Step 3: Router-on-a-Stick (R1)

```
interface gi0/0
 no shutdown
interface gi0/0.15
 encapsulation dot1Q 15
 ip address 192.168.10.1 255.255.255.192
interface gi0/0.25
 encapsulation dot1Q 25
 ip address 192.168.10.65 255.255.255.192
interface gi0/0.35
 encapsulation dot1Q 35
 ip address 192.168.10.129 255.255.255.192
```

### Step 4: DHCP (R1)

```
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.10.65 192.168.10.74
ip dhcp excluded-address 192.168.10.129 192.168.10.138
ip dhcp pool STAFF
 network 192.168.10.0 255.255.255.192
 default-router 192.168.10.1
 dns-server 192.168.30.10
```

(SALES and GUESTS pools are built the same way.)

### Step 5: Routers and routes

R1:

```
interface gi0/1
 ip address 192.168.20.1 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 192.168.20.2
```

R2:

```
interface gi0/0
 ip address 192.168.20.2 255.255.255.252
 no shutdown
interface gi0/1
 ip address 192.168.30.1 255.255.255.0
 no shutdown
ip route 192.168.10.0 255.255.255.0 192.168.20.1
```

Server: IP 192.168.30.10, mask 255.255.255.0, gateway 192.168.30.1.

### Step 6: SSH and basic security (all 4 devices)

```
enable secret <lab password>
service password-encryption
banner motd #Authorized access only#
ip domain-name lab.local
crypto key generate rsa
```

(When asked for the modulus, type 1024.)

```
ip ssh version 2
username admin secret <lab password>
line vty 0 4
 login local
 transport input ssh
```

Switches only:

```
interface vlan 15
 ip address 192.168.10.2 255.255.255.192
 no shutdown
ip default-gateway 192.168.10.1
```

(SW2 uses 192.168.10.3.)

---

## 6. Verification commands

| Command | Where | What I check |
|---|---|---|
| `show vlan brief` | Switches | VLANs exist with the right names, ports in the right VLAN |
| `show interfaces trunk` | Switches | Trunk is on, VLANs 15,25,35 allowed |
| `show ip interface brief` | Routers and switches | Ports are up/up, IPs are correct |
| `show ip route` | Routers | `C`, `L`, `S` and `S*` routes |
| `show ip dhcp binding` | R1 | Which IP each PC received |
| `show ip dhcp pool` | R1 | Pool size and leased count |
| `ipconfig` | PC | IP, mask, gateway |
| `ping` | PC | Connectivity |
| `tracert` | PC | Path through the routers |
| `show ip ssh` | Any device | `SSH Enabled - version 2.0` |
| `ssh -l admin <ip>` | PC | Remote login works |

---

## 7. Test results

### Switches

![SW1 VLANs](screenshots/01-sw1-vlan-brief.png)
SW1: VLANs 15, 25, 35 exist. Fa0/1 is in VLAN 15 and Fa0/2 is in VLAN 25.

![SW2 VLANs](screenshots/02-sw2-vlan-brief.png)
SW2: same VLANs. Fa0/1 is in VLAN 15 and Fa0/2 is in VLAN 35.

![SW1 trunks](screenshots/03-sw1-trunks.png)
SW1: Gi0/1 (to SW2) and Gi0/2 (to R1) are trunking VLANs 15, 25, 35.

![SW2 trunk](screenshots/04-sw2-trunk.png)
SW2: Gi0/1 is trunking VLANs 15, 25, 35.

### Routers

![R1 interfaces](screenshots/05-r1-interfaces.png)
R1: the 3 subinterfaces and Gi0/1 are up with the correct IPs.

![R1 routes](screenshots/06-r1-routing-table.png)
R1: connected and local routes for the 3 VLANs, and the default route to R2.

![R2 interfaces](screenshots/07-r2-interfaces.png)
R2: Gi0/0 is 192.168.20.2 and Gi0/1 is 192.168.30.1, both up.

![R2 routes](screenshots/08-r2-routing-table.png)
R2: connected routes, and the return route to 192.168.10.0/24 via R1.

### DHCP

![DHCP config](screenshots/09-r1-dhcp-config.png)
R1: excluded addresses and the 3 pools.

![DHCP binding](screenshots/10-r1-dhcp-binding.png)
R1: the 4 addresses given to the PCs.

### PCs

![PC1](screenshots/11-pc1-ipconfig.png)
PC1 (Staff): 192.168.10.11, gateway 192.168.10.1.

![PC2](screenshots/12-pc2-ipconfig.png)
PC2 (Sales): 192.168.10.75, gateway 192.168.10.65.

![PC3](screenshots/13-pc3-ipconfig.png)
PC3 (Staff): 192.168.10.12, gateway 192.168.10.1.

![PC4](screenshots/14-pc4-ipconfig.png)
PC4 (Guests): 192.168.10.139, gateway 192.168.10.129.

### Connectivity

![Ping same VLAN](screenshots/15-ping-same-vlan.png)
PC1 to PC3: same VLAN, different switch. Works.

![Ping across VLANs](screenshots/16-ping-inter-vlan.png)
PC1 to PC2: different VLANs through R1. Works (the first ping can time out while ARP learns the address).

![Ping server](screenshots/17-ping-server.png)
PC1 to the Server: works through R1 and R2.

![Traceroute](screenshots/18-tracert-server.png)
PC1 to the Server takes 3 hops: R1 (192.168.10.1), R2 (192.168.20.2), then the Server.

### SSH and security

![SSH routers](screenshots/19-ssh-routers.png)
SSH login to R1 and R2, then `enable` works.

![SSH switches](screenshots/20-ssh-switches.png)
SSH login to SW1 and SW2, then `enable` works.

![Telnet blocked](screenshots/21-telnet-blocked.png)
Telnet connects but is closed at once, with no login prompt. Only SSH works.

![SSH status](screenshots/22-r1-ssh-status.png)
R1: SSH is enabled, version 2.0.

---

## 8. Problems I faced and how I fixed them

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | The 3 subinterfaces on R1 were down and there were no routes | Physical port Gi0/0 was `administratively down`. Subinterfaces stay down when the physical port is down. | `interface gi0/0` then `no shutdown` |
| 2 | PC2 got an IP but its gateway was `0.0.0.0` | The SALES pool had no `default-router` line | Added `default-router 192.168.10.65`, then `ipconfig /renew` on PC2 |
| 3 | `192.168.30.0/24` was missing on R2, and the Server was not reachable | R2 Gi0/1 was shut down, and the return route to the office was missing | `no shutdown` on Gi0/1 and `ip route 192.168.10.0 255.255.255.0 192.168.20.1` |
| 4 | `crypto key generate rsa modulus 1024` gave `Invalid input` | This Packet Tracer version does not accept `modulus` on one line | Typed `crypto key generate rsa`, then answered `1024` when asked |
| 5 | SSH to the switches connected, then closed at once | The RSA key was never created (`show ip ssh` said `SSH Disabled`) | Created the key, then `ip ssh version 2` |
| 6 | `% No password set` after `enable` over SSH | No `enable secret` on the switch | Added `enable secret` |
| 7 | `show running-config \| include ...` gave `Invalid input` | I typed it in config mode | Used `do show ...`, or `end` first |
| 8 | `show interfaces trunk` did not work | I typed it on a router. It works only on switches. | Ran it on SW1 |
| 9 | Telnet showed `Open` and then `closed by foreign host` | Not an error. `transport input ssh` blocks Telnet logins. | Documented as expected |

**Lesson:** when something fails, check the basics in order: port up? IP correct? route there? key and login settings correct?

---

## 9. Interview questions (quick revision)

1. **What is the difference between an access port and a trunk port?**
   An access port carries one VLAN with no tag, for a PC. A trunk carries many VLANs between switches or to a router, with 802.1Q tags.

2. **What is Router-on-a-Stick?**
   One physical router port is split into subinterfaces, one per VLAN. Each has `encapsulation dot1Q` and the gateway IP of its VLAN. It routes traffic between VLANs over a single cable.

3. **Why does the physical interface have no IP address?**
   The IP lives on each subinterface. The physical port only needs `no shutdown`.

4. **What is DORA?**
   Discover, Offer, Request, Acknowledge. It is how a PC gets an address from a DHCP server.

5. **Why do we exclude addresses from a DHCP pool?**
   To keep addresses (gateway, switches, printers) from being given to normal PCs.

6. **What is a default route?**
   `0.0.0.0/0`. It matches any network the router does not know and sends it to the next hop.

7. **Why did the ping fail when R2 had no return route?**
   The request reached the Server, but R2 did not know how to send the reply back to 192.168.10.0/24, so it was dropped.

8. **Why SSH instead of Telnet?**
   Telnet sends everything, including passwords, in plain text. SSH is encrypted.

9. **What does SSH need to work?**
   A hostname, a domain name, an RSA key (at least 768 bits for version 2), and a local user, plus `login local` and `transport input ssh` on the VTY lines.

10. **What is the difference between `enable secret` and `service password-encryption`?**
    `enable secret` stores a hash, which is stronger. `service password-encryption` only scrambles the other plain-text passwords.

11. **Name the three private IP ranges.**
    10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16.

12. **Why does a switch need `ip default-gateway`?**
    A switch does not route. The gateway tells it where to send traffic for other networks, for example when I SSH from another VLAN.

---

## 10. Possible improvements

- Put the switch management addresses in a **separate management VLAN** instead of the Staff VLAN.
- In production use **unique passwords per device**, or central login (**AAA with RADIUS or TACACS+**).
- Use **OSPF** instead of static routes in a bigger network.
- Add **ACLs** to limit what the Guests VLAN can reach.
- Use **NAT** to give the office internet access through one public IP.

---

## 11. Files in this folder

| File or folder | What it is |
|---|---|
| `notes.md` | This page |
| `topology.png` | Picture of the network |
| `configs/` | Cleaned configs for R1, R2, SW1, SW2 (passwords removed) |
| `screenshots/` | 22 test screenshots, in order |
