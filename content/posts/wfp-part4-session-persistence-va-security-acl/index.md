---
title: "WFP Từ A Đến Z (Phần 4): Session, Persistence, Boot-Time & Bảo Mật ACL (SDDL)"
date: 2026-12-30T09:00:00+07:00
draft: false
description: "Làm chủ vòng đời object trong WFP: Dynamic Session vs Standard Session vs Persistent & Boot-Time filters. Giải mã toàn bộ mã lỗi FWP_E_* thường gặp, hiểu cách đọc/viết Windows Security Descriptor (SDDL), quyền FWPM_ACTRL_ADD_LINK và giám sát thay đổi thời gian thực với FwpmFilterSubscribeChanges0."
summary: "Hiểu trọn vẹn vòng đời sống còn của rule WFP (Dynamic, Non-persistent, Persistent, Boot-Time), giải mã chuỗi SDDL & ACL, biết chính xác quyền FWPM_ACTRL_ADD_LINK bảo vệ SubLayer như thế nào và cách xây dựng watchdog theo dõi rule."
tags: ["WFP", "Windows", "Security", "SDDL", "ACL", "Networking"]
categories: ["Windows", "Security", "Networking"]
series: ["Windows Filtering Platform từ A đến Z"]
series_order: 4
showTableOfContents: true
---

Sau 3 phần đầu, bạn đã hiểu kiến trúc WFP, các `Layer`/`SubLayer` và quy tắc trọng tài. Nhưng khi bắt tay vào chạy thật, có 2 câu hỏi lớn sẽ lập tức xuất hiện:

1. *"Rule tôi tạo ra sống được bao lâu? Đóng app hay khởi động lại máy thì còn không?"*
2. *"Làm sao đọc (và khóa) quyền truy cập **ACL** để không bị ứng dụng khác tùy tiện xóa mất rule hoặc chèn rule lạ vào `SubLayer` của mình?"*

Phần 4 sẽ giải đáp toàn bộ hai mảng này.

---

## 1. Ba cấp độ vòng đời của rule trong WFP

Mỗi khi ứng dụng của bạn mở kết nối tới BFE bằng `FwpmEngineOpen0`, bạn đang mở một **WFP Session**. Cách bạn mở session và gắn cờ sẽ quyết định vòng đời của mọi `Provider`, `SubLayer` và `Filter`:

| Chế độ | Đóng app / Crash | Khởi động lại máy (Reboot) | Phù hợp cho |
| :--- | :---: | :---: | :--- |
| **Dynamic Session**<br/>(`FWPM_SESSION_FLAG_DYNAMIC`) | **Tự xóa sạch** | **Tự xóa sạch** | Học tập, debug, rule tạm của VPN/SDP |
| **Standard Session** *(không cờ `PERSISTENT`)* | **Vẫn còn** | **Tự xóa sạch** | Rule giữ khi đóng UI nhưng sạch sau reboot |
| **Standard Session + `PERSISTENT`** | **Vẫn còn** | **Vẫn còn** (lưu Registry) | Windows Firewall, Antivirus, Parental Control |

### 1.1. Sức mạnh cứu mạng của `Dynamic Session`
Khi mới tập viết code WFP, **rất dễ** viết nhầm 1 rule chặn luôn cả mạng máy tính (hoặc quên xóa rule sau khi test). Nếu bạn mở engine với:

```text
session.flags = FWPM_SESSION_FLAG_DYNAMIC
```

…toàn bộ `Provider`, `SubLayer`, `Filter` bạn tạo chỉ gắn với `HANDLE` trong RAM. Dù bạn đóng app bình thường, `End Task` trong Task Manager, hay chương trình bị crash → **Windows BFE tự dọn sạch 100% không để lại dấu vết**.

### 1.2. Luật vàng khi dùng `PERSISTENT`
Để một rule thực sự sống qua lần khởi động lại máy:
- **Cả 3 đối tượng** — `Provider`, `SubLayer` và `Filter` — **đều phải** có cờ `PERSISTENT` tương ứng (`FWPM_PROVIDER_FLAG_PERSISTENT`, `FWPM_SUBLAYER_FLAG_PERSISTENT`, `FWPM_FILTER_FLAG_PERSISTENT`).
- **Không được** tạo rule `PERSISTENT` trong một `Dynamic Session`, và **không được** gắn rule `PERSISTENT` vào một `SubLayer` không persistent.

### 1.3. Vì sao vẫn cần `BOOTTIME` (`FWPM_FILTER_FLAG_BOOTTIME`)?
Giả sử bạn làm app **Firewall** hoặc **Parental Control**. Khi máy Windows vừa bật lên:
1. Nhân Windows và `tcpip.sys` khởi động trước.
2. Dịch vụ User-Mode của bạn khởi động **sau đó vài giây**.
3. Khoảng hở vài giây đó gọi là **boot-time window**.

Các rule gắn cờ **`FWPM_FILTER_FLAG_BOOTTIME`** sẽ được BFE nạp **ngay từ giai đoạn khởi động nhân** (kết hợp `PERSISTENT`), bịt kín khoảng trống trước khi service kịp chạy! Khi dịch vụ khởi động xong, các rule `PERSISTENT` bình thường sẽ tiếp quản.

