# Enterprise-Grade Small Office Network Architecture: VLANs, DHCP & Router-on-a-Stick

[![Platform](https://img.shields.io/badge/Simulation-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square)](https://www.netacad.com/courses/packet-tracer)
[![Routing](https://img.shields.io/badge/Inter--VLAN-802.1Q%20RoAS-0D9488?style=flat-square)](https://www.cisco.com/)
[![Focus](https://img.shields.io/badge/Operations-NOC%20%26%20NetOps-1E293B?style=flat-square)]()

## Executive Summary

This project presents a structured, segmented **Small Office Network Architecture** designed and validated in **Cisco Packet Tracer** for **Network Operations Center (NOC)** and **Enterprise Infrastructure** workflows. The topology isolates broadcast domains across three functional business units—**Staff**, **IT**, and **Guest**—centralizes dynamic IP address allocation on a **Cisco 1941 Router**, enables cross-segment reachability via **IEEE 802.1Q Router-on-a-Stick (RoAS)** sub-interfaces, and validates operational resilience through controlled fault injection, root-cause diagnostics, and service restoration.

---

## Network Topology & Hardware Inventory

- **Edge / Core Routing:** `1x Cisco 1941 ISR` (`Router0`) providing 802.1Q sub-interface routing and centralized DHCP services
- **Access & Distribution Switching:** `2x Cisco 2960-24TT Switches` (`Switch0`, `Switch1`) enforcing port-based VLAN membership and 802.1Q trunking
- **Endpoints:** `6x Workstations` (`PC0`–`PC5`) distributed evenly across `Switch0` and `Switch1` to validate multi-switch VLAN extension

---

## VLAN & IP Addressing Architecture

All subnets use `/24` IPv4 addressing with `.1` reserved for the sub-interface default gateway and `.1`–`.10` excluded from dynamic DHCP leases to preserve space for gateways, network infrastructure, or static reservations.

| VLAN ID | Segment / Dept | IPv4 Subnet | Default Gateway | DHCP Pool Name | Excluded IP Range | Switch Access Ports |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | Staff | `192.168.10.0/24` | `192.168.10.1` | `VLAN10_STAFF` | `.1` – `.10` | `Fa0/1` (`Switch0`, `Switch1`) |
| **20** | IT | `192.168.20.0/24` | `192.168.20.1` | `VLAN20_IT` | `.1` – `.10` | `Fa0/2` (`Switch0`, `Switch1`) |
| **30** | Guest | `192.168.30.0/24` | `192.168.30.1` | `VLAN30_GUEST` | `.1` – `.10` | `Fa0/3` (`Switch0`, `Switch1`) |

---

## Key Engineering & NOC Capabilities Demonstrated

1. **Layer 2 Segmentation & Trunking:** Created VLANs `10`, `20`, and `30` across switches, assigned access ports statically (`switchport mode access`), and configured `802.1q` trunk links (`switchport mode trunk`) to carry tagged frames between switches and the router.
2. **Router-on-a-Stick (RoAS) Inter-VLAN Routing:** Enabled the physical `GigabitEthernet0/0` interface (`no shutdown`) and configured sub-interfaces `Gig0/0.10`, `Gig0/0.20`, and `Gig0/0.30` with `encapsulation dot1Q` and respective `.1` gateway addresses.
3. **Centralized DHCP Provisioning:** Configured IP exclusion ranges and dedicated DHCP pools (`VLAN10_STAFF`, `VLAN20_IT`, `VLAN30_GUEST`) so endpoints dynamically acquire IPv4 addresses, subnet masks, and default gateways.
4. **End-to-End Connectivity & ARP Behavior Analysis:** Verified DHCP lease assignment via `ipconfig` and tested intra-subnet/inter-subnet reachability with `ping`, including observing initial ARP resolution timeouts followed by full reachability.
5. **Fault Simulation, Triage & Recovery:** Intentionally misassigned `FastEthernet0/1` on `Switch0` to `VLAN 20`, detected the VLAN mismatch and trunk state using `show vlan brief` and `show interfaces trunk`, restored `switchport access vlan 10`, and persisted configurations with `write memory`.

---

## Repository Structure

```text
.
├── README.md                 # Architectural overview, addressing plan, and NOC workflow summary
├── SCREENSHOTS.md            # Detailed 13-image lab evidence log, findings, and resolutions
├── small-office-network.pkt  # Cisco Packet Tracer lab topology and saved device configurations
└── screenshots/              # CLI, endpoint, and fault-recovery captures (13 images)