# Multi-Zone Enterprise Network Simulation

การออกแบบและจำลองเครือข่ายองค์กรแบบแบ่ง Zone บน Cisco Packet Tracer โดยใช้ Extended ACL บน Router ที่ทำหน้าที่เป็น Firewall เพื่อควบคุมสิทธิ์การเข้าถึงระหว่าง Zone

**เทคโนโลยีที่ใช้:** Cisco Packet Tracer, Network Segmentation, VLAN, Extended ACL, SSH, DNS, HTTP, Syslog

## Network Architecture

เครือข่ายแบ่งเป็น 5 Zone เพื่อแยกบริการและจำกัดขอบเขตความเสี่ยง

| Zone | Network | อุปกรณ์และหน้าที่ |
| :--- | :--- | :--- |
| ISP / Guest | - | จำลองผู้ใช้ภายนอก เชื่อมต่อผ่าน `FW2` |
| DMZ | `172.16.10.0/28` | Mail Server (`.2`), Web Server (`.3`), DNS Server (`.4`) |
| Management | `172.16.20.0/28` | Admin PC (`.2`), Log Server (`.3`) |
| Department | `192.168.0.0/24` | VLAN 10 (`.0/27`), VLAN 20 (`.32/27`), VLAN 30 (`.64/27`) ผ่าน Multilayer Switch `MSW2` |
| Database | `172.16.30.0/28` | Database Server (`.2`) แยก Zone และคัดกรอง Traffic ด้วย `FWDB` |

## Access Control Policy

### FW2: Perimeter Firewall

| ACL | Interface (Inbound) | Policy |
| :--- | :--- | :--- |
| `ACL_ISP_IN` | G0/2 | ภายนอกเข้าถึงได้เฉพาะ HTTP/HTTPS (Web), DNS 53 TCP/UDP และ SMTP 25/587 (Mail) ใน DMZ ส่วนอื่น `deny ip any any` |
| `ACL_MGMT_IN` | G0/1 | Admin (`172.16.20.2`) ใช้ SSH และ Ping ไปยังอุปกรณ์เครือข่ายและ Zone ต่าง ๆ รวมถึงเข้าถึง DNS และ Web Server ใน DMZ |

### FW1: Internal / DMZ Firewall

| ACL | Interface (Inbound) | Policy |
| :--- | :--- | :--- |
| `ACL_DEPT_IN` | G0/2 | พนักงานเข้าถึง Web, DNS และ Mail (25/587/110/143) ได้ ส่ง Return Traffic (`echo-reply`, `established`) กลับไปยัง Admin ได้ บล็อก SSH ไป DMZ และการเข้าถึง Database/Management Zone |
| `ACL_DMZ_IN` | G0/0 | Web Server เชื่อมต่อ Database (TCP 5432), DMZ ส่ง Syslog (UDP 514) ไป Log Server, อนุญาต DNS Reply และ Return Traffic ไปยัง Admin บล็อก SSH จาก DMZ ไป Database Zone |

### FWDB: Database Firewall

| ACL | Interface (Inbound) | Policy |
| :--- | :--- | :--- |
| `ACL_TO_DB_IN` | G0/1 | เฉพาะ Web Server เข้าถึง TCP 5432 และเฉพาะ Admin ใช้ SSH และ Ping ได้ |
| `ACL_FROM_DB_IN` | G0/0 | Database ส่ง Syslog ไป Log Server และตอบกลับ Admin ได้เฉพาะ `established` TCP และ `echo-reply` |

## Verification & Test Results

| Source | Test Case | ก่อนใช้ ACL | หลังใช้ ACL |
| :--- | :--- | :---: | :---: |
| Guest | Ping ไปยัง DMZ, Management, VLAN, Database | ผ่าน | บล็อก (100% loss) |
| Guest | SSH ไปยัง Router / Multilayer Switch | ผ่าน | บล็อก (Timed out) |
| Guest | เข้าเว็บ `http://172.16.10.3` และ `http://booking` | - | ผ่าน |
| Admin | Ping ไปยัง DMZ, Database, VLAN 10/20/30 | - | ผ่าน |
| Admin | เข้าเว็บ `http://booking` และ `nslookup booking` | - | ผ่าน (`172.16.10.3`) |
| Admin | SSH ไปยัง `FW1`, `FW2`, `FWDB`, `MSW2` | - | ผ่าน |
| Department | Ping ไปยัง DMZ, Management, Database | - | บล็อก (100% loss) |
| Department | SSH ไปยังอุปกรณ์เครือข่าย | ผ่าน | บล็อก |

หมายเหตุ: เครื่องหมาย `-` คือไม่มีผลการทดสอบในขั้นตอนนั้น

## Limitations

- **Human Error จากทิศทางและลำดับของ Rule:** ACL เป็นแบบ Stateless จึงต้องเขียน Rule รองรับทั้งขาไปและขากลับ (เช่น `established`) หากตกหล่นจะเชื่อมต่อไม่สำเร็จ
- **Scale ได้ยาก:** เมื่อ Node หรือผู้ดูแลเพิ่มขึ้น ต้องตามแก้ Rule บนหลายอุปกรณ์ และการรวบ Rule เป็นระดับ Subnet อาจเปิดสิทธิ์กว้างเกินจำเป็น
- **ข้อจำกัดของ Cisco Packet Tracer:** ทดสอบ SSH เข้า Server โดยตรงไม่ได้ และการตั้งค่ากับทดสอบด้วยมือผ่าน CLI/GUI ใช้เวลานาน

## Future Improvements

- ใช้ Stateful Firewall เพื่อ Track Session และลดความซับซ้อนของ Rule ขากลับ
- ป้องกัน IP Spoofing โดยเพิ่ม Rule `deny` ช่วง IP ภายในองค์กรไว้บนสุดของ Inbound ACL ฝั่ง ISP บน `FW2`
- ทำ Automated Testing เพื่อตรวจสอบผลลัพธ์เทียบกับ Policy
- ใช้ DHCP ใน Subnet ที่เหมาะสม เพื่อลดความผิดพลาดจากการกำหนด Static IP
- ทดสอบ Log Server ให้ครบทั้งการรับ-ส่งและวิเคราะห์ Log จริง
