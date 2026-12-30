---
title: "WFP Từ A Đến Z (Phần 6): Kernel Callout Driver, Local Proxy & Thiết Kế Ứng Dụng Thực Tế"
date: 2026-12-30T09:20:00+07:00
draft: false
description: "Phần kết của series WFP Từ A Đến Z: hiểu khi nào User-Mode chạm trần và cần Kernel Callout Driver (.sys), mô hình kiến trúc 'phễu rỗng ở WFP + bảng luật RAM + IOCTL', cơ chế Redirect sang Local Proxy để lọc HTTPS/SNI, yêu cầu ký số WHQL và checklist phòng thủ cho ứng dụng Parental Control / Firewall."
summary: "Khép lại series với bức tranh kiến trúc cấp production: Kernel Callout (.sys) hoạt động thế nào, mô hình Redirect về Local Proxy xử lý TLS SNI/DNS, ký số driver WHQL và bản thiết kế defense-in-depth cho ứng dụng Parental Control."
tags: ["WFP", "Windows", "Kernel", "Driver", "Security", "Architecture", "Parental-Control"]
categories: ["Windows", "Security", "Architecture"]
series: ["Windows Filtering Platform từ A đến Z"]
series_order: 6
showTableOfContents: true
---

Ở [Phần 5](/posts/wfp-part5-thuc-hanh-rust-win32-api/), bạn đã làm chủ hoàn toàn **User-Mode WFP** (`fwpuclnt.dll`) bằng Rust. Nhưng nếu từng mổ xẻ các phần mềm **VPN, Zero Trust, Antivirus** hay thiết kế một app **Parental Control** nghiêm túc, bạn sẽ nhận ra User-Mode có những giới hạn tự nhiên.

Phần cuối này giúp bạn nối liền mọi mảnh ghép kiến trúc từ Kernel-Mode tới User-Mode trong các sản phẩm thực tế.

---

## 1. Khi nào User-Mode chạm trần và cần Kernel Callout Driver (`.sys`)?

| Nhu cầu | Thuần User-Mode (`fwpuclnt.dll`) | Cần Kernel Callout (`.sys`) |
| :--- | :---: | :---: |
| Lọc theo `.exe`, User SID, IP/CIDR, Port, Protocol | ✅ Đủ dùng | Không bắt buộc |
| Đọc/xuất/diff rules, callouts, layers, sublayers, ACL | ✅ Đủ dùng | Không cần |
| **Chuyển hướng kết nối TCP/UDP sang Local Proxy** | ❌ Không được | ✅ **Bắt buộc** (`ALE_CONNECT_REDIRECT`) |
| **Đọc payload / HTTP Host / TLS SNI** | ❌ Không được | ✅ **Bắt buộc** (`STREAM_V4/V6` hoặc proxy) |
| **Quản lý hàng nghìn rule động cực nhanh** | Hơi chậm nếu đẩy qua BFE liên tục | ✅ Dùng bảng RAM + IOCTL |
| **Quyền `Veto` một Hard Permit từ SubLayer khác** | ❌ Không được | ✅ **Có** (từ `classifyFn`) |
| Sửa gói tin / đóng gói tunnel / absorb & re-inject | ❌ Không được | ✅ **Bắt buộc** |

---

## 2. Bên trong một WFP Kernel Callout Driver

Một driver WFP (`.sys`, viết bằng C/C++ với **Windows Driver Kit — WDK**, hoặc Rust kernel thử nghiệm) đăng ký với Filter Engine trong nhân qua `fwpkclnt.sys` (`FwpsCalloutRegister*`). Mỗi callout cung cấp **3 hàm callback** chính:

1. **`classifyFn` (Trái tim của driver):**
   - Được Windows gọi **mỗi khi** có gói tin/kết nối khớp với filter trỏ tới callout đó.
   - Nhận dữ liệu gói/metadata (`inFixedValues`, `inMetaValues`, `layerData`) và điền quyết định vào `classifyOut` (`FWP_ACTION_PERMIT`, `FWP_ACTION_BLOCK`, hoặc sửa dữ liệu redirect).
   - Vì chạy trong đường nóng mạng (thường ở mức **`DISPATCH_LEVEL`**), hàm này phải **cực nhanh, không block chờ mạng hay đọc file trên đĩa**!
2. **`notifyFn`:** Được gọi khi có filter mới thêm/xóa liên quan tới callout (để driver chuẩn bị/dọn tài nguyên).
3. **`flowDeleteFn`:** Được gọi khi một kết nối (flow) có gắn context bị đóng (giải phóng bộ nhớ per-flow tránh leak RAM kernel).

---

## 3. Mẫu kiến trúc vàng: "Phễu rỗng ở WFP + Bảng luật RAM + Local Proxy"

Hầu hết các sản phẩm VPN, Zero Trust và Parental Control hiện đại **không** tạo 500–5.000 filter riêng lẻ trong BFE. Thay vào đó, chúng dùng đúng mô hình **tách bạch 3 phần** cực kỳ thanh lịch:

