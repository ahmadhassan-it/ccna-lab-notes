# Lab 07: Three-Network Office (Domain 1.0 practice)

Topics practised: 1.1 interfaces and cables, 1.3 IPv4, 1.4 IPv6, 1.5 wireless, 1.6 client connectivity, 1.7 DHCP.
Tool: Cisco Packet Tracer. Topic 1.2 (virtualization) cannot be done in Packet Tracer.

## Goal
One router (R1) connects three networks. DHCP comes from one server (Server1) on a third network, so R1 must relay DHCP.

## Topology (text)
```
 Laptop1 ~~~ AP1 ~~~ Laptop2          (Guest Wi-Fi)
               |
               | G0/1
SW1 --Fa0/24-- G0/0 [ R1 ] G0/2 -- Server1
 |  \
PC1  PC2                               (Staff LAN)
```
- Solid line = cable. `~~~` = Wi-Fi.

## Addressing (from the block 192.168.80.0/24)
| Network | Needs | Network address | Mask | Gateway (R1) | Usable range | Broadcast |
|---|---|---|---|---|---|---|
| Staff LAN | 100 hosts | 192.168.80.0 | /25 (255.255.255.128) | 192.168.80.1 | .1 to .126 | 192.168.80.127 |
| Guest Wi-Fi | 50 hosts | 192.168.80.128 | /26 (255.255.255.192) | 192.168.80.129 | .129 to .190 | 192.168.80.191 |
| Server LAN | 20 hosts | 192.168.80.192 | /27 (255.255.255.224) | 192.168.80.193 | .193 to .222 | 192.168.80.223 |

- Server1 IPv4 address: 192.168.80.200 (this is the address R1 uses as its DHCP helper).
- Method: biggest network first, no gaps (VLSM).

## IPv6 (2001:db8:80::/48)
| Network | Prefix | R1 address |
|---|---|---|
| Staff LAN | 2001:db8:80:1::/64 | 2001:db8:80:1::1 (manual) |
| Server LAN | 2001:db8:80:3::/64 | made by EUI-64 (see screenshot 02) |
| Guest Wi-Fi | no IPv6 | none |

## Interface settings (topic 1.1)
- R1 G0/0 and SW1 Fa0/24 are set by hand to `speed 100` and `duplex full` on BOTH sides. Both sides must match.
- Each R1 interface has a description: STAFF, GUEST, SERVERS.
- Packet Tracer does not have `show interfaces description`. Use `show running-config` or `show ip interface brief`.

## DHCP (topic 1.7)
- Server1 runs the DHCP service with a Staff pool and a Guest pool.
- R1 has `ip helper-address 192.168.80.200` on G0/0 (Staff) and G0/1 (Guest).
- G0/2 has no helper, because Server1 is already on that network.
- Why: a DHCP request is a broadcast. A router does not forward broadcasts. The helper turns it into a unicast to the server.
- Pool names, gateways and DNS values: TO FILL from screenshot 06.

## Wireless (topic 1.5)
- AP1 settings (SSID, channel, security): TO FILL from my own lab. Do not put the passphrase in this file.

## DNS (topic 1.6)
- Server1 has an A record for www.ccnalab.com. PC1 and Laptop1 can ping it by name.

## What went wrong: the real fault I found
**Symptom**
- Staff PCs did not get an address from DHCP.
- PC1 with a static IP could not ping its gateway.
- The Guest network worked fully.

**How I found it (bottom to top)**
1. Cables and lights: fine.
2. `show ip interface brief` on R1: all interfaces up/up.
3. Looked at the IP column: G0/0 was `192.180.80.1`. It should be `192.168.80.1`. I typed 180 instead of 168.

**Why it broke both things**
- PC1's gateway was 192.168.80.1, but R1 did not own that address. So no ping.
- R1 puts its own G0/0 address in the relayed DHCP request. Server1 had no pool for 192.180.x.x, so it sent no offer.

**Fix**
```
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.80.1 255.255.255.128
```

**Lesson**
- `up/up` only means the port is on. It does not mean the address is right.
- When DHCP fails, check the bottom first. DHCP is the last step, not the first.
- If a static IP also fails, the fault is below DHCP.

## Differences from the lab plan
- Server1 is 192.168.80.200, not the last usable address (.222). It is still a valid address in the Server LAN.
- The DNS name is www.ccnalab.com, not files.office.lab.

## Must memorize
- /25 = 255.255.255.128 = 126 hosts. /26 = 255.255.255.192 = 62 hosts. /27 = 255.255.255.224 = 30 hosts.
- DHCP steps: Discover, Offer, Request, Acknowledge (DORA).
- DHCP ports: server UDP 67, client UDP 68.
- Relay command: `ip helper-address <server IP>` on the interface facing the clients.
- Check commands: `show ip interface brief`, `show ipv6 interface brief`, `show interfaces status`, `show running-config`.
- Troubleshooting order: cable, interface up/up, IP/mask/gateway, ping gateway, then DHCP/DNS.
- Speed and duplex must match on both ends of a link.

## Files in this folder
- `configs/r1-config.txt` and `configs/sw1-config.txt`: real configs from my lab (no passwords).
- `screenshots/`: proof screenshots 01 to 10.
- Packet Tracer file: add after the final check.

Note: check important commands in Cisco documents or Jeremy's videos. These notes can have mistakes.