---

## 2. Giải mã các mã lỗi `FWP_E_*` hay gặp nhất

Khi làm việc với WFP, thông báo lỗi thường hiện ra dưới dạng mã hex `0x8032XXXX` khó đọc. Bảng này sẽ giúp bạn tra cứu tức thì:

| Mã Hex | Tên hằng số (`Winerror.h`) | Ý nghĩa & Nguyên nhân hay gặp |
| :--- | :--- | :--- |
| `0x00000005` | `ERROR_ACCESS_DENIED` | Thiếu quyền **Administrator** (UAC) hoặc bị ACL chặn |
| `0x80320001` | `FWP_E_CALLOUT_NOT_FOUND` | Filter trỏ tới `calloutKey` chưa được driver đăng ký |
| `0x80320003` | `FWP_E_FILTER_NOT_FOUND` | Không tìm thấy filter khi xóa/truy vấn theo key |
| `0x80320005` | `FWP_E_LAYER_NOT_FOUND` | Sai `layerKey` GUID |
| `0x80320007` | `FWP_E_SUBLAYER_NOT_FOUND` | Sai `subLayerKey` GUID |
| `0x80320009` | `FWP_E_ALREADY_EXISTS` | Provider/SubLayer/Filter cùng GUID đã tồn tại *(lưu ý: `FwpmSubLayerAdd0` sẽ **không** cập nhật `weight` cũ!)* |
| **`0x8032000C`** | **`FWP_E_WRONG_SESSION`** | Gọi từ sai loại phiên — ví dụ dùng **Dynamic Session** để tham chiếu tới một SubLayer Dynamic của tiến trình/phiên khác |
| `0x8032001D` | `FWP_E_INCOMPATIBLE_LAYER` | Điều kiện lọc không được Layer hỗ trợ (vd: truyền `ALE_APP_ID` vào `OUTBOUND_TRANSPORT`) |
| `0x8032000D` | `FWP_E_DYNAMIC_SESSION_IN_PROGRESS` | Chưa đóng Dynamic Session khác đang giữ giao dịch/thao tác xung đột |

> **Đặc biệt chú ý `FWP_E_WRONG_SESSION` (`0x8032000C`):** Đây là cơ chế **cô lập vòng đời** rất hay của Windows BFE — ngăn không cho 2 tiến trình mở 2 `Dynamic Session` khác nhau rồi gắn tham chiếu chéo lên object của nhau. Nhờ đó, khi tiến trình A tắt và tự dọn SubLayer của nó, tiến trình B không bị để lại filter "mồ côi".

---

## 3. Bảo mật WFP: Security Descriptor, ACL & SDDL

Giống như file và thư mục trên NTFS, mọi đối tượng trong WFP (`Engine`, `Provider`, `SubLayer`, `Filter`, `Callout`) đều có một **Security Descriptor (SD)** quy định **ai được phép xem, thêm, sửa, xóa, hay liên kết vào nó**.

### 3.1. Các API đọc & ghi ACL của WFP
- **Đọc:** `FwpmFilterGetSecurityInfoByKey0`, `FwpmSubLayerGetSecurityInfoByKey0`, `FwpmProviderGetSecurityInfoByKey0`.
- **Ghi:** `FwpmFilterSetSecurityInfoByKey0`, `FwpmSubLayerSetSecurityInfoByKey0`, `FwpmProviderSetSecurityInfoByKey0`.
- **Đổi sang chuỗi dễ đọc:** `ConvertSecurityDescriptorToStringSecurityDescriptorW` → trả ra chuỗi **SDDL**.

### 3.2. Tự đọc một chuỗi SDDL trong 30 giây

Ví dụ một chuỗi SDDL thật:
```text
O:SYG:SYD:P(A;;GA;;;SY)(A;;0x000200e0;;;BA)
```

Cắt ra từng mảnh cực kỳ dễ hiểu:
- **`O:SY`** — **Owner** (Chủ sở hữu): `SY` = `NT AUTHORITY\SYSTEM`.
- **`G:SY`** — **Group**: `SYSTEM`.
- **`D:P`** — **DACL** (Danh sách phân quyền), cờ `P` (*Protected* = chặn kế thừa quyền từ đối tượng cha).
- **`(A;;GA;;;SY)`** — ACE thứ 1:
  - `A` = **ALLOW** (`D` = **DENY**).
  - `GA` = **Generic All** (Full Control).
  - `SY` = `SYSTEM`.
- **`(A;;0x000200e0;;;BA)`** — ACE thứ 2:
  - `BA` = `BUILTIN\Administrators`.
  - `0x000200e0` = ghép của `READ_CONTROL (0x00020000)` + `WFP_READ (0x80)` + `WFP_OPEN (0x40)` + `WFP_ENUM (0x20)` → **chỉ được đọc/liệt kê**, không có `DELETE` hay `WRITE`!

