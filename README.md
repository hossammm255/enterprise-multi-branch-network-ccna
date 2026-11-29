# enterprise-multi-branch-network-ccna
Multi-branch enterprise network topology built in Cisco Packet Tracer featuring HQ, Branches A &amp; B, Data Center, DMZ, OSPF, EtherChannel, HSRP, WLC/AP wireless, VLANs, and ACL security segmentation.
# Multi-Site Enterprise Network Architecture (Cisco Packet Tracer)

A production-grade, multi-branch enterprise network designed, built, and verified in **Cisco Packet Tracer**. This architecture simulates a resilient, segmented corporate infrastructure connecting a **Headquarters Campus**, two **Regional Branch Offices**, an **Enterprise Data Center & DMZ**, and an **ISP Internet Edge** over an **OSPF Area 0** WAN backbone.

![Enterprise Topology Overview](enterprise-multi-branch-network-ccna1.png)
![Network Verification & Details](enterprise-multi-branch-network-ccna2.png)

---

## Architecture Overview

The network is segmented into five logical zones using a hierarchical **Core / Distribution / Access** model at Headquarters and redundant gateway routing at the Data Center:

| Zone | Key Devices | Subnets / VLANs | Core Technologies |
| :--- | :--- | :--- | :--- |
| **Site 1: Headquarters (HQ)** | `HQ-MLS1`, `HQ-MLS2`, `HQ-SW1–3`, `HQ-WLC`, `HQ-AP1–2` | VLAN 10 (HR): `10.10.10.0/24`<br>VLAN 20 (Finance): `10.10.20.0/24`<br>VLAN 99 (Mgmt): `10.10.99.0/24` | Layer 3 SVI Routing, HSRP (Active/Standby), Rapid PVST+, PortFast & BPDU Guard, Centralized DHCP Relay (`ip helper-address`), WLC-2504 + Lightweight APs |
| **Site 2: Branch A (Sales)** | `BR-A-R1`, `BR-A-SW1–2`, `BR-A-WLC`, `BR-A-AP1–2` | VLAN 10 (Sales 1): `10.20.10.0/24`<br>VLAN 10 (Sales 2): `10.20.11.0/24`<br>VLAN 30 (Wireless): `10.20.30.0/24` | Router-on-a-Stick (802.1Q Subinterfaces), Local IOS DHCP Pools, WLC Wireless LAN |
| **Site 3: Branch B (Ops & Guest)** | `BR-B-R1`, `BR-B-SW1–2` | VLAN 10 (Ops): `10.30.10.0/24`<br>VLAN 40 (Guest): `10.30.40.0/24` | Router-on-a-Stick, Extended Named ACL (`GUEST-ISOLATION`) blocking internal `10.0.0.0/8` access while permitting Internet |
| **Data Center & DMZ** | `DC-R1`, `DC-R2`, `DC-SW1–2`, 4 Enterprise Servers | Server LAN / DMZ: `10.50.10.0/24` | Dual-Router HSRP VIP (`10.50.10.1`), Centralized DHCP/DNS (`10.50.10.10`), Public Web Server (`10.50.10.20`), Syslog/NTP (`10.50.10.30`), FTP Backup (`10.50.10.40`) |
| **Core WAN & ISP Edge** | `WAN-R1`, `WAN-R2`, `WAN-R3`, `ISP-R1` | WAN P2P Links: `172.16.1.0/30` blocks<br>ISP Edge: `203.0.113.0/30` | Single-Area OSPFv2 (Area 0), Default Route Origination, Dynamic PAT (Overload) for outbound users, Static 1-to-1 NAT (`10.50.10.20` ↔ `203.0.113.10`) |

---

## Key Engineering Features Implemented

- **First-Hop Redundancy (HSRP):** Dual multilayer switches (`HQ-MLS1`/`HQ-MLS2`) and dual Data Center routers (`DC-R1`/`DC-R2`) provide automatic gateway failover with priority tracking and preemption.
- **Dynamic Routing (OSPF Area 0):** Full convergence across HQ, Branch A, Branch B, the Data Center, and the 3-router WAN triangle using deterministic router IDs, point-to-point WAN links, passive LAN interfaces, and default route injection from `WAN-R3`.
- **Centralized & Distributed IPAM (DHCP):** HQ user VLANs relay DHCP broadcasts across the WAN to `DNS-DHCP-SRV` (`10.50.10.10`) in the Data Center, while remote branches run localized router DHCP scopes.
- **Perimeter Security & Guest Segmentation:** Extended inbound ACL (`GUEST-ISOLATION`) on `BR-B-R1` isolates guest endpoints (`10.30.40.0/24`) from all RFC 1918 corporate networks (`10.0.0.0/8`) while preserving DNS and internet access.
- **NAT & Public DMZ Publishing:** `WAN-R3` translates internal `10.0.0.0/8` traffic via PAT overload to `203.0.113.2` and exposes `WEB-SRV` (`10.50.10.20`) publicly at `203.0.113.10` via Static NAT.
- **Layer 2 Hardening:** Spanning-Tree `PortFast` and `BPDU Guard` enabled on access ports alongside explicit 802.1Q trunk VLAN pruning.

---

## Verification & Testing Highlights

1. **OSPF Adjacencies & Routing:** Verified `FULL` neighbor states across all WAN links (`show ip ospf neighbor`) and end-to-end route propagation (`show ip route ospf`).
2. **HSRP Failover:** Verified `Active` / `Standby` state elections (`show standby brief`) across HQ VLANs `10, 20, 99` and Data Center VIP `10.50.10.1`.
3. **Cross-Site & Internet Connectivity:** Verified ICMP reachability across all corporate subnets and to public ISP loopback `8.8.8.1`, while confirming `GUEST-ISOLATION` ACL counters increment when Guest hosts attempt to reach internal hosts.

---

## Repository Structure

```text
├── topology/
│   └── enterprise-multi-site-network.pkt   # Cisco Packet Tracer project file
├── configs/                                # Running configurations by device
├── screenshots/                            # Topology, CLI verification, and PDU test captures
└── README.md
