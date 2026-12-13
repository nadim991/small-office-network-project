markdown
# Lab Screenshots & NOC Troubleshooting Log (13 Captures)

This document provides a granular audit trail of all **13 screenshots** captured during the Small Office Network lab build, verification, and fault-recovery cycle.

---

## Summary Table of All 13 Screenshots

| # | Image File | Component / Context | Primary Action or Observation | Status / Resolution |
| :--- | :--- | :--- | :--- | :--- |
| 01 | `screenshots/64800.jpg` | `Router0` CLI | `show ip interface brief` showing `Gig0/0` and sub-interfaces `.10`, `.20`, `.30` | Verified `up / up` |
| 02 | `screenshots/64790.jpg` | `Router0` CLI | `show ip interface brief` + `show ip dhcp pool` (`VLAN10_STAFF`, `VLAN20_IT`, `VLAN30_GUEST`) | Verified pools & leases |
| 03 | `screenshots/64801.jpg` | `Router0` CLI | Extended `show ip dhcp pool` output showing IP ranges and leased/excluded counts | Verified `.1–.10` exclusions |
| 04 | `screenshots/64792.jpg` | `Switch` CLI | `show vlan brief` and `show interfaces trunk` (`802.1q`, `trunking`, VLANs `1,10,20,30`) | Verified VLANs & trunk |
| 05 | `screenshots/64794.jpg` | `Switch` CLI | `show vlan brief` and `show interfaces trunk` confirming access & trunk port states | Verified active ports |
| 06 | `screenshots/64793.jpg` | `Switch` CLI | `show vlan brief` output displaying VLANs `10` (`Staff`), `20` (`IT`), `30` (`Guest`) | Verified port assignments |
| 07 | `screenshots/64791.jpg` | `Switch` CLI | `show vlan brief` output showing default, user VLANs, and trunked interface behavior | Verified active status |
| 08 | `screenshots/64802.jpg` | `PC0` Command Prompt | `ipconfig` confirming DHCP assignment (`192.168.10.11`, GW `192.168.10.1`) | Verified DHCP lease |
| 09 | `screenshots/64798.jpg` | `PC` Command Prompt | `ping 192.168.10.1` resulting in 4/4 `Request timed out` (`100% loss`) | Diagnosed & resolved |
| 10 | `screenshots/64797.jpg` | `PC` Command Prompt | Cross-VLAN `ping 192.168.20.11` and `ping 192.168.30.11` (3/4 replies, 1st packet ARP timeout) | Verified routing (`75%` / normal ARP) |
| 11 | `screenshots/64795.jpg` | `Switch0` CLI | Fault injection: `interface FastEthernet0/1` → `switchport access vlan 20` | Intentional fault injected |
| 12 | `screenshots/64799.jpg` | `Switch0` CLI | Fault detection: `show vlan brief` (annotated) showing `Fa0/1` moved under `20 IT` | Root cause identified |
| 13 | `screenshots/64796.jpg` | `Switch0` CLI | Remediation: restored `switchport access vlan 10`, saved via `write memory` `[OK]`, verified | Service restored & saved |

---

## Detailed Breakdown of Each Screenshot

### 1. `router_ip_interface_brief` — Router Sub-Interface & Physical Link Status
- **What was done:** Executed `show ip interface brief` on the router (`Router0`) after configuring Router-on-a-Stick sub-interfaces.
- **What was observed:** `GigabitEthernet0/0` is `up / up`, and sub-interfaces `GigabitEthernet0/0.10` (`192.168.10.1`), `GigabitEthernet0/0.20` (`192.168.20.1`), and `GigabitEthernet0/0.30` (`192.168.30.1`) are all `up / up`. Unused interfaces (`GigabitEthernet0/1`, `Vlan1`) remain `administratively down / down`.
- **Resolution / Outcome:** Confirmed Layer 1/Layer 2/Layer 3 readiness for inter-VLAN gateway routing across all three subnets.

### 2. `router_ip_dhcp_pool_1` — Router Interface State & DHCP Pool Overview
- **What was done:** Ran `show ip interface brief` followed by `show ip dhcp pool` on `Router0`.
- **What was observed:** All three DHCP pools (`VLAN10_STAFF`, `VLAN20_IT`, and `VLAN30_GUEST`) are active with `254` total host addresses per `/24` pool, `2` leased addresses per pool, and `3` excluded address entries per segment.
- **Resolution / Outcome:** Validated that the router is actively serving dynamic IP addresses to connected endpoints in every VLAN.

### 3. `router_ip_dhcp_pool_2` — Detailed DHCP Pool Ranges & Lease Accounting
- **What was done:** Captured the extended `show ip dhcp pool` output on `Router0` showing address ranges (`192.168.10.1 - 192.168.10.254`, `192.168.20.1 - 192.168.20.254`, and `192.168.30.1 - 192.168.30.254`) alongside `Leased / Excluded / Total` counters.
- **What was observed:** Pool accounting matches the three-VLAN design without overlap or exhaustion.
- **Resolution / Outcome:** Confirmed accurate DHCP scope boundaries and gateway/reserved IP protection.

### 4. `switch0_interfaces_trunk` — Switch VLAN Table & 802.1Q Trunk Verification
- **What was done:** Executed `show vlan brief` and `show interfaces trunk` on a switch (`Switch`).
- **What was observed:** VLANs `10` (`Staff`), `20` (`IT`), and `30` (`Guest`) appear as `active` with access ports `Fa0/1`, `Fa0/2`, and `Fa0/3` assigned respectively. `show interfaces trunk` confirms `802.1q` encapsulation, `trunking` status, native VLAN `1`, and allowed/active VLANs `1,10,20,30`.
- **Resolution / Outcome:** Verified that tagged traffic for all configured VLANs can traverse the trunk link cleanly.