#### Bảng tên viết tắt SID hay gặp trong SDDL
| Viết tắt | Tài khoản / Nhóm |
| :---: | :--- |
| `SY` | `NT AUTHORITY\SYSTEM` |
| `BA` | `BUILTIN\Administrators` |
| `BU` | `BUILTIN\Users` *(tài khoản Standard User)* |
| `WD` | `Everyone` |
| `AU` | `Authenticated Users` |
| `LS` / `NS` | `LOCAL SERVICE` / `NETWORK SERVICE` |

#### Các bit quyền đặc thù của WFP (`FWPM_ACTRL_*`)
Khi gọi **`FwpmFilterAdd0`** để tạo một rule mới, Windows BFE kiểm tra đúng các quyền sau:
1. **`FWPM_ACTRL_ADD`** (`0x0001`) trên container chứa Filter.
2. **`FWPM_ACTRL_ADD_LINK`** (`0x0002`) trên **`SubLayer`** mà rule gắn vào!
3. **`FWPM_ACTRL_ADD_LINK`** (`0x0002`) trên **`Layer`** tương ứng.
4. **`FWPM_ACTRL_ADD_LINK`** (`0x0002`) trên **`Provider`** (nếu có).

Ngoài ra còn có:
- `FWPM_ACTRL_ENUM` (`0x0020`), `FWPM_ACTRL_OPEN` (`0x0040`), `FWPM_ACTRL_READ` (`0x0080`), `FWPM_ACTRL_WRITE` (`0x0400`).
- Quyền chuẩn Windows: `DELETE` (`0x00010000`), `READ_CONTROL` (`0x00020000`), `WRITE_DAC` (`0x00040000`), `WRITE_OWNER` (`0x00080000`).

### 3.3. Bẫy bảo mật kinh điển: `NULL DACL` vs `Empty DACL (D:)`
- **Không có phần `D:` (NULL DACL):** Windows hiểu là **không đặt rào chắn → mở toang cho tất cả mọi người**!
- **Có `D:` nhưng rỗng (Empty DACL):** Windows hiểu là **chặn toàn bộ mọi tài khoản**!
- **Thứ tự ưu tiên:** Một mục **`DENY`** tường minh luôn thắng `ALLOW` cho cùng quyền/đối tượng.

> **Ứng dụng thực tế (Parental Control / Enterprise Agent):** Khi tạo `SubLayer` riêng cho sản phẩm, nếu bạn khóa quyền `FWPM_ACTRL_ADD_LINK` và `DELETE` chỉ cho `SYSTEM` / service SID của bạn, sẽ không có tiến trình user-mode bình thường nào chèn thêm filter `weight` cao hơn vào chính `SubLayer` của bạn được.

---

## 4. Giám sát thay đổi thời gian thực (Watchdog)

Trong các hệ thống bảo mật hoặc Parental Control, bạn không nên chỉ thêm rule rồi "bỏ mặc". Hãy theo dõi xem có ai thêm/xóa rule liên quan không bằng 2 cơ chế chuẩn:

1. **API sự kiện trực tiếp (`FwpmFilterSubscribeChanges0`):**
   - Đăng ký một hàm callback với BFE (có thể lọc theo `layerKey`, `subLayerKey` hoặc `providerKey`).
   - Mỗi khi có bất kỳ filter nào được **ADD** hoặc **DELETE**, BFE gọi callback ngay lập tức → dịch vụ `SYSTEM` của bạn phát hiện kịp thời để ghi log, cảnh báo, hoặc khôi phục lại trạng thái chuẩn.
2. **Windows Security Audit Log (Event Viewer):**
   - **Event ID `5156`**: *The Windows Filtering Platform has permitted a connection.*
   - **Event ID `5157`**: *The Windows Filtering Platform has blocked a connection.*
   - Bật nhanh để debug bằng **PowerShell (Admin)**:
     ```powershell
     auditpol /set /subcategory:"Filtering Platform Connection" /success:enable /failure:enable
     ```
   - *(Nhớ tắt lại sau khi debug xong vì lưu lượng mạng lớn sẽ sinh rất nhiều log!)*

---

## Tóm tắt nhanh & Bài tiếp theo

- **Dynamic Session** là lưới an toàn tuyệt đối khi học/test WFP (đóng app = xóa sạch rule).
- Sản phẩm thật cần đồng bộ **`PERSISTENT`** trên cả `Provider`, `SubLayer`, `Filter` và cân nhắc thêm **`BOOTTIME`**.
- `FWP_E_WRONG_SESSION` (`0x8032000C`) là hàng rào cô lập giữa các phiên; `FwpmSubLayerAdd0` không cập nhật `weight` nếu GUID đã tồn tại.
- Đọc hiểu **SDDL** và kiểm soát **`FWPM_ACTRL_ADD_LINK`**, **`DELETE`**, **`WRITE_DAC`** là chìa khóa bảo vệ `SubLayer` của bạn.

👉 **Đọc tiếp Phần 5:** *Thực Hành Lập Trình WFP User-Mode Bằng Rust (`fwpuclnt.dll`)* — tự tay xây dựng thư viện quản lý WFP an toàn với RAII, Transaction nguyên tử, giải mã NT Path/SID/SDDL và viết test không cần chạm vào firewall thật.
