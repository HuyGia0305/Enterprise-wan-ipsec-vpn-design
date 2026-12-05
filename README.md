# Enterprise Multi-Branch LAN/WAN & Site-to-Site IPsec VPN Design

![Cisco Packet Tracer](https://img.shields.io/badge/Simulation-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco)
![Network Security](https://img.shields.io/badge/Security-IPsec%20VPN%20%7C%20ACL%20%7C%20SSH-success?style=flat-square)
![Role](https://img.shields.io/badge/Role-Project%20Contributor-blue?style=flat-square)

## 📌 Tổng quan dự án
Đồ án môn **Thiết Kế Mạng** — Trường Đại học Giao thông Vận tải TP.HCM (UTH). Dự án thiết kế và mô phỏng hạ tầng mạng LAN/WAN cho doanh nghiệp vừa và nhỏ (Công ty ABC) kết nối liên chi nhánh qua môi trường Internet bảo mật.

* **Trụ sở chính (TP.HCM):** 5 phân vùng VLAN (*Kỹ thuật, Kế toán, Kinh doanh, Marketing, Giám đốc*), đáp ứng từ 20+ thiết bị/phòng ban.
* **Chi nhánh (Đà Nẵng):** 2 phân vùng VLAN (*Training, Nhân sự*) kết nối về trụ sở chính qua đường hầm IPsec VPN.

## 🗺️ Kiến trúc hạ tầng mạng (Topology)

### 1. Trụ sở chính (TP. Hồ Chí Minh)
![HCM Headquarters Topology](./images/01-hcm-headquarters-lan.png)
* **VLAN & VLSM:** Phân tách 5 phòng ban (`VLAN 10: 192.168.1.0/27`, `VLAN 20: 192.168.1.32/27`, `VLAN 30: 192.168.1.64/27`, `VLAN 40: 192.168.1.96/27`, `VLAN 50: 192.168.1.128/27`) qua Switch Layer 3 (`192.168.1.192/29`).
* **Bảo mật & Không dây:** Access Point riêng theo phòng ban (WPA2-PSK) và quản trị từ xa qua SSH.

### 2. Kết nối WAN & Môi trường Internet (ISP Core)
![WAN ISP and Internet Topology](./images/02-wan-isp-internet-core.png)
* **Định tuyến liên chi nhánh:** Router ISP (`Router2`) kết nối hai tuyến WAN về TP.HCM (`192.168.1.204/30`) và Đà Nẵng (`192.168.1.200/30`).
* **Internet & NAT:** Kết nối ra cụm mạng công cộng (`10.1.1.0/30`, `8.8.8.0/24`) để kiểm thử NAT Overload (PAT) và IPsec VPN.

### 3. Chi nhánh Đà Nẵng (Cluster0)
![Da Nang Branch Topology](./images/03-danang-branch-cluster.png)
* **Mạng chi nhánh:** Gồm `VLAN 2 Training (192.168.0.64/27)` và `VLAN 3 Nhân sự (192.168.59.0/27)`, kết nối qua Router biên Đà Nẵng để thiết lập đường hầm VPN về TP.HCM.

## 🛠️ Công nghệ & Giải pháp Triển khai

| Hạng mục | Giải pháp | Mục tiêu đạt được |
| :--- | :--- | :--- |
| **IP & Phân vùng** | VLAN & VLSM | Tối ưu dải địa chỉ IP theo từng phòng ban, cô lập miền quảng bá (Broadcast Domain). |
| **Định tuyến & Cấp IP** | Inter-VLAN Routing & DHCP | Định tuyến liên VLAN trên Switch Layer 3 và cấp phát IP tự động. |
| **Bảo mật WAN** | Site-to-Site IPsec VPN | Mã hóa lưu lượng truyền tải giữa TP.HCM và Đà Nẵng qua mạng công cộng (ISP). |
| **Truy cập Internet** | NAT Overload (PAT) | Chuyển đổi dải IP Private sang IP Public để truy cập Internet an toàn. |
| **Kiểm soát truy cập** | Extended ACL & SSHv2 | Lọc lưu lượng giữa các phòng ban nhạy cảm và mã hóa phiên quản trị từ xa. |
| **Mạng không dây** | Wi-Fi WPA2-PSK | Triển khai điểm truy cập không dây độc lập cho từng khu vực làm việc. |

## 👨‍💻 Đóng góp 
* **Quy hoạch mạng & Định tuyến:** Chia địa chỉ IP theo VLSM, cấu hình VLAN và Inter-VLAN Routing trên Switch Layer 3.
* **Kết nối WAN & Bảo mật:** Cấu hình đường hầm **Site-to-Site IPsec VPN** giữa hai Router biên, thiết lập **ACL** và **NAT Overload (PAT)**.
* **Kiểm thử & Tài liệu:** Kiểm tra thông mạch (`Ping`/`Tracert`), xác minh trạng thái mã hóa IPsec (`show crypto ipsec sa`) và biên soạn báo cáo.

## 📂 Cấu trúc Repository
* `enterprise-wan-topology.pkt` — File mô phỏng trên Cisco Packet Tracer (v8.2+).
* `configs/` — Cấu hình CLI (`running-config`) của các Router biên.
* `docs/` — Báo cáo phân tích lý thuyết các công nghệ WAN và chi tiết triển khai (`Enterprise_WAN_Network_Design_Report.pdf`).
* `images/` — Sơ đồ kiến trúc chi tiết từng phân khu mạng.
