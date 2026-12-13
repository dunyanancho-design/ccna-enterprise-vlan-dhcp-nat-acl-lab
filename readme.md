# CCNA Multi-VLAN, DHCP Relay, Static Routing, Static NAT & ACL Lab

แล็บจำลองระบบเครือข่ายองค์กรบน **Cisco Packet Tracer** ใช้เราเตอร์ **Cisco 2911** (`R1-WAN`, `R2`, `R3`) ร่วมกับโมดูลสวิตช์ `HWIC-4ESW` เพื่อฝึกตั้งค่า **VLANs (10, 11, 20, 21, 30, 40)**, **Centralized DHCP + DHCP Relay (`ip helper-address`)**, **Static/Default Routing**, **Port Forwarding (Static NAT)** และ **Access Control Lists (ACL)** สำหรับทบทวนเตรียมสอบ CCNA และแนบพอร์ตโฟลิโอใน Resume

> **คำเตือนด้านความปลอดภัย (Security Notice for Production):** แล็บนี้จัดทำขึ้นเพื่อ **การทดสอบและศึกษาการทำงานของ Port Forwarding (Static NAT) และ ACL** เท่านั้น ในระบบงานจริง **ไม่ควรเปิดพอร์ตของ NVR/กล้องวงจรปิด หรือระบบภายในสู่เครือข่ายสาธารณะโดยตรง** ควรใช้งาน **VPN** (เช่น Site-to-Site VPN หรือ Client-to-Site VPN) และจำกัดสิทธิ์การเข้าถึงให้เหมาะสมเพื่อลดความเสี่ยงด้านความปลอดภัย

📄 **เอกสารคู่มือฉบับเต็ม & สรุปทบทวนสอบ CCNA:** [docs/CCNA_Lab_Config_Guide.pdf](docs/CCNA_Lab_Config_Guide.pdf)

---

## 1. ตารางกำหนด IP Address และ VLAN (IP Addressing Scheme)

| อุปกรณ์ | อินเทอร์เฟซ / VLAN | IP Address / Prefix | บทบาทและรายละเอียด |
| :--- | :--- | :--- | :--- |
| **R1-WAN** | `GigabitEthernet0/0` | `203.0.113.2/30` | WAN Uplink (`ip nat outside`) |
| **R1-WAN** | `GigabitEthernet0/1` | `10.0.12.1/30` | Link เชื่อม R2 (`ip nat inside`, ACL `LAB_TEST_ACL` `in`) |
| **R1-WAN** | `GigabitEthernet0/2` | `10.0.13.1/30` | Link เชื่อม R3 (`ip nat inside`) |
| **R2** | `GigabitEthernet0/1` / `0/0` | `10.0.12.2/30`, `10.0.23.1/30` | Link เชื่อม R1-WAN และ R3 |
| **R2** | `Vlan20` / `Vlan21` | `192.168.20.1/24`, `192.168.21.1/24` | SVI Gateway & DHCP Relay (`helper: 10.0.12.1`) |
| **R2** | `Vlan30` (`CCTV_NVR`) | `192.168.30.1/24` | SVI Gateway กล้อง/NVR (NVR Static `.30.10`, Relay `10.0.12.1`) |
| **R3** | `GigabitEthernet0/2` / `0/0` | `10.0.13.2/30`, `10.0.23.2/30` | Link เชื่อม R1-WAN และ R2 |
| **R3** | `Vlan10` / `Vlan11` | `192.168.10.1/24`, `192.168.11.1/24` | SVI Gateway & DHCP Relay (`helper: 10.0.13.1`) |
| **R3** | `Vlan40` (`SERVER_NAS_WEB`) | `192.168.40.1/24` | SVI Gateway Web Server / NAS (Static `.40.10`, Relay `10.0.13.1`) |

---

## 2. สรุป Port Forwarding (Static NAT) และ ACL ที่ทดสอบบน R1-WAN

* **Web Server (`192.168.40.10:80`):** Forward พอร์ต TCP `80` จาก `203.0.113.2:80`
* **NVR (`192.168.30.10:8000`):** Forward พอร์ต TCP `8000` จาก `203.0.113.2:8000`
* **ACL (`LAB_TEST_ACL`):** ทดสอบกั้นทราฟฟิกจาก `192.168.30.0/24` ไปยัง `192.168.40.0/24` (`deny ip ... log`) และอนุญาตทราฟฟิกอื่น (`permit ip any any`)

---

## 3. โครงสร้างไฟล์ใน Repository

```text
ccna-vlan-dhcp-relay-static-routing/
├── README.md
├── docs/
│   └── CCNA_Lab_Config_Guide.pdf
├── packet-tracer/
│   └── topology_lab.pkt
└── configs/
    ├── r1_wan_running_configuration.txt
    ├── r2_running_configuration.txt
    └── r3_running_configuration.txt
```