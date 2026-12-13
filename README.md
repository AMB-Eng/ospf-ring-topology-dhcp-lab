# ospf-ring-topology-dhcp-lab
# Single-Area OSPF Ring Topology & Local Networks (DHCP) Implementation Report
# تقرير مشروع: ضبط بروتوكول التوجيه الديناميكي OSPF مع الشبكات المحلية (DHCP)

**Prepared by / إعداد:** عبدالرحمن ماجد البعداني (Abdulrahman Majed Al-Badani)

---

## 1. Project Overview | نظرة عامة على المشروع

**English:**
This project demonstrates the design, configuration, and verification of a **4-Router Ring Topology** (Cisco 2911) utilizing **Single-Area OSPFv2 (Area 0)** alongside **DHCPv4** services. The routers are interconnected via point-to-point serial links using `/30` subnets to provide redundant routing paths, while each router serves an independent `/24` Local Area Network (LAN) with automated IP address assignment for end-user devices.

**العربية:**
يوضح هذا المشروع تصميم وضبط والتحقق من **شبكة حلقية (Ring Topology)** مكونة من أربعة راوترات (Cisco 2911) تعمل ببروتوكول التوجيه الديناميكي **OSPFv2** في منطقة واحدة (**Area 0**) مع خدمة توزيع العناوين التلقائي **DHCPv4**. ترتبط الراوترات فيما بينها عبر منافذ تسلسلية (Serial Links) باستخدام شبكات فرعية `/30` لتوفير مسارات بديلة (Redundancy)، بينما يخدم كل راوتر شبكة محلية مستقلة (LAN) من نوع `/24` تزود الأجهزة الطرفية بالعناوين تلقائياً.

---

## 2. Router-by-Router Configuration Details | تفاصيل الضبط لكل راوتر

### 🔹 First Router (`R1`) | الراوتر الأول (`R1`)
* **LAN & DHCP Configuration | إعدادات الشبكة المحلية و DHCP:**
  * **Interface `GigabitEthernet0/0`:** Assigned IP `192.168.1.1` with subnet mask `255.255.255.0`.
  * **DHCP Pool (`R1`):** Configured for network `192.168.1.0/24` with default gateway `192.168.1.1`.
  * **الشرح:** تم ضبط منفذ الشبكة المحلية بالعنوان `192.168.1.1` وتفعيل مجمع توزيع العناوين للشبكة `192.168.1.0` مع تحديد البوابة الافتراضية `192.168.1.1`.
* **WAN Interconnects | منافذ الربط الخارجية:**
  * **`Serial0/0/0` (to R2):** IP `10.0.0.1/30` (`255.255.255.252`) with `clock rate 2000000`.
  * **`Serial0/0/1` (to R4):** IP `10.0.4.2/30` (`255.255.255.252`).
* **OSPF Routing (`Process ID 1`) | التوجيه الديناميكي OSPF:**
  * Advertised WAN networks `10.0.0.0` and `10.0.4.0` (Wildcard `0.0.0.3`) and LAN network `192.168.1.0` (Wildcard `0.0.0.255`) into **Area 0**.
  * **الشرح:** تم الإعلان عن شبكتي الربط `10.0.0.0` و `10.0.4.0` بقناع Wildcard `0.0.0.3`، بالإضافة إلى الشبكة المحلية `192.168.1.0` بقناع Wildcard `0.0.0.255` ضمن المنطقة الأساسية **Area 0**.

---

### 🔹 Second Router (`R2`) | الراوتر الثاني (`R2`)
* **LAN & DHCP Configuration | إعدادات الشبكة المحلية و DHCP:**
  * **Interface `GigabitEthernet0/0`:** Assigned IP `192.168.5.1` with subnet mask `255.255.255.0`.
  * **DHCP Pool (`R2`):** Configured for network `192.168.5.0/24` with default gateway `192.168.5.1`.
  * **الشرح:** تم ضبط منفذ الشبكة المحلية بالعنوان `192.168.5.1` وتفعيل مجمع توزيع العناوين للشبكة `192.168.5.0` مع تحديد البوابة الافتراضية `192.168.5.1`.
* **WAN Interconnects | منافذ الربط الخارجية:**
  * **`Serial0/0/0` (to R1):** IP `10.0.0.2/30` (`255.255.255.252`).
  * **`Serial0/0/1` (to R3):** IP `10.0.1.1/30` (`255.255.255.252`) with `clock rate 2000000`.
* **OSPF Routing (`Process ID 1`) | التوجيه الديناميكي OSPF:**
  * Advertised WAN networks `10.0.0.0` and `10.0.1.0` (Wildcard `0.0.0.3`) and LAN network `192.168.5.0` (Wildcard `0.0.0.255`) into **Area 0**.
  * **الشرح:** تم الإعلان عن شبكتي الربط `10.0.0.0` و `10.0.1.0` بقناع Wildcard `0.0.0.3`، مع الإعلان عن الشبكة المحلية `192.168.5.0` بقناع Wildcard `0.0.0.255` ضمن **Area 0**.

