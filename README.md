# Redundant Campus Network (Cisco Packet Tracer)

A small 2-floor, 4-department enterprise campus network lab built in Cisco Packet Tracer. Designed with no single point of failure (SPOF) at the Core and Edge layers using 2 multilayer switches (HSRP + Rapid PVST+ + split-scope DHCP) and 2 edge routers (OSPF + PAT).

This project was built to practice redundant network design and verify real failover behavior when devices or links go down.

## Devices (11 total)

| Role | Device Name | Packet Tracer Model | Qty |
| :--- | :--- | :--- | :--- |
| Core / Distribution | `CORE1`, `CORE2` | 3560-24PS | 2 |
| Access | `SW-F1`, `SW-F2` | 2960 | 2 |
| Edge / ISP | `R1`, `R2`, `ISP` | 2911 | 3 |
| End Device | `PC-SALES`, `PC-HR`, `PC-IT`, `PC-GUEST` | PC | 4 |

## Topology & IP Plan

![Topology](images/01-topology.png)

### VLAN & IP Table

| Department | Floor | VLAN | Network | HSRP VIP (Gateway) | CORE1 | CORE2 | DHCP Range |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SALES | 1 | 10 | `192.168.10.0/24` | `192.168.10.1` | `.2` | `.3` | CORE1 `.11-.100` / CORE2 `.101-.200` |
| IT | 2 | 20 | `192.168.20.0/24` | `192.168.20.1` | `.2` | `.3` | CORE1 `.11-.100` / CORE2 `.101-.200` |
| HR | 1 | 30 | `192.168.30.0/24` | `192.168.30.1` | `.2` | `.3` | CORE1 `.11-.100` / CORE2 `.101-.200` |
| GUEST | 2 | 40 | `192.168.40.0/24` | `192.168.40.1` | `.2` | `.3` | CORE1 `.11-.100` / CORE2 `.101-.200` |

* All DHCP pools assign the HSRP VIP (`.1`) as `default-router` and `8.8.8.8` as `dns-server`
* OSPF Router IDs: `CORE1 = 1.1.1.1`, `CORE2 = 1.1.1.2`, `R1 = 2.2.2.1`, `R2 = 2.2.2.2`

### Cabling

| Source | Port | Destination | Port | Description / Network |
| :--- | :--- | :--- | :--- | :--- |
| `PC-SALES` | `Fa0` | `SW-F1` | `Fa0/1` | Access VLAN 10 (`portfast`) |
| `PC-HR` | `Fa0` | `SW-F1` | `Fa0/2` | Access VLAN 30 (`portfast`) |
| `PC-IT` | `Fa0` | `SW-F2` | `Fa0/1` | Access VLAN 20 (`portfast`) |
| `PC-GUEST` | `Fa0` | `SW-F2` | `Fa0/2` | Access VLAN 40 (`portfast`) |
| `CORE1` | `Gi0/1` | `CORE2` | `Gi0/1` | L2 Trunk (1 Gbps, Cost 4) |
| `CORE1` | `Fa0/2` | `CORE2` | `Fa0/2` | Routed `10.0.1.0/30` (`.1` / `.2`) |
| `SW-F1` | `Fa0/23` | `CORE1` | `Fa0/1` | Primary Uplink (Trunk, Cost 19) |
| `SW-F1` | `Fa0/24` | `CORE2` | `Fa0/1` | Backup Uplink (`Altn BLK`) |
| `SW-F2` | `Fa0/23` | `CORE1` | `Fa0/3` | Primary Uplink (Trunk, Cost 19) |
| `SW-F2` | `Fa0/24` | `CORE2` | `Fa0/3` | Backup Uplink (`Altn BLK`) |
| `CORE1` | `Fa0/24` | `R1` | `Gi0/0` | Routed `10.0.0.0/30` (`.1` / `.2`) |
| `CORE2` | `Fa0/24` | `R2` | `Gi0/0` | Routed `10.0.0.4/30` (`.5` / `.6`) |
| `R1` | `Gi0/1` | `ISP` | `Gi0/0` | `203.0.113.0/30` (R1 `.2`, ISP `.1`) |
| `R2` | `Gi0/1` | `ISP` | `Gi0/1` | `203.0.113.4/30` (R2 `.6`, ISP `.5`) |
| `ISP` | `Lo0` | - | - | `8.8.8.8/32` (Simulated Internet) |