{{< mermaid >}}
flowchart TB
    subgraph UM["USER-MODE (Logic phức tạp & linh hoạt)"]
        Ctrl["Cloud Controller / Policy Server"]
        Agent["Service Agent (Go / Rust / C#)"]
        Proxy["Local Proxy<br/>(127.0.0.1:&lt;port động&gt;)"]
        Ctrl -->|"Policy / Whitelist / Domain"| Agent
        Proxy -->|"Tunnel / Kiểm tra SNI / Trang chặn"| NetOut["Internet / Gateway nội bộ"]
    end

    subgraph KM["KERNEL-MODE (Nhanh, gọn, ít lỗi BSOD)"]
        WFP["WFP (BFE)<br/>Ít filter CALLOUT_TERMINATING rỗng"]
        Drv["Callout Driver (.sys)<br/>Bảng luật trong RAM"]
        WFP --> Drv
    end

    Agent -->|"DeviceIoControl (IOCTL)<br/>Nạp bảng luật tức thì"| Drv
    Drv -->|"Redirect TCP (ALE_CONNECT_REDIRECT)"| Proxy
    Drv -->|"Allow trực tiếp / Drop (Transport)"| NIC["Wi-Fi / Ethernet"]
{{< /mermaid >}}

### Vì sao kiến trúc này lại tối ưu đến vậy?
1. **Giữ kernel code cực nhỏ và ổn định:** Phần phức tạp (TLS, HTTP, xác thực, ghi log, giao diện trang báo *"Website bị chặn"*, gọi API cloud) đều đẩy hết lên **User-Mode**. Nếu app User-Mode lỗi, máy không bị màn hình xanh (BSOD).
2. **Cập nhật luật tức thì qua `DeviceIoControl` (IOCTL):** User-Mode gửi mảng luật (IP range, port, protocol, action `allow / block / redirect`) xuống RAM driver chỉ trong vài micro-giây, không làm phình bảng BFE.
3. **Tách rõ "đầu ống" và "cuối ống":**
   - **`ALE_CONNECT_REDIRECT_V4/V6`** *(đầu ống)*: chịu trách nhiệm **bẻ lái** kết nối cần xử lý về `127.0.0.1:<port>` (đính kèm địa chỉ gốc để Local Proxy biết đường đi tiếp).
   - **`OUTBOUND_TRANSPORT_V4/V6`** *(cuối ống)*: chốt kiểm soát gói tin L4 (Allow ra thẳng mạng hoặc Drop âm thầm / trả RST).
   - Lưu ý: nếu chỉ dùng `1` listener cho mỗi nhóm ứng dụng nội bộ (vd cổng `49152` cho app A, `49153` cho app B), proxy dễ dàng biết gói tới thuộc policy nào và áp đúng quyền.

---

## 4. Yêu cầu ký số Kernel Driver trên Windows 10/11 64-bit

Bạn **không thể** tự biên dịch file `.sys` rồi nạp trực tiếp lên máy khách hàng thông thường:
- Windows 10/11 64-bit bắt buộc **Kernel-Mode Code Signing** — cụ thể phải nộp driver qua **Microsoft Hardware Dev Center** để được **Attestation Signing / WHQL** (khi xem chữ ký số sẽ thấy *Signer: Microsoft Windows Hardware Compatibility Publisher*, *Issuer: Microsoft Windows Third Party Component CA*).
- Trong lúc tự học/lab, bạn có thể dùng **VM (Hyper-V / VMware)** bật chế độ `bcdedit /set testsigning on` và tự ký bằng test certificate. **Tuyệt đối không** bật `testsigning` trên máy làm việc chính hay máy khách hàng.

---

## 5. Case Study: Bản thiết kế phòng thủ cho ứng dụng **Parental Control**

Nếu bạn đang xây dựng một phần mềm **kiểm soát truy cập cho gia đình / trường học**, đây là **checklist 6 lớp (Defense-in-Depth)** đúc kết từ toàn bộ series:

### Lớp 1 — Phân quyền hệ điều hành (quan trọng nhất)
- Tài khoản của trẻ **bắt buộc là Standard User**, không phải Administrator.
- Dịch vụ quản lý chạy dưới **`NT AUTHORITY\SYSTEM`**.
- Mọi thao tác đổi cấu hình hoặc gỡ cài đặt phải có xác thực mật khẩu phụ huynh.

### Lớp 2 — Cứng hóa đối tượng WFP
- Tạo **`Provider` & `SubLayer` riêng** với **`SubLayer.weight` cao** (gần `0xFFFF`).
- Đồng bộ **`PERSISTENT`** trên cả `Provider`, `SubLayer`, và `Filter`.
- Thêm **`BOOTTIME`** filters để khóa lưu lượng không mong muốn ngay từ lúc Windows vừa bật.
- Gắn **Security Descriptor (ACL)** khóa chặt quyền `FWPM_ACTRL_ADD_LINK`, `DELETE`, `WRITE_DAC`, `WRITE_OWNER` — chỉ cấp cho `SYSTEM` / service SID của bạn.

