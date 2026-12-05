# \# Enterprise Multi-Branch LAN/WAN \& Site-to-Site IPsec VPN Design

# 

# !\[Cisco Packet Tracer](https://img.shields.io/badge/Simulation-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square\&logo=cisco)

# !\[Network Security](https://img.shields.io/badge/Security-IPsec%20VPN%20%7C%20ACL%20%7C%20SSH-success?style=flat-square)

# !\[Role](https://img.shields.io/badge/Role-Project%20Contributor-blue?style=flat-square)

# 

# \## 📌 Tổng quan dự án (Project Overview)

# Đồ án môn học \*\*Thiết Kế Mạng\*\* — Khoa Công nghệ Thông tin, Trường Đại học Giao thông Vận tải TP.HCM (UTH).

# 

# Dự án tập trung phân tích, quy hoạch địa chỉ IP và triển khai mô phỏng hạ tầng mạng doanh nghiệp vừa và nhỏ (SMB - Công ty ABC) kết nối liên chi nhánh qua môi trường Internet đảm bảo tính sẵn sàng cao, tối ưu băng thông và bảo mật dữ liệu truyền tải.

# 

# \* \*\*Trụ sở chính (TP. Hồ Chí Minh):\*\* Quy hoạch 5 phân vùng mạng (VLAN) tương ứng với các phòng ban nghiệp vụ (\*Kỹ thuật, Kế toán, Kinh doanh, Marketing, Giám đốc\*), đáp ứng quy mô từ 20+ thiết bị đầu cuối mỗi phòng ban.

# \* \*\*Chi nhánh (Đà Nẵng):\*\* Quy hoạch 2 phân vùng mạng chính (\*Training, Nhân sự\*) kết nối về trụ sở chính qua đường hầm mã hóa IPsec VPN.

# 

# \---

# 

# \## 🗺️ Kiến trúc hạ tầng mạng (Network Topology)

# 

# \### 1. Hạ tầng mạng nội bộ Trụ sở chính (TP. Hồ Chí Minh)

# !\[HCM Headquarters Topology](./images/01-hcm-headquarters-lan.png)

# \* \*\*Quy hoạch phân vùng (VLAN \& VLSM):\*\* Chia tách 5 phòng ban độc lập (`VLAN 10 Kỹ thuật: 192.168.1.0/27`, `VLAN 20 Kế toán: 192.168.1.32/27`, `VLAN 30 Kinh doanh: 192.168.1.64/27`, `VLAN 40 Marketing: 192.168.1.96/27`, `VLAN 50 Giám đốc: 192.168.1.128/27`) kết nối qua Switch Layer 3 (`192.168.1.192/29`) lên Router biên TP.HCM.

# \* \*\*Kết nối không dây \& Bảo mật:\*\* Triển khai Access Point riêng biệt cho từng phòng ban (chuẩn WPA2-PSK) và kích hoạt quản trị từ xa qua SSH.

# 

# \### 2. Hạ tầng kết nối WAN \& Môi trường Internet (ISP Core)

# !\[WAN ISP and Internet Topology](./images/02-wan-isp-internet-core.png)

# \* \*\*Định tuyến liên chi nhánh:\*\* Router ISP (`Router2`) đóng vai trò trung chuyển lưu lượng giữa hai tuyến WAN: tuyến nối về Trụ sở TP.HCM (`192.168.1.204/30`) và tuyến nối về Chi nhánh Đà Nẵng (`192.168.1.200/30`).

# \* \*\*Mô phỏng Internet \& NAT:\*\* Kết nối ra cụm mạng công cộng (`10.1.1.0/30` và `8.8.8.0/24` chứa máy chủ dịch vụ giả lập) để kiểm thử tính năng NAT Overload (PAT) và đường hầm mã hóa Site-to-Site IPsec VPN.

# 

# \### 3. Hạ tầng mạng Chi nhánh Đà Nẵng (Cluster0)

# !\[Da Nang Branch Topology](./images/03-danang-branch-cluster.png)

# \* \*\*Tổ chức mạng chi nhánh:\*\* Đóng gói thành cụm mạng độc lập gồm `VLAN 2 (Training: 192.168.0.64/27)` và `VLAN 3 (Phòng Nhân sự: 192.168.59.0/27)`, kết nối trực tiếp qua Router biên Đà Nẵng để thiết lập đường hầm VPN về trụ sở TP.HCM.

# 

# \---

# 

# \## 🛠️ Kiến trúc Kỹ thuật \& Công nghệ Triển khai

