# Test Plan & Failover Verification Results

การทดสอบทั้งหมดทำใน **Cisco Packet Tracer** (สภาพแวดล้อมจำลอง)  
Topology: Multilayer core switches 2 ตัว (`3560-24PS`), Dual-homed access switches 2 ตัว (`2960`), Edge routers 2 ตัว (`2911`), Simulated ISP 1 ตัว (`2911`) และ PC 4 เครื่อง

---

## 1. ผลการทดสอบปกติ (`T1–T5`)

| รหัส | รายการทดสอบ | ผลที่คาดหวัง | ผลที่เห็นจริง | สถานะ | รูปหลักฐาน |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T1** | DHCP แบบแบ่งช่วง (split-scope) | PC ทุกเครื่องได้ IP ใน VLAN ของตัวเอง, Gateway `.1` (HSRP VIP) และ DNS `8.8.8.8` | `PC-SALES`: `192.168.10.11` (จาก `.2`), `PC-IT`: `192.168.20.11` (จาก `.2`), `PC-HR`: `192.168.30.101` (จาก `.3`), `PC-GUEST`: `192.168.40.101` (จาก `.3`) | ผ่าน | `images/08-pc-sales-test.png` |
| **T2** | Inter-VLAN Routing | `PC-SALES` ping ข้ามไปหา `PC-IT` (`192.168.20.11`) ได้ | ตอบกลับ `4/4` (`0% loss`) | ผ่าน | `images/08-pc-sales-test.png` |
| **T3** | Internet & PAT (NAT Overload) | ทุกแผนก ping `8.8.8.8` ได้ และเห็น NAT translation บน `R1`/`R2` | ตอบกลับ `4/4` (`0% loss`); พบรายการ ICMP แปลงที่อยู่บน `R1` (`203.0.113.2`) และ `R2` (`203.0.113.6`) | ผ่าน | `images/04-r1-ospf-nat.png`, `images/05-r2-ospf-nat.png` |
| **T4** | Control Plane (HSRP, Rapid PVST+, OSPF) | `CORE1` เป็น HSRP Active และ STP Root; `CORE2` เป็น Standby; OSPF `FULL` ครบทุกคู่; Access switch บล็อก `Fa0/24` | HSRP `Active`/`Standby` ครบ `Vl10–Vl40`; OSPF `FULL` บน `Fa0/2` และ `Fa0/24`; `CORE2 Gi0/1` เป็น `Root FWD 4`; `SW-F1`/`SW-F2` ใช้ `Fa0/23` (`Root FWD 19`) และบล็อก `Fa0/24` (`Altn BLK 19`) | ผ่าน | `images/02-core1-status.png`, `images/03-core2-status.png`, `images/06-sw-f1-stp.png`, `images/07-sw-f2-stp.png` |
| **T5** | Guest VLAN Isolation ACL | `PC-GUEST` ออกเน็ต (`8.8.8.8`) ได้ แต่เข้า VLAN ภายในไม่ได้ | `ping 192.168.10.11` ขึ้น `Destination host unreachable` (`100% loss` จาก `192.168.40.2`); `ping 8.8.8.8` ตอบกลับ `4/4` (`0% loss`) | ผ่าน | `images/09-pc-guest-acl.png` |

---

## 2. ผลการทดสอบ Failover (`F1–F5`)

> **หมายเหตุ:** เปิด `ping -t 8.8.8.8` ค้างไว้บน `PC-SALES` ระหว่างปิดพอร์ต/ลิงก์ทีละเคส ตัวเลขและการตัดสลับเป็นผลในโปรแกรมจำลอง Cisco Packet Tracer ซึ่งอาจต่างจากอุปกรณ์จริง

| รหัส | เหตุการณ์ทดสอบ | วิธีทำ | ผลที่คาดหวัง | ผลที่เห็นจริง | สถานะ | รูปหลักฐาน |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **F1** | `CORE1` ล่ม | สั่ง `shutdown` บนพอร์ต `CORE1` (`Fa0/1–3`, `Fa0/24`, `Gi0/1`) | `CORE2` ขึ้นเป็น HSRP `Active` ทุก VLAN และ `PC-SALES` กลับมาออกเน็ตได้ | `CORE2` พลิกขึ้นเป็น `Active` ครบ `Vl10–Vl40` (`Standby: unknown`); `PC-SALES` หลุด `Request timed out.` 1 ครั้งแล้วกลับมา `Reply from 8.8.8.8` ปกติ | ผ่าน | `images/10-failover-core1.png` |
| **F2** | `R1` ล่ม | สั่ง `shutdown` บน `R1` (`Gi0/0`, `Gi0/1`) | ทราฟฟิกออกอินเทอร์เน็ตผ่าน `R2` (`203.0.113.6`) แทน | `R2` แสดงรายการ ICMP NAT จาก `192.168.10.11` ออกเป็น `203.0.113.6` และ `PC-SALES` ยัง ping `8.8.8.8` ได้ต่อเนื่อง | ผ่าน | `images/11-failover-r1.png` |
| **F3** | Uplink หลัก `SW-F1 Fa0/23` ล่ม | สั่ง `shutdown` บน `SW-F1` (`Fa0/23`) | `SW-F1` เปิด `Fa0/24` จาก `Altn BLK` เป็น `Root FWD` | `SW-F1` `show spanning-tree vlan 10` แสดง `Fa0/24` เปลี่ยนเป็น `Root FWD 19` และ `PC-SALES` ยัง ping `8.8.8.8` ได้ | ผ่าน | `images/12-failover-uplink.png` |
| **F4** | Core-to-Core L2 Trunk (`Gi0/1`) ล่ม | สั่ง `shutdown` บน `CORE1` (`Gi0/1`) | ไม่เกิด split-brain; `CORE1` ยังเป็น `Active` และ `CORE2` ยังเป็น `Standby` | ทั้งสองตัวยังคงสถานะ `Active`/`Standby` ครบ `Vl10–Vl40` โดยลิงก์ L3 `Fa0/2` OSPF ยังเป็น `FULL` | ผ่าน | `images/13-failover-core-link.png` |
| **F5** | `SW-F1` ล่มทั้งตัว (SPOF) | สั่ง `shutdown` บน `SW-F1` (`Fa0/1–2`, `Fa0/23–24`) | `PC-SALES` ดับ (access switch เป็น SPOF) แต่ชั้นอื่นยังใช้งานได้ | `PC-SALES` ดับ `4/4 lost (100% loss)` ส่วน `PC-IT` บน `SW-F2` ยังออก `8.8.8.8` ได้ (`3/4 received`, นัดแรกหลุดจาก ARP) | ผ่าน (ยืนยัน SPOF) | `images/14-failover-sw-f1-spof.png` |