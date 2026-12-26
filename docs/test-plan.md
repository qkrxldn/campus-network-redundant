# Test Plan & Failover Verification Results

All tests were performed in **Cisco Packet Tracer** (simulated environment).  
Topology: 2 Multilayer core switches (`3560-24PS`), 2 Dual-homed access switches (`2960`), 2 Edge routers (`2911`), 1 Simulated ISP (`2911`), and 4 PCs.

---

## 1. Normal Operation Tests (`T1–T5`)

| ID | Test Case | Expected Result | Observed Result | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T1** | Split-Scope DHCP | Each PC receives an IP in its own VLAN, Gateway `.1` (HSRP VIP), and DNS `8.8.8.8` | `PC-SALES`: `192.168.10.11` (from `.2`), `PC-IT`: `192.168.20.11` (from `.2`), `PC-HR`: `192.168.30.101` (from `.3`), `PC-GUEST`: `192.168.40.101` (from `.3`) | Pass | `images/08-pc-sales-test.png` |
| **T2** | Inter-VLAN Routing | `PC-SALES` can ping `PC-IT` (`192.168.20.11`) | `4/4` replies (`0% loss`) | Pass | `images/08-pc-sales-test.png` |
| **T3** | Internet & PAT (NAT Overload) | All departments can ping `8.8.8.8`, and NAT translations appear on `R1`/`R2` | `4/4` replies (`0% loss`); ICMP translations verified on `R1` (`203.0.113.2`) and `R2` (`203.0.113.6`) | Pass | `images/04-r1-ospf-nat.png`, `images/05-r2-ospf-nat.png` |
| **T4** | Control Plane (HSRP, Rapid PVST+, OSPF) | `CORE1` is HSRP Active and STP Root; `CORE2` is Standby; OSPF is `FULL` across all pairs; access switches block `Fa0/24` | HSRP `Active`/`Standby` across `Vl10–Vl40`; OSPF `FULL` on `Fa0/2` and `Fa0/24`; `CORE2 Gi0/1` is `Root FWD 4`; `SW-F1`/`SW-F2` use `Fa0/23` (`Root FWD 19`) and block `Fa0/24` (`Altn BLK 19`) | Pass | `images/02-core1-status.png`, `images/03-core2-status.png`, `images/06-sw-f1-stp.png`, `images/07-sw-f2-stp.png` |
| **T5** | Guest VLAN Isolation ACL | `PC-GUEST` can reach the internet (`8.8.8.8`) but cannot access internal VLANs | `ping 192.168.10.11` returned `Destination host unreachable` (`100% loss` from `192.168.40.2`); `ping 8.8.8.8` returned `4/4` replies (`0% loss`) | Pass | `images/09-pc-guest-acl.png` |

---

## 2. Failover Tests (`F1–F5`)

> **Note:** A continuous `ping -t 8.8.8.8` was kept running on `PC-SALES` while shutting down ports/links one case at a time. Packet loss and convergence timings reflect Cisco Packet Tracer simulation results and may differ on physical hardware.

| ID | Failure Scenario | Method | Expected Result | Observed Result | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **F1** | `CORE1` failure | `shutdown` on `CORE1` ports (`Fa0/1–3`, `Fa0/24`, `Gi0/1`) | `CORE2` takes over as HSRP `Active` for all VLANs and `PC-SALES` regains internet access | `CORE2` transitioned to `Active` across `Vl10–Vl40` (`Standby: unknown`); `PC-SALES` lost 1 ping (`Request timed out.`) before resuming `Reply from 8.8.8.8` | Pass | `images/10-failover-core1.png` |
| **F2** | `R1` failure | `shutdown` on `R1` (`Gi0/0`, `Gi0/1`) | Outbound traffic fails over to `R2` (`203.0.113.6`) | `R2` showed ICMP NAT translations from `192.168.10.11` to `203.0.113.6`, and `PC-SALES` kept pinging `8.8.8.8` continuously | Pass | `images/11-failover-r1.png` |
| **F3** | Primary uplink `SW-F1 Fa0/23` failure | `shutdown` on `SW-F1` (`Fa0/23`) | `SW-F1` transitions `Fa0/24` from `Altn BLK` to `Root FWD` | `SW-F1` `show spanning-tree vlan 10` showed `Fa0/24` as `Root FWD 19`, and `PC-SALES` kept pinging `8.8.8.8` | Pass | `images/12-failover-uplink.png` |
| **F4** | Core-to-Core L2 trunk (`Gi0/1`) failure | `shutdown` on `CORE1` (`Gi0/1`) | No split-brain; `CORE1` stays `Active` and `CORE2` stays `Standby` | Both switches maintained `Active`/`Standby` across `Vl10–Vl40`, and OSPF over L3 link `Fa0/2` remained `FULL` | Pass | `images/13-failover-core-link.png` |
| **F5** | Full `SW-F1` failure (SPOF) | `shutdown` on `SW-F1` (`Fa0/1–2`, `Fa0/23–24`) | `PC-SALES` loses connectivity (access switch is a SPOF), while other floors keep working | `PC-SALES` lost `4/4` pings (`100% loss`), while `PC-IT` on `SW-F2` still reached `8.8.8.8` (`3/4 received`, first packet dropped due to ARP) | Pass (SPOF confirmed) | `images/14-failover-sw-f1-spof.png` |