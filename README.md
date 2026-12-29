# Multi-Site Enterprise Network Design & Implementation

A complete enterprise network built and verified in **Cisco Packet Tracer 9.2.0.0470**: a headquarters and two branch sites connected through a core router, with VLAN segmentation, IEEE 802.1Q trunking, LACP EtherChannel, Router-on-a-Stick inter-VLAN routing, DHCP, Port Security, OSPF, RIPv2, EIGRP, static/default routing, and an extended ACL. Every device's configuration is included as a ready-to-paste file in `configs/`.

![Network Topology](screenshots/topology.png)

> *Topology diagram of the final design. Device, VLAN, and subnet labels match the configurations in this repository.*

---

## What this project demonstrates

| Topic | Where it lives |
| :--- | :--- |
| **VLANs + 802.1Q trunks** | 9 departmental VLANs across 3 sites (HQ, Branch 1, Branch 2), trunks allow only the local site's VLANs |
| **Link Aggregation (LACP)** | One EtherChannel (`Po1`, Fa0/23–24) between the two switches at each site, verified `Po1(SU) LACP` with both members `(P)` on all 6 switches |
| **Inter-VLAN routing** | Router-on-a-Stick on the LAN router at each site (R2, R4, R6) |
| **Dynamic routing** | OSPF Area 0 at HQ, RIPv2 at Branch 1, EIGRP AS 100 at Branch 2 — no redistribution |
| **Inter-site routing** | Default routes toward the core (R0) plus static routes on R0 back to all 9 VLAN networks |
| **DHCP** | Three pools per site on R2/R4/R6, `.1–.20` excluded in every VLAN |
| **Port Security** | Maximum 1 sticky MAC with `violation shutdown` on all 18 PC ports, including a live violation test |
| **ACL** | Extended ACL 101 blocks only ICMP Echo from `192.168.1.10` to the Engineering network `192.168.7.0/24` |
| **Spanning Tree** | The first switch at each site is STP root for its VLANs (priority 4096) |

---

## Device inventory

| Device | Model | Role |
| :--- | :--- | :--- |
| **R0** | Cisco 2911 | Core router connecting the three sites, static routes to all VLAN networks |
| **R1 / R3 / R5** | Cisco 2911 | Edge routers (HQ / Branch 1 / Branch 2) |
| **R2 / R4 / R6** | Cisco 2911 | LAN routers: Router-on-a-Stick, DHCP server, dynamic routing |
| **SW1–SW6** | Cisco 2960 | Two switches per site joined by an LACP EtherChannel trunk |
| **18 PCs** | PC-PT | Six per site, two per VLAN; all DHCP except HQ Administration PC1 (static `192.168.1.10`) |

---

## IP addressing plan

Classful IPv4 addressing only (`/8` on core links, `/24` everywhere else).

### Core and inter-router links

| Link | Network | Addresses |
| :--- | :--- | :--- |
| R0 – R1 | `10.0.0.0/8` | R0 `.1`, R1 `.2` |
| R0 – R3 | `11.0.0.0/8` | R0 `.1`, R3 `.2` |
| R0 – R5 | `12.0.0.0/8` | R0 `.1`, R5 `.2` |
| R1 – R2 | `192.168.100.0/24` | R1 `.1`, R2 `.2` |
| R3 – R4 | `192.168.101.0/24` | R3 `.1`, R4 `.2` |
| R5 – R6 | `192.168.102.0/24` | R5 `.1`, R6 `.2` |

### VLANs and gateways

| Site | VLAN | Name | Subnet | Gateway |
| :--- | :--- | :--- | :--- | :--- |
| HQ | 10 | ADMINISTRATION | `192.168.1.0/24` | `192.168.1.1` (R2 G0/0.10) |
| HQ | 20 | IT | `192.168.2.0/24` | `192.168.2.1` (R2 G0/0.20) |
| HQ | 30 | STAFF | `192.168.3.0/24` | `192.168.3.1` (R2 G0/0.30) |
| Branch 1 | 40 | SALES | `192.168.4.0/24` | `192.168.4.1` (R4 G0/0.40) |
| Branch 1 | 50 | HR | `192.168.5.0/24` | `192.168.5.1` (R4 G0/0.50) |
| Branch 1 | 60 | GUEST | `192.168.6.0/24` | `192.168.6.1` (R4 G0/0.60) |
| Branch 2 | 70 | ENGINEERING | `192.168.7.0/24` | `192.168.7.1` (R6 G0/0.70) |
| Branch 2 | 80 | FINANCE | `192.168.8.0/24` | `192.168.8.1` (R6 G0/0.80) |
| Branch 2 | 90 | GUEST | `192.168.9.0/24` | `192.168.9.1` (R6 G0/0.90) |