## Design

* **Access Layer (`SW-F1`, `SW-F2`):** Dual-homed to both `CORE1` and `CORE2` via `Fa0/23–24`, running `rapid-pvst` with `portfast` enabled on PC-facing ports only.
* **Core Layer (`CORE1`, `CORE2`):** `ip routing` enabled with per-VLAN HSRP groups (`10/20/30/40`). `CORE1` is Active (`priority 110`, `preempt`) and STP Root Bridge (`priority 24576`) to align L2 and L3 forwarding. `CORE2` is Standby (`priority 100`, `preempt`) with STP `priority 28672`.
* **Core-to-Core Trunk (`Gi0/1`):** Uses a 1 Gbps trunk so HSRP hellos traverse L2 between cores (preventing split-brain) and provides STP Cost `4`, ensuring the backup links (`Fa0/24`, Cost `19`) are blocked on the Access switches.
* **DHCP:** Split-scope ranges prevent IP conflicts (`CORE1`: `.11-.100`, `CORE2`: `.101-.200`). If one core fails, the other continues leasing IPs.
* **Edge & Routing (`R1`, `R2`, `ISP`):** OSPF Area 0 runs across all 4 L3 devices. Both cores set `passive-interface default` and enable OSPF only on `Fa0/2` and `Fa0/24`. `R1`/`R2` hold default routes to `ISP`, advertise them via `default-information originate`, and perform PAT (`overload`).
* **Guest Isolation:** Extended ACL `GUEST_RESTRICT` applied inbound (`in`) on `Vlan40` of both `CORE1` and `CORE2` blocks `192.168.40.0/24` from reaching VLANs 10, 20, and 30 while still allowing internet access (`8.8.8.8`).

## How to Run

1. Open `campus-network-redundant.pkt` in Cisco Packet Tracer.
2. Click **Fast Forward Time** 1–2 times so Rapid PVST+, HSRP, and OSPF converge.
3. Run the verification tests from each PC's Command Prompt as listed below.

## Verification Results (T1–T5)

See [`docs/test-plan.md`](docs/test-plan.md) for full details.

| ID | Test Case | Observed Result | Status |
| :--- | :--- | :--- | :--- |
| **T1** | DHCP & VIP Gateway | All PCs received VLAN IP, Gateway `.1`, DNS `8.8.8.8` (`SALES`: `.10.11` from `.2`, `IT`: `.20.11` from `.2`, `HR`: `.30.101` from `.3`, `GUEST`: `.40.101` from `.3`) | Pass |
| **T2** | Inter-VLAN Routing | `PC-SALES` `ping 192.168.20.11` (`PC-IT`) succeeded 4/4 (`0% loss`) | Pass |
| **T3** | Internet & PAT | `PC-SALES` `ping 8.8.8.8` succeeded 4/4 (`0% loss`), NAT translations seen on both `R1` (`203.0.113.2`) and `R2` (`203.0.113.6`) | Pass |
| **T4** | Control Plane (HSRP / STP / OSPF) | `CORE1` Active + STP Root, `CORE2` Standby (`Gi0/1` `Root FWD 4`), OSPF `FULL` on all neighbors, `SW-F1`/`SW-F2` block `Fa0/24` (`Altn BLK`) | Pass |
| **T5** | Guest ACL | `PC-GUEST` `ping 192.168.10.11` blocked (`Destination host unreachable`, `100% loss` from `192.168.40.2`), `ping 8.8.8.8` succeeded 4/4 (`0% loss`) | Pass |

### Normal Operation Screenshots

**CORE1 (HSRP Active, OSPF FULL, STP Root)**

![CORE1 Status](images/02-core1-status.png)

**CORE2 (HSRP Standby, OSPF FULL, Gi0/1 Root FWD)**

![CORE2 Status](images/03-core2-status.png)

**R1 & R2 (OSPF Neighbor, Routing Table, NAT Translations)**
![R1 OSPF NAT](images/04-r1-ospf-nat.png)
![R2 OSPF NAT](images/05-r2-ospf-nat.png)

**SW-F1 & SW-F2 (Trunk & Rapid PVST+ VLAN 10)**

