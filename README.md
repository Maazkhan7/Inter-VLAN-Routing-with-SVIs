<div align="center">

# ⚡ Inter-VLAN Routing with SVIs

### Switch Virtual Interface on a Multilayer Switch: No Router Needed

### Switching Series · Lab 4 · Cisco Packet Tracer

![Cisco](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-Lab-049fd9?style=for-the-badge)
![SVI](https://img.shields.io/badge/SVI-Switch%20Virtual%20Interface-red?style=for-the-badge)
![Layer 3 Switch](https://img.shields.io/badge/Layer%203-Switching-orange?style=for-the-badge)
![ip routing](https://img.shields.io/badge/ip%20routing-Enabled-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Verified-success?style=for-the-badge)

*The router moved inside the switch.*

</div>

---

## 📑 Table of Contents
1. [Overview](#-overview)
2. [Topology](#-topology)
3. [Addressing and Port Tables](#-addressing-and-port-tables)
4. [Three Ways to Route Between VLANs](#-three-ways-to-route-between-vlans)
5. [SVI Theory](#-svi-theory)
6. [Configuration](#-configuration)
7. [Verification: Stage by Stage](#-verification-stage-by-stage)
8. [Before vs After `ip routing`](#-before-vs-after-ip-routing)
9. [Packet Path Walkthrough](#-packet-path-walkthrough)
10. [Test Matrix](#-test-matrix)
11. [Key Takeaways](#-key-takeaways)
12. [Troubleshooting Notes](#-troubleshooting-notes)
13. [Next Labs](#-next-labs-in-the-switching-series)
14. [Author](#-author)

---

## 🎯 Overview

In the previous labs, an **external router** routed between VLANs. A **multilayer (Layer 3) switch** can do that job itself using **SVIs (Switch Virtual Interfaces)**: virtual Layer 3 interfaces, one per VLAN, that act as each VLAN's **default gateway**.

| Item | Detail |
|---|---|
| Device | Cisco 3560-24PS **Multilayer Switch0** (hostname `SW-1`) |
| Router | **None** |
| VLAN 10 | `HR`: 192.168.1.0/24, gateway **Vlan10 = 192.168.1.1** |
| VLAN 20 | `Sale`: 200.100.100.0/24, gateway **Vlan20 = 200.100.100.1** |
| Key command | **`ip routing`** |
| Routing | Connected routes only (no static or dynamic routing) |

---

## 🗺 Topology

![Network topology](images/topology.png)

```
                  ┌─────────────────────────────────────────┐
                  │   Multilayer Switch0 (SW-1)  3560-24PS  │
                  │                                         │
                  │   ┌────────────┐      ┌────────────┐    │
                  │   │ SVI Vlan10 │ ◄──► │ SVI Vlan20 │    │
                  │   │192.168.1.1 │ ip   │200.100.100.1│   │
                  │   └────────────┘routing└────────────┘   │
                  └─┬───────┬───────────────┬───────┬───────┘
                Fa0/1│  Fa0/2│          Fa0/11│  Fa0/12│
                  ┌──┴─┐  ┌──┴─┐        ┌──┴─┐   ┌──┴─┐
                  │PC0 │  │PC1 │        │PC2 │   │PC3 │
                  └────┘  └────┘        └────┘   └────┘
        ┌──── VLAN 10 (HR) ────┐   ┌──── VLAN 20 (Sale) ────┐
        192.168.1.2     .1.3         200.100.100.2     .100.3
```

---

## 📋 Addressing and Port Tables

### IP addressing

| Device | Interface | IP Address | Role |
|---|---|---|---|
| SW-1 | **Vlan10 (SVI)** | 192.168.1.1/24 | **Gateway for VLAN 10** |
| SW-1 | **Vlan20 (SVI)** | 200.100.100.1/24 | **Gateway for VLAN 20** |
| PC0 | NIC | 192.168.1.2/24 | VLAN 10 |
| PC1 | NIC | 192.168.1.3/24 | VLAN 10 |
| PC2 | NIC | 200.100.100.2/24 | VLAN 20 |
| PC3 | NIC | 200.100.100.3/24 | VLAN 20 |

> Each PC's default gateway is its VLAN's SVI: 192.168.1.1 for PC0 and PC1, and 200.100.100.1 for PC2 and PC3.

### Switch ports

| VLAN | Name | Ports | Connected to |
|---|---|---|---|
| 10 | HR | Fa0/1 to Fa0/10 | PC0 and PC1 on Fa0/1 and Fa0/2 |
| 20 | Sale | Fa0/11 to Fa0/20 | PC2 and PC3 on Fa0/11 and Fa0/12 |

---

## 🔀 Three Ways to Route Between VLANs

| | Lab 2: router interface per VLAN | Lab 3: router-on-a-stick | **Lab 4: SVI (this lab)** |
|---|---|---|---|
| Router needed? | ✅ Yes | ✅ Yes | ❌ **No** |
| Cables to the router | One per VLAN | One trunk | **None** |
| Where the gateway lives | Router port | Router subinterface | **Switch SVI** |
| Trunk needed? | No | Yes (802.1Q) | **No** |
| Where routing happens | Router | Router (hairpin on one link) | **Inside the switch** |
| Scalability | ❌ Poor | ⚠️ Medium | ✅ **Best** |
| Typical use | Teaching only | Small offices | **Campus and enterprise** |

> On real multilayer switches, SVI routing is done in **hardware**, which is much faster than a router doing it in software.

---

## 📚 SVI Theory

### What is an SVI?

| Term | Meaning |
|---|---|
| **SVI** | A **virtual Layer 3 interface** tied to a VLAN: `interface vlan <id>` |
| Role | The **default gateway** of that VLAN |
| Needs | An existing VLAN, an IP address, and `ip routing` to route **between** VLANs |
| Comes up when | The VLAN exists and has **at least one active port** in it |

### Two separate pieces

| Piece | What it does | Without it |
|---|---|---|
| **SVI + IP address** | Gives each VLAN a gateway the PCs can reach | PCs have no gateway |
| **`ip routing`** | Lets the switch **forward packets between** its SVIs | Switch acts as a **host**, not a router |

```
 Only SVIs:    PC0 ──► Vlan10 gateway ✅        PC0 ──► other VLAN ❌ (nobody routes)
 SVIs + routing: PC0 ──► Vlan10 ──► [ routing ] ──► Vlan20 ──► PC2 ✅
```

---

## ⚙️ Configuration

### 1. Create the VLANs

```
SW-1(config)# vlan 10
SW-1(config-vlan)# name HR

SW-1# vlan database
SW-1(vlan)# vlan 20 name Sale
VLAN 20 added:
    Name: Sale
```
> `vlan database` is a legacy method that Packet Tracer still supports. On current IOS use config mode.

### 2. Access ports for the PCs

```
SW-1(config)# interface range fastEthernet 0/1-10
SW-1(config-if-range)# switchport mode access
SW-1(config-if-range)# switchport access vlan 10

SW-1(config)# interface range fastEthernet 0/11-20
SW-1(config-if-range)# switchport mode access
SW-1(config-if-range)# switchport access vlan 20
```

### 3. The SVIs (switch virtual interfaces)

```
SW-1(config)# interface vlan 10
SW-1(config-if)# ip address 192.168.1.1 255.255.255.0

SW-1(config)# interface vlan 20
SW-1(config-if)# ip address 200.100.100.1 255.255.255.0
```
> If an SVI shows `administratively down`, add `no shutdown` under it.

### 4. Enable routing on the switch

```
SW-1(config)# ip routing
```

### Config breakdown

| Command | Purpose |
|---|---|
| `vlan 10` / `name HR` | Create the VLAN |
| `switchport mode access` + `switchport access vlan 10` | Put the PC ports in the VLAN |
| `interface vlan 10` | Create the SVI for VLAN 10 |
| `ip address 192.168.1.1 255.255.255.0` | The **gateway** address for VLAN 10 |
| **`ip routing`** | **Turns the switch into a Layer 3 router** |

---

## ✅ Verification: Stage by Stage

### 🔌 Stage 1: The SVIs exist and are up

```
SW-1# show ip interface brief

Interface            IP-Address     OK? Method Status                Protocol
FastEthernet0/1      unassigned     YES unset  up                    up
FastEthernet0/2      unassigned     YES unset  up                    up
FastEthernet0/3 ... 0/10            ...        down                  down
FastEthernet0/11     unassigned     YES unset  up                    up
FastEthernet0/12     unassigned     YES unset  up                    up
FastEthernet0/13 ... 0/24           ...        down                  down
GigabitEthernet0/1   unassigned     YES unset  down                  down
GigabitEthernet0/2   unassigned     YES unset  down                  down
Vlan1                unassigned     YES unset  administratively down down
Vlan10               192.168.1.1    YES manual up                    up
Vlan20               200.100.100.1  YES manual up                    up
```

**Annotations**
- **Vlan10 and Vlan20** are the **virtual interfaces** (SVIs), up/up with the gateway addresses.
- They are up because each VLAN exists and has active ports: Fa0/1 and Fa0/2 in VLAN 10, and Fa0/11 and Fa0/12 in VLAN 20.
- Gig0/1 and Gig0/2 are **down**: with no router in this design, nothing is plugged into them.

---

### 🟡 Stage 2: BEFORE `ip routing`: the gateway works, the other VLAN does not

```
PC0> ping 192.168.1.1
Reply from 192.168.1.1: bytes=32 time<1ms TTL=255  (x4)
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)

PC0> ping 200.100.100.2
Request timed out.
Request timed out.
Request timed out.
Request timed out.
Packets: Sent = 4, Received = 0, Lost = 4 (100% loss)
```

**Annotations**
- **TTL 255** means the SVI answered, so PC0 can reach its gateway.
- **100% loss** to VLAN 20: the SVIs exist, but the switch is **not routing** yet.
- The switch acts like a **host with two addresses**: it answers pings to itself but does not forward packets between VLANs.

---

### 🗺 Stage 3: `show ip route` before enabling routing

```
SW-1# show ip route
Default gateway is not set

Host                 Gateway           Last Use    Total Uses  Interface
ICMP redirect cache is empty
```

**Annotation:** This is the output format used when routing is **off**. There is **no routing table**, only a default gateway setting and an ICMP redirect cache.

---

### 🔧 Stage 4: Enable routing

```
SW-1# configure terminal
SW-1(config)# ip routing
SW-1(config)# exit
%SYS-5-CONFIG_I: Configured from console by console
```

---

### 🗺 Stage 5: `show ip route` after enabling routing

```
SW-1# show ip route
Codes: C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       ...
Gateway of last resort is not set

C    192.168.1.0/24 is directly connected, Vlan10
C    200.100.100.0/24 is directly connected, Vlan20
```

**Annotations**
- The switch now has a **real routing table**.
- Both VLAN networks appear as **directly connected**, one via **Vlan10** and one via **Vlan20**.
- No static or dynamic routing is needed, because the switch has an interface in both networks.

---

### 🟢 Stage 6: AFTER `ip routing`: VLAN 10 reaches VLAN 20

```
PC0> ping 200.100.100.2

Request timed out.
Reply from 200.100.100.2: bytes=32 time<1ms TTL=127
Reply from 200.100.100.2: bytes=32 time<1ms TTL=127
Reply from 200.100.100.2: bytes=32 time<1ms TTL=127

Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

**Annotations**
- The **same ping** that failed with 100% loss now succeeds.
- **TTL 127** is 128 minus **one Layer 3 hop**: the switch.
- The **first packet is lost** while the switch resolves the destination's MAC address with ARP. The next three succeed.

---

## ⚖️ Before vs After `ip routing`

| | Before `ip routing` | After `ip routing` |
|---|---|---|
| SVIs Vlan10 and Vlan20 | ✅ up/up | ✅ up/up |
| PC0 → its gateway | ✅ 4/4, TTL 255 | ✅ 4/4, TTL 255 |
| PC0 → other VLAN | ❌ 100% loss | ✅ 3/4, TTL 127 |
| `show ip route` | Default gateway not set, ICMP redirect cache empty | Connected routes via Vlan10 and Vlan20 |
| What the switch does | Acts as a **host** | Acts as a **router** |

---

## 🛣 Packet Path Walkthrough

```
 PC0 (VLAN 10)                                            PC2 (VLAN 20)
    │ ① to gateway 192.168.1.1                                  ▲ ⑤
    ▼                                                           │
 Fa0/1 [VLAN 10] ──► SW-1 ──► SVI Vlan10 ──② route lookup──► SVI Vlan20 ──► Fa0/11 [VLAN 20]
                              (192.168.1.1)   ③ 200.100.100.0/24    (200.100.100.1)
                                              is connected via Vlan20  ④ TTL 128 → 127
```

| Step | What happens |
|---|---|
| ① | PC0 sees PC2 is in another subnet and sends the frame to its **default gateway** (the Vlan10 SVI) |
| ② | The switch routes the packet **internally** from the Vlan10 SVI |
| ③ | The route table shows 200.100.100.0/24 **connected via Vlan20** |
| ④ | The packet leaves through the Vlan20 SVI (TTL goes from 128 to 127) |
| ⑤ | The switch forwards it at Layer 2 to PC2's port in VLAN 20 |

> Everything happens **inside one device**: no cable to an external router and no trunk.

---

## 🧪 Test Matrix

| # | Source | Destination | `ip routing` | Result |
|---|---|---|---|---|
| 1 | PC0 (VLAN 10) | Vlan10 SVI (gateway) | Off | ✅ 4/4, TTL 255 |
| 2 | PC0 (VLAN 10) | PC2 (VLAN 20) | **Off** | ❌ 100% loss |
| 3 | PC0 (VLAN 10) | PC2 (VLAN 20) | **On** | ✅ 3/4, TTL 127 |

---

## 💡 Key Takeaways

| # | Takeaway |
|---|---|
| 1 | An **SVI** is a virtual Layer 3 interface for a VLAN, and it is that VLAN's **default gateway** |
| 2 | A multilayer switch routes between VLANs itself, so **no router is needed** |
| 3 | SVIs alone are not enough: **`ip routing`** must be enabled |
| 4 | An SVI comes up only if its VLAN exists and has an **active port** |
| 5 | After `ip routing`, `show ip route` shows both networks as **connected** (via Vlan10 and Vlan20) |
| 6 | **TTL 127** = one Layer 3 hop (the switch), and **TTL 255** = the switch answering for itself |
| 7 | The first cross-VLAN ping can be lost while **ARP** resolves |
| 8 | SVI is the preferred inter-VLAN method for larger networks: no extra cables, and hardware routing on real switches |

---

## 🛠 Troubleshooting Notes

| Symptom | Check |
|---|---|
| PCs can't reach the other VLAN | Is **`ip routing`** enabled? Check `show ip route` |
| SVI is down/down | Does the VLAN exist? Is at least one port in it up? |
| SVI is administratively down | Add `no shutdown` under the SVI |
| PC can't reach its gateway | Right VLAN on the port? Right default gateway on the PC? |
| `show ip route` shows "Default gateway is not set" only | Routing is disabled: run `ip routing` |
| One VLAN not routed | Does it have its own SVI with an IP address? |
| First ping lost | Normal: ARP |

---

## 🚀 Next Labs in the Switching Series

- [x] Lab 1: 802.1Q trunk and native VLAN mismatch ✅
- [x] Lab 2: Inter-VLAN routing, one router interface per VLAN ✅
- [x] Lab 3: Router-on-a-stick with subinterfaces and an ACL ✅
- [x] Lab 4: SVI inter-VLAN routing on a multilayer switch ✅
- [ ] Routed ports on a multilayer switch (`no switchport`)
- [ ] EtherChannel
- [ ] DTP modes, VTP and spanning tree basics

---

## 📸 Screenshots

**SW1 IP interface brief**

![SW1 IP interface brief](images/01-sw1-ip-interface-brief.png)

**SW1 ping**

![SW1 ping](images/02-sw1-ping.png)

**SW1 IP route**

![SW1 IP route](images/03-sw1-ip-route.png)

**SW1 ping**

![SW1 ping](images/04-sw1-ping.png)

---

## 👨‍💻 Author

**Maaz Khan**
CCNA-certified Network & NOC Engineer · Lower Dir, KPK, Pakistan

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!
