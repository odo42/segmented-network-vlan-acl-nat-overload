# Segmented Network Architecture: VLAN, ACL & NAT Overload

> **Lab Context:** Simulated enterprise network implementing Layer 2/Layer 3 segmentation, centralized DHCP, inbound extended ACL filtering, and NAT Overload (PAT) for outbound internet access.

## Overview

A segmented Cisco network across **3 internal VLANs** (`admin`, `users`, `guests`) connected via **Router-on-a-Stick (`R1`)** to a simulated **ISP / WAN** environment. The architecture isolates guest traffic from internal corporate subnets while preserving outbound WAN connectivity via PAT.

* **Network Segments:** `VLAN 10` (`admin`) • `VLAN 20` (`users`) • `VLAN 30` (`guests`) • WAN Transit (`203.0.113.0/30`)

* **Core Technologies:** 802.1Q Trunking, Inter-VLAN Routing, Cisco IOS DHCP Server, Extended ACLs, NAT Overload (PAT)

## Network Topology & Addressing Plan

| Segment / Link | Interface / Port | Network / IP | Mask | Gateway / Next Hop | DHCP Pool Range | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **`VLAN 10` (`admin`)** | `SW1 Fa0/1` / `R1 Gi0/0.10` | `10.10.10.0/24` | `255.255.255.0` | `10.10.10.1` | `10.10.10.11` – `.254` | 
| **`VLAN 20` (`users`)** | `SW1 Fa0/2` / `R1 Gi0/0.20` | `10.10.20.0/24` | `255.255.255.0` | `10.10.20.1` | `10.10.20.11` – `.254` | 
| **`VLAN 30` (`guests`)** | `SW1 Fa0/3` / `R1 Gi0/0.30` | `10.10.30.0/24` | `255.255.255.0` | `10.10.30.1` | `10.10.30.11` – `.254` | 
| **WAN Transit** | `R1 Gi0/1` ↔ `ISP Gi0/0` | `203.0.113.1` / `.2` | `255.255.255.252` | `203.0.113.2` (Default) | Static | 
| **Simulated Internet** | `ISP Gi0/1` ↔ `WAN-SERVER` | `198.51.100.1` / `.10` | `255.255.255.0` | `198.51.100.1` | Static | 

## Security Policy & Ping Verification (Before vs. After ACL)

Extended ACL `BLOCK_GUESTS_INTERNAL` is applied **inbound** on `R1` subinterface `GigabitEthernet0/0.30`:

| Source Host (`VLAN`) | Destination Target | Before ACL | After ACL | Policy Behavior | 
| ----- | ----- | ----- | ----- | ----- | 
| **`PC-GUESTS`** (`10.10.30.11`) | `PC-USERS` (`10.10.20.11`) | ✅ Reply (`4/4`) | ❌ Blocked | Denied by ACL rule `20` | 
| **`PC-GUESTS`** (`10.10.30.11`) | `PC-ADMIN` (`10.10.10.11`) | ✅ Reply (`4/4`) | ❌ Blocked | Denied by ACL rule `10` | 
| **`PC-GUESTS`** (`10.10.30.11`) | `WAN-SERVER` (`198.51.100.10`) | ✅ Reply (`4/4`) | ✅ Reply (`4/4`) | Permitted (`permit ip any any`) + PAT | 
| **`PC-ADMIN`** (`10.10.10.11`) | `PC-USERS` (`10.10.20.11`) | ✅ Reply (`4/4`) | ✅ Reply (`4/4`) | Internal inter-VLAN routing unaffected | 

## Repository Contents & Technical Artifacts

* [**`topology/vlan-acl-nat-lab.pkt`**](topology/vlan-acl-nat-lab.pkt) — Complete Cisco Packet Tracer simulation file.

* [**`configs/R1-running-config.txt`**](configs/R1-running-config.txt) — Router-on-a-Stick subinterfaces, DHCP pools, `BLOCK_GUESTS_INTERNAL` ACL, and NAT Overload config.

* [**`configs/SW1-running-config.txt`**](configs/SW1-running-config.txt) — Switch VLAN database (`10`, `20`, `30`), access ports, and `802.1Q` trunk configuration.

* [**`configs/ISP-running-config.txt`**](configs/ISP-running-config.txt) — Simulated ISP router interfaces and return static route.

* [**`screenshots/`**](screenshots/) — Visual proof of topology, DHCP leases, NAT translations (`show ip nat translations`), and before/after ACL ping tests.