![SW-F1 STP](images/06-sw-f1-stp.png)
![SW-F2 STP](images/07-sw-f2-stp.png)

**PC-SALES (ipconfig, Inter-VLAN ping, Internet ping)**

![PC-SALES Test](images/08-pc-sales-test.png)

**PC-GUEST (Guest ACL Test)**

![PC-GUEST ACL](images/09-pc-guest-acl.png)

## Failover Verification (F1–F5)

Tested in **Cisco Packet Tracer** by running continuous `ping -t 8.8.8.8` from `PC-SALES` while shutting down interfaces/links one by one (convergence times in Packet Tracer differ from physical hardware).

| ID | Failure Scenario | Observed Behavior | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **F1** | `CORE1` down | `CORE2` took over as `Active` on `Vl10–40`; `PC-SALES` dropped only 1 ping (`Request timed out.`) then recovered | Pass | `images/10-failover-core1.png` |
| **F2** | `R1` down | Traffic rerouted via `R2` (`show ip nat translations` showed `203.0.113.6`); `PC-SALES` kept reaching `8.8.8.8` | Pass | `images/11-failover-r1.png` |
| **F3** | `SW-F1 Fa0/23` down | `Fa0/24` transitioned from `Altn BLK` to `Root FWD 19`; `PC-SALES` stayed online | Pass | `images/12-failover-uplink.png` |
| **F4** | `CORE1 Gi0/1` down | No split-brain; `CORE1` remained `Active` and `CORE2` remained `Standby` (`Fa0/2` OSPF stayed `FULL`) | Pass | `images/13-failover-core-link.png` |
| **F5** | `SW-F1` down (SPOF) | `PC-SALES` lost connectivity (`100% loss`, Access switch remains a SPOF), while `PC-IT` on `SW-F2` kept reaching `8.8.8.8` | Pass | `images/14-failover-sw-f1-spof.png` |

**F1: CORE1 Down**
![Failover CORE1](images/10-failover-core1.png)

**F2: R1 Down**
![Failover R1](images/11-failover-r1.png)

**F3: SW-F1 Fa0/23 Down**
![Failover Uplink](images/12-failover-uplink.png)

**F4: CORE1 Gi0/1 Down (Split-Brain Check)**
![Failover Core Link](images/13-failover-core-link.png)

**F5: SW-F1 Down (Access SPOF)**
![Failover SW-F1 SPOF](images/14-failover-sw-f1-spof.png)

## Repository Structure

```text
campus-network-redundant/
├── README.md
├── campus-network-redundant.pkt
├── configs/
│   ├── CORE1.txt
│   ├── CORE2.txt
│   ├── ISP.txt
│   ├── R1.txt
│   ├── R2.txt
│   ├── SW-F1.txt
│   └── SW-F2.txt
├── docs/
│   └── test-plan.md
└── images/
    ├── 01-topology.png
    ├── 02-core1-status.png
    ├── 03-core2-status.png
    ├── 04-r1-ospf-nat.png
    ├── 05-r2-ospf-nat.png
    ├── 06-sw-f1-stp.png
    ├── 07-sw-f2-stp.png
    ├── 08-pc-sales-test.png
    ├── 09-pc-guest-acl.png
    ├── 10-failover-core1.png
    ├── 11-failover-r1.png
    ├── 12-failover-uplink.png
    ├── 13-failover-core-link.png
    └── 14-failover-sw-f1-spof.png
```

## Known Limitations & Next Steps

This lab focuses on basic redundancy and failover (`T1–T5`, `F1–F5`). A few limitations remain as areas to learn and improve next:

* **Access Switch SPOF:** `SW-F1` and `SW-F2` are single switches, so if one fails, PCs connected to it lose connectivity.
* **Single Links Between Cores:** `Gi0/1` (Trunk) and `Fa0/2` (Routed L3) are single links. Adding redundant links (`EtherChannel`) would improve resilience.
* **Single Simulated ISP:** Both `R1` and `R2` connect to the same `ISP` router in this lab.
* **Guest ACL Scope:** `GUEST_RESTRICT` currently blocks VLANs 10, 20, and 30 only, not the `10.0.x.x` link subnets.
* **Basic Security Not Added Yet:** Passwords (`enable secret`), `SSH`, and shutting down unused ports are not configured yet.