---

### 🔹 Third Router (`R3`) | الراوتر الثالث (`R3`)
* **LAN & DHCP Configuration | إعدادات الشبكة المحلية و DHCP:**
  * **Interface `GigabitEthernet0/0`:** Assigned IP `192.168.10.1` with subnet mask `255.255.255.0`.
  * **DHCP Pool (`R3`):** Configured for network `192.168.10.0/24` with default gateway `192.168.10.1`.
  * **الشرح:** تم ضبط منفذ الشبكة المحلية بالعنوان `192.168.10.1` وتفعيل مجمع توزيع العناوين للشبكة `192.168.10.0` مع تحديد البوابة الافتراضية `192.168.10.1`.
* **WAN Interconnects | منافذ الربط الخارجية:**
  * **`Serial0/0/0` (to R4):** IP `10.0.3.1/30` (`255.255.255.252`) with `clock rate 2000000`.
  * **`Serial0/0/1` (to R2):** IP `10.0.1.2/30` (`255.255.255.252`).
* **OSPF Routing (`Process ID 1`) | التوجيه الديناميكي OSPF:**
  * Advertised WAN networks `10.0.3.0` and `10.0.1.0` (Wildcard `0.0.0.3`) and LAN network `192.168.10.0` (Wildcard `0.0.0.255`) into **Area 0**.
  * **الشرح:** تم الإعلان عن شبكتي الربط `10.0.3.0` و `10.0.1.0` بقناع Wildcard `0.0.0.3`، إلى جانب الشبكة المحلية `192.168.10.0` بقناع Wildcard `0.0.0.255` ضمن **Area 0**.

---

### 🔹 Fourth Router (`R4`) | الراوتر الرابع (`R4`)
* **LAN & DHCP Configuration | إعدادات الشبكة المحلية و DHCP:**
  * **Interface `GigabitEthernet0/0`:** Assigned IP `192.168.15.1` with subnet mask `255.255.255.0`.
  * **DHCP Pool (`R4`):** Configured for network `192.168.15.0/24` with default gateway `192.168.15.1`.
  * **الشرح:** تم ضبط منفذ الشبكة المحلية بالعنوان `192.168.15.1` وتفعيل مجمع توزيع العناوين للشبكة `192.168.15.0` مع تحديد البوابة الافتراضية `192.168.15.1`.
* **WAN Interconnects | منافذ الربط الخارجية:**
  * **`Serial0/0/0` (to R3):** IP `10.0.3.2/30` (`255.255.255.252`).
  * **`Serial0/0/1` (to R1):** IP `10.0.4.1/30` (`255.255.255.252`) with `clock rate 2000000`.
* **OSPF Routing (`Process ID 1`) | التوجيه الديناميكي OSPF:**
  * Advertised WAN networks `10.0.3.0` and `10.0.4.0` (Wildcard `0.0.0.3`) and LAN network `192.168.15.0` (Wildcard `0.0.0.255`) into **Area 0**.
  * **الشرح:** تم الإعلان عن شبكتي الربط `10.0.3.0` و `10.0.4.0` بقناع Wildcard `0.0.0.3`، مع الإعلان عن الشبكة المحلية `192.168.15.0` بقناع Wildcard `0.0.0.255` ضمن **Area 0**.

---

## 3. Verification & Results | التحقق والنتائج

**English:**
* **Neighbor Adjacency (`show ip ospf neighbor`):** Confirmed that all four routers established OSPF neighbor relationships and reached the `FULL` state.
* **Routing Table (`show ip route ospf`):** Verified that every router dynamically learned all remote LAN and WAN routes, marked with the `O` code.
* **End-to-End Connectivity (`DHCP` & `Ping`):** Confirmed that all host PCs automatically received valid IPv4 addresses and default gateways via DHCP, and ICMP `ping` tests succeeded across all four local networks.

**العربية:**
* **علاقات الجيرة (`show ip ospf neighbor`):** تم التأكد من قيام علاقات الجيرة بين جميع الراوترات الأربعة ووصولها إلى حالة الاستقرار الكاملة (`FULL`).
* **جدول التوجيه (`show ip route ospf`):** تم التحقق من تعلم كل راوتر لجميع الشبكات البعيدة وظهورها بحرف (`O`) في جدول التوجيه.
* **الاتصال الشامل (`DHCP` و `Ping`):** تم التأكد من حصول جميع الأجهزة الطرفية على عناوينها وبواباتها الافتراضية تلقائياً عبر DHCP، ونجاح اختبارات الاتصال (`Ping`) بين كافة الشبكات المحلية الأربع.