---

## Routing design

- **HQ (R1–R2):** OSPF process 1, Area 0. R1 advertises `192.168.100.0/24`; R2 advertises the three HQ VLANs plus the inter-router link.
- **Branch 1 (R3–R4):** RIPv2 with `no auto-summary`.
- **Branch 2 (R5–R6):** EIGRP AS 100 with `no auto-summary`.
- **Between sites:** each LAN router defaults to its Edge router, each Edge router defaults to R0, and R0 holds static routes to all nine VLAN networks through the correct Edge router. No redistribution is used, so each site's protocol stays local while end-to-end reachability works through the default/static path.

## Security

- **Port Security** on every PC port (Fa0/1–3 on each switch): maximum 1 MAC, sticky learning, `violation shutdown`. A live test with a changed MAC put the port into `err-disabled` (Secure-shutdown, violation count 1), and it recovered with `shutdown` / `no shutdown`.
- **ACL 101** (extended, applied outbound on R6 `GigabitEthernet0/0.70`):
  - `deny icmp host 192.168.1.10 192.168.7.0 0.0.0.255 echo`
  - `permit ip any any`
  - Only the static HQ Administration host is blocked from pinging Engineering; every other host still can.

---

## Repository layout

```text
configs/              one ready-to-paste configuration file per device (R0–R6, SW1–SW6)
screenshots/          topology diagram and live verification captures
topology.pkt          Cisco Packet Tracer simulation file (Packet Tracer 9.2.0.0470)
Network_Report.pdf    project report
README.md            this file
```

---

## Rebuild it in Cisco Packet Tracer

1. **Place the devices:** 7x `2911` routers (R0–R6), 6x `2960` switches (SW1–SW6), and 18 PCs (6 per site).
2. **Cable the topology:** router–router and switch–switch links use Copper Cross-Over; router–switch and PC–switch links use Copper Straight-Through. Each LAN router trunks to the first switch of its site, the two switches join with two links (Fa0/23–24) forming the EtherChannel, and PCs connect to Fa0/1–3 (one PC per VLAN on each switch).
3. **Configure the switches first:** paste each `SW*.cfg` into its switch CLI.
4. **Configure the routers:** paste each `R*.cfg` into its router CLI (core R0, Edge R1/R3/R5, LAN R2/R4/R6).
5. **Address the PCs:** set HQ Administration PC1 statically to `192.168.1.10/24`, gateway `192.168.1.1`; leave every other PC on DHCP.
6. **Warm up before testing:** use Fast Forward Time and repeat the first ping/PDU — the first packet commonly fails while ARP resolves, then succeeds.

---

## Verification checklist

| Test | Command / Action | Expected Result |
| :--- | :--- | :--- |
| **EtherChannel** | `show etherchannel summary` on SW1–SW6 | `Po1(SU) LACP` with `Fa0/23(P) Fa0/24(P)` on every switch |
| **Trunks** | `show interfaces trunk` | Trunks forwarding only the local site's VLANs |
| **VLANs** | `show vlan brief` | The site's three VLANs active with PC ports assigned |
| **Port Security** | `show port-security` | Fa0/1–3 Secure-up, violation mode Shutdown |
| **DHCP** | `show ip dhcp binding` on R2/R4/R6 | Leases from `.21` upward in every VLAN |
| **OSPF** | `show ip ospf neighbor` on R1/R2 | Neighbor state FULL |
| **RIPv2** | `show ip route rip` on R3 | Branch 1 VLANs learned via R4 |
| **EIGRP** | `show ip eigrp neighbors` on R5/R6 | Adjacency up, Branch 2 VLANs learned |
| **End-to-end** | Simple PDU from every PC to another site | All succeed after warm-up (21 of 22 in the recorded test) |
| **ACL** | Ping Engineering from `192.168.1.10`, then from another HQ PC | Blocked for `.10` only; the other PC succeeds |

![All-devices PDU test](screenshots/all-devices-pdu-test.jpg)

> *Recorded all-devices test: every PC reached another site; the single failure is the intended ACL block from 192.168.1.10 to Engineering.*

---

## Notes

- The `.pkt` file was built and verified live in **Cisco Packet Tracer 9.2.0.0470**; older Packet Tracer versions may refuse to open it.
- First pings/PDUs can fail once from ARP/STP convergence — refire the same test before judging connectivity.
- Ping an actual Engineering PC (not the `192.168.7.1` gateway) when testing the ACL, since traffic to the router itself bypasses the outbound ACL.