### 5. `switch1_interfaces_trunk` — Secondary Switch VLAN & Trunk State Capture
- **What was done:** Captured `show vlan brief` and `show interfaces trunk` to cross-check port membership and trunk negotiation (`Mode: on`, `Encapsulation: 802.1q`, `Status: trunking`).
- **What was observed:** Access ports `Fa0/1–3` remain mapped to VLANs `10`, `20`, and `30`, while trunk interfaces carry VLANs `1,10,20,30` in forwarding state.
- **Resolution / Outcome:** Confirmed consistent Layer 2 switching and trunking behavior.

### 6. `switch_vlan_brief` — VLAN Membership Verification (`show vlan brief`)
- **What was done:** Executed `show vlan brief` to audit VLAN names, operational status, and assigned switch ports.
- **What was observed:** `10 Staff` (`Fa0/1`), `20 IT` (`Fa0/2`), and `30 Guest` (`Fa0/3`) are all `active`, while remaining unassigned ports stay in `1 default`.
- **Resolution / Outcome:** Verified clean access-port segregation before end-to-end connectivity tests.

### 7. `switch1_vlan_brief` — VLAN Brief & Trunked Port Visibility Check
- **What was done:** Captured `show vlan brief` to inspect VLAN port distribution after trunking configuration.
- **What was observed:** Access ports `Fa0/1` (VLAN 10), `Fa0/2` (VLAN 20), and `Fa0/3` (VLAN 30) are active; ports configured as trunks are no longer listed as default access ports under VLAN 1.
- **Resolution / Outcome:** Confirmed expected IOS behavior for trunked interfaces.

### 8. `PC_cli_ipconfig` — Endpoint DHCP Configuration Verification (`PC0`)
- **What was done:** Opened Command Prompt on `PC0` and executed `ipconfig`.
- **What was observed:** `FastEthernet0` received `IPv4 Address: 192.168.10.11`, `Subnet Mask: 255.255.255.0`, and `Default Gateway: 192.168.10.1` via DHCP (outside the `.1–.10` excluded range).
- **Resolution / Outcome:** Confirmed end-to-end DHCP discovery, offer, request, and acknowledgment across switches and trunk links.

### 9. `pc_cli_ping` — Gateway Reachability Anomaly (`100% Packet Loss`)
- **What was done:** Ran `ping 192.168.10.1` from a PC command prompt.
- **What was observed:** All 4 ICMP echo requests timed out (`Packets: Sent = 4, Received = 0, Lost = 4 (100% loss)`). In network operations, a `100%` loss to a default gateway typically points to an active fault condition (such as a misassigned access VLAN—as tested in the fault-simulation steps—a link/port state issue, or an incorrect IP/gateway configuration on the host).
- **Resolution / Outcome:** Flagged as a fault/connectivity condition to verify switch access-VLAN assignment (`show vlan brief`), trunk status (`show interfaces trunk`), router sub-interface state (`show ip interface brief`), and host `ipconfig` settings, then re-test until replies succeed.

### 10. `pc0_port_assign_to_wrong_vlan_check_in_CM` — Inter-VLAN Routing Test Across Subnets
- **What was done:** Executed `ping 192.168.20.11` and `ping 192.168.30.11` from the command prompt to test cross-VLAN routing through `Router0`.
- **What was observed:** Both tests showed `Request timed out` on the first packet followed by `Reply from ...` on the remaining three packets (`Sent = 4, Received = 3, Lost = 1 (25% loss)`).
- **Resolution / Outcome:** Identified as normal initial **ARP (Address Resolution Protocol)** learning delay on the first packet across routed segments; subsequent pings achieve `0%` loss once ARP/MAC entries are populated.

### 11. `pc0_port_assign_to_wrong_vlan` — Intentional Fault Injection (`Fa0/1` → VLAN 20)
- **What was done:** Entered global and interface configuration mode on `Switch0` (`interface FastEthernet0/1`) and ran `switchport access vlan 20` followed by `end` (`%SYS-5-CONFIG_I`).
- **What was observed:** A `VLAN 10` (`Staff`) port was deliberately placed into `VLAN 20` (`IT`) to simulate a common NOC misconfiguration / helpdesk port-move error.
- **Resolution / Outcome:** Created a controlled fault state to practice diagnostic detection and recovery.

### 12. `problem_check_in_noc_command` — Fault Detection & Root Cause Isolation
- **What was done:** Ran `show vlan brief` and `show interfaces trunk` on `Switch0` after the fault injection, highlighting the command and affected VLAN rows.
- **What was observed:** `Fa0/1` appeared under `20 IT` instead of `10 Staff`, creating a subnet/VLAN mismatch for the connected `192.168.10.x` client, while trunk links (`Gig0/1`, `Gig0/2`) remained healthy (`trunking`, `1,10,20,30`).
- **Resolution / Outcome:** Isolated the root cause to a Layer 2 access-VLAN misconfiguration on `FastEthernet0/1` rather than a trunk or routing failure.

### 13. `problem_port_assign_to_wrong_is_solve` — Fault Remediation & Configuration Persistence
- **What was done:** Re-entered `configure terminal` → `interface FastEthernet0/1` on `Switch0`, applied `switchport access vlan 10`, exited to privileged EXEC mode, ran `write memory` (`[OK]`), and verified with `show vlan brief`.
- **What was observed:** `Fa0/1` returned to `10 Staff` (`active`), and `write memory` saved the running configuration to startup memory (`Building configuration... [OK]`).
- **Resolution / Outcome:** Fully restored intended VLAN segmentation and preserved the fix across reboots.