### Lớp 3 — Chặn đa tầng & đủ cả IPv4 + IPv6
- Luôn tạo cặp rule cho cả **`_V4` và `_V6`** (rất nhiều app sơ suất chỉ chặn IPv4 rồi bị lọt qua IPv6!).
- Kết hợp nhiều Layer: **DNS filtering** + **`ALE_AUTH_CONNECT`** (lọc theo `ALE_USER_ID` của tài khoản trẻ!) + **`OUTBOUND_TRANSPORT`** (chốt cứng L4).
- Nếu có callout driver: dùng khả năng **`veto`** (`FWP_ACTION_BLOCK`) để bảo vệ trước cả các rule Hard Permit từ SubLayer khác.

### Lớp 4 — Bịt các đường vòng mạng hiện đại
- **DoH (DNS-over-HTTPS, TCP 443)** và **DoT (DNS-over-TLS, TCP 853):** chặn IP của các public DoH/DoT resolver phổ biến hoặc quản lý policy trình duyệt để ép dùng DNS kiểm soát.
- **QUIC / HTTP3 (UDP 443):** nếu lọc HTTPS bằng SNI ở local proxy TCP, hãy cân nhắc chặn `UDP 443` để trình duyệt tự fallback về HTTPS/TCP bình thường.
- **Hotspot / VPN / Proxy ngoài:** kiểm soát `IPFORWARD_V4/V6` và hạn chế quyền cài driver/VPN trên tài khoản Standard User.

### Lớp 5 — Lọc theo tên miền chính xác
- Kết hợp **DNS filtering** (chặn nhanh ở bước phân giải tên miền) với **Local Proxy / `STREAM` Callout** đọc **TLS SNI** (chặn chính xác kể cả khi CDN đổi IP liên tục hoặc trình duyệt cache DNS cũ).

### Lớp 6 — Giám sát & Tự phục hồi (Watchdog)
- Dịch vụ `SYSTEM` đăng ký **`FwpmFilterSubscribeChanges0`** để nghe biến động thời gian thực trên `SubLayer`/`Provider` của app.
- Nếu phát hiện filter bị xóa hoặc có filter lạ chen vào → tự động khôi phục và gửi thông báo cho phụ huynh.

---

## 6. Lộ trình tự học tiếp theo & Tài liệu chính thức

Nếu đã đọc trọn 6 phần này và muốn tiến sâu hơn nữa, hãy đi theo thứ tự:

1. **Microsoft Learn — WFP Start Page & Filter Arbitration:** tra cứu từ khóa `Windows Filtering Platform`, `WFP Filter Arbitration`, `FWPM_FILTER_FLAG_CLEAR_ACTION_RIGHT`, `FWPM_ACTRL_ADD_LINK`.
2. **Windows Driver Samples (GitHub `microsoft/Windows-driver-samples/network/trans`):** đọc trực tiếp 3 mẫu chuẩn của Microsoft:
   - `inspect` (mẫu lọc Transport cơ bản)
   - `ddproxy` (mẫu Datagram/Proxy)
   - `stmedit` (mẫu chỉnh sửa luồng TCP `STREAM`)
3. **Lab thực hành trong VM:**
   - Tuần 1: Chạy công cụ User-Mode (Rust/C++) ở Phần 5 để liệt kê, giải mã ACL/SDDL và so sánh snapshot trước/sau khi bật/tắt Windows Firewall hoặc VPN.
   - Tuần 2: Thử nghiệm 2 `SubLayer` của riêng bạn trong `Dynamic Session` với `weight` khác nhau (`100` vs `50000`), quan sát `effectiveWeight` và Event ID `5156 / 5157`.
   - Tuần 3: Dựng 1 Windows VM với `testsigning on`, build mẫu `inspect` trong WDK, gắn Windbg xem `classifyFn` chạy trực tiếp.

---

## Lời kết series

Chúc mừng bạn đã đi trọn **6 phần của series Windows Filtering Platform Từ A Đến Z**!

Điểm mấu chốt cuối cùng mình muốn gửi lại: **WFP không hề "ma thuật"** — khi đã tách rõ được `User-Mode` vs `Kernel-Mode`, `Layer` vs `SubLayer`, `effectiveWeight` 64-bit, `Soft/Hard Action` vs `Veto`, và `Session` vs `ACL`, bạn có thể tự tin đọc hiểu gần như mọi sản phẩm Firewall, VPN hay Zero Trust trên Windows — và tự thiết kế kiến trúc vững chắc cho chính ứng dụng của mình.

Nếu có câu hỏi hoặc muốn mình đào sâu thêm một chủ đề (như viết driver `stmedit` đọc TLS SNI hay `FwpmFilterSubscribeChanges0` bằng Rust), hãy để lại ghi chú nhé!