# 

# | Hạng mục kỹ thuật | Giải pháp áp dụng | Mục tiêu đạt được |

# | :--- | :--- | :--- |

# | \*\*IP Addressing \& Segmentation\*\* | VLAN \& VLSM Subnetting | Chia nhỏ dải mạng tối ưu theo số lượng host từng phòng ban, giảm miền quảng bá (Broadcast Domain) và ngăn chặn xung đột lưu lượng nội bộ. |

# | \*\*Switching \& Routing\*\* | Inter-VLAN Routing (SVI / Router-on-a-Stick) \& Dynamic DHCP | Cấp phát IP động tự động theo từng VLAN thông qua Multilayer Switch (Layer 3) và Router biên. |

# | \*\*WAN \& Site-to-Site Security\*\* | Site-to-Site IPsec VPN (ISAKMP/IKE Phase 1 \& Phase 2) | Thiết lập đường hầm mã hóa dữ liệu truyền thông nội bộ giữa chi nhánh TP.HCM và Đà Nẵng khi đi qua hạ tầng mạng công cộng (ISP). |

# | \*\*Internet Access\*\* | NAT Overload (PAT) | Chuyển đổi toàn bộ dải IP Private nội bộ sang IP Public để truy cập Internet an toàn và tiết kiệm địa chỉ IPv4. |

# | \*\*Hardening \& Access Control\*\* | Extended ACL \& SSHv2 | Giới hạn quyền truy cập giữa các phòng ban nhạy cảm (Kế toán/Giám đốc) và vô hiệu hóa Telnet, chỉ cho phép quản trị thiết bị từ xa qua giao thức mã hóa SSH. |

# | \*\*Wireless Infrastructure\*\* | Wi-Fi WPA2-PSK | Triển khai điểm truy cập không dây tách biệt theo từng khu vực làm việc với chuẩn xác thực an toàn. |

# 

# \---

# 

# \## 👨‍💻 Đóng góp cá nhân (My Contributions)

# \*Dự án được thực hiện theo mô hình làm việc nhóm 3 thành viên (bình đẳng vai trò người thực hiện), trong đó tôi trực tiếp đảm nhận:\*

# \* \*\*Quy hoạch mạng \& Định tuyến:\*\* Tính toán bảng chia địa chỉ IP theo kỹ thuật VLSM, cấu hình phân tách VLAN và định tuyến liên VLAN (Inter-VLAN Routing) trên thiết bị chuyển mạch Layer 3.

# \* \*\*Triển khai kết nối WAN \& Bảo mật:\*\* Cấu hình đường hầm \*\*Site-to-Site IPsec VPN\*\* giữa hai đầu Router biên (`R-HCM-HQ` và `R-DaNang-Branch`), thiết lập luật lọc gói tin \*\*Access Control Lists (ACL)\*\* và \*\*NAT Overload (PAT)\*\*.

# \* \*\*Kiểm thử \& Tài liệu kỹ thuật:\*\* Thực hiện kiểm tra thông mạch (Ping/Tracert), xác minh trạng thái mã hóa gói tin IPsec (`show crypto ipsec sa`) và biên soạn tài liệu báo cáo kỹ thuật.

# 

# \---

# 

# \## 📂 Cấu trúc Repository

# \* `enterprise-wan-topology.pkt` — File mô phỏng hoàn chỉnh chạy trên Cisco Packet Tracer (v8.2+).

# \* `configs/` — Trích xuất cấu hình dòng lệnh (`running-config`) của các Router biên (`R-HCM-HQ.txt`, `R-DaNang-Branch.txt`).

# \* `docs/` — Báo cáo phân tích lý thuyết các công nghệ WAN (MPLS, IPsec VPN, DMVPN, SD-WAN, Leased Line, Metro Ethernet) và chi tiết triển khai (`Enterprise\_WAN\_Network\_Design\_Report.pdf`).

# \* `images/` — Sơ đồ kiến trúc chi tiết từng phân khu mạng.

# 

# \## 🚀 Hướng dẫn chạy mô phỏng

# 1\. Cài đặt \*\*Cisco Packet Tracer\*\* (phiên bản 8.2 trở lên).

# 2\. Tải file `enterprise-wan-topology.pkt` về máy và mở trực tiếp.

# 3\. Kiểm tra kết nối giữa các VLAN nội bộ và ping xuyên hầm VPN từ máy trạm chi nhánh Đà Nẵng (`PC10` / `PC14`) sang các phòng ban tại trụ sở TP.HCM.

