---
title: "WFP Từ A Đến Z (Phần 1): Windows Filtering Platform Là Gì? Kiến Trúc & Hành Trình Gói Tin"
date: 2026-12-30T08:30:00+07:00
draft: false
description: "Bài mở đầu series WFP Từ A Đến Z dành cho người mới bắt đầu từ con số 0. Hiểu rõ bản chất Windows Filtering Platform (WFP), sự khác biệt giữa User-Mode và Kernel-Mode, vai trò của Base Filtering Engine (BFE), đường đi gói tin và 6 khái niệm xương sống của WFP."
summary: "Bắt đầu từ số 0 với Windows Filtering Platform: vì sao Windows cần WFP, BFE hoạt động ra sao, phân biệt User-Mode vs Kernel-Mode, 6 khái niệm cốt lõi và cách tự soi rule WFP thật trên máy bạn."
tags: ["WFP", "Windows", "Networking", "Security", "Firewall", "Systems"]
categories: ["Windows", "Networking", "Security"]
series: ["Windows Filtering Platform từ A đến Z"]
series_order: 1
showTableOfContents: true
---

Chào mừng bạn đến với series **"Windows Filtering Platform (WFP) Từ A Đến Z"**!

Nếu bạn từng tò mò:
- **Windows Defender Firewall** thực sự chặn/cho phép kết nối mạng ở đâu?
- Các phần mềm **VPN, Antivirus, Zero Trust Agent hay Parental Control** làm thế nào để chặn website, bẻ lái gói tin hoặc biết chính xác file `.exe` nào đang gửi dữ liệu?
- Làm sao tự viết một chương trình quản lý rule mạng chuyên nghiệp trên Windows bằng Rust / C++?

…thì câu trả lời nằm ở **Windows Filtering Platform (WFP)**. Series này giả định bạn **chưa biết gì về WFP** (và cũng giải thích lại cả các khái niệm nền như Kernel-Mode, User-Mode, TCP/IP, GUID, SID), đi từng bước từ trực giác đơn giản nhất cho tới lập trình thực tế và thiết kế kiến trúc driver.

---

## 1. Lộ trình cả series (6 phần)

| Phần | Chủ đề chính | Bạn sẽ nắm được gì |
| :---: | :--- | :--- |
| **1** | **Tổng quan & Kiến trúc WFP** *(bài này)* | Bức tranh toàn cảnh, BFE, 6 khái niệm cốt lõi, tự xem rule trên máy |
| **2** | **Layers, SubLayers & Đường đi gói tin** | ALE vs Transport vs Stream vs IP, điều kiện lọc nào dùng được ở tầng nào |
| **3** | **Filter, Weight, Arbitration & Veto** | Công thức `effectiveWeight` 64-bit, Soft vs Hard Action, `CLEAR_ACTION_RIGHT`, Callout Veto |
| **4** | **Session, Persistence & ACL (SDDL)** | Dynamic vs Persistent vs Boot-time, giải mã SDDL, `FWPM_ACTRL_ADD_LINK`, mã lỗi `FWP_E_*` |
| **5** | **Thực hành User-Mode bằng Rust** | Tự gọi `fwpuclnt.dll`, Transaction an toàn, giải mã NT path/SID/SDDL, Mock testing |
| **6** | **Kernel Callout Driver & Kiến trúc thực tế** | Khi nào cần `.sys`, mô hình Local Proxy, TLS SNI, thiết kế chống bypass (Parental Control) |

---

## 2. WFP là gì? (Giải thích bằng hình ảnh đời thường)

Hãy tưởng tượng máy tính Windows của bạn là một **tòa nhà văn phòng** và mọi gói tin mạng là **người ra/vào cổng**:

- Trước thời Windows Vista (Windows XP trở về trước), mỗi hãng Antivirus, Firewall hay VPN muốn kiểm soát mạng đều phải tự "lắp cổng kiểm tra riêng" bằng nhiều cơ chế cũ rời rạc (NDIS Hook, TDI filter, LSP...). Các cổng này hay **dẫm chân lên nhau**, làm chậm mạng, xung đột phần mềm và gây **màn hình xanh (BSOD)**.
- Từ Windows Vista / Server 2008 trở đi, Microsoft ra mắt **WFP (Windows Filtering Platform)** — một **khung lọc mạng thống nhất tích hợp sẵn trong Windows**.

Thay vì mỗi hãng tự đào đường riêng, Windows xây sẵn một hành lang kiểm soát duy nhất và cấp **quyền đặt trạm chốt (filter)** theo quy tắc rõ ràng.

```text
Trước WFP (XP):   App -> [LSP A] -> [TDI B] -> [Hook C] -> Card mạng  (dễ xung đột, BSOD)
Có WFP (Vista+):  App -> [      Hành lang WFP thống nhất      ] -> Card mạng
                         (Defender, Firewall, VPN, Parental Control cùng chơi theo 1 luật)
```

> **Điều quan trọng nhất cho người mới:** WFP **không phải** là một phần mềm cài thêm, cũng **không chỉ là** Windows Firewall. Windows Firewall (`MPSSVC`) chỉ là **một khách hàng lớn** sử dụng WFP ở bên dưới!

---

## 3. Hai thế giới: User-Mode và Kernel-Mode

Để hiểu kiến trúc WFP, bạn bắt buộc phải phân biệt hai tầng chạy code trong Windows:

1. **User-Mode (Tầng người dùng):**
   - Nơi chạy Chrome, Zalo, Word, VS Code, công cụ CLI/GUI của bạn (kể cả khi chạy *Run as administrator*).
   - Nếu app User-Mode crash → Windows chỉ đóng app đó, máy vẫn sống bình thường.
   - **Không** được chạm trực tiếp vào bộ nhớ của card mạng hay gói tin đang bay trong nhân hệ điều hành.
2. **Kernel-Mode (Tầng nhân hệ điều hành):**
   - Nơi chạy nhân Windows, `tcpip.sys` (ngăn xếp TCP/IP), driver Wi-Fi, và các driver lọc mạng `.sys`.
   - Cực nhanh (xử lý hàng trăm nghìn gói tin/giây), nhìn thấy mọi gói tin thật.
   - Nếu code Kernel crash → **màn hình xanh (BSOD)** toàn bộ máy.

Vì lý do an toàn và hiệu năng, Microsoft chia WFP thành **đúng 2 nửa**:

- **Nửa User-Mode (Quản lý luật):** Ứng dụng quản trị gọi thư viện `fwpuclnt.dll` để nói chuyện với dịch vụ **BFE (Base Filtering Engine)**.
- **Nửa Kernel-Mode (Thực thi luật):** `fwpkclnt.sys` và **Filter Engine trong `tcpip.sys`** nhận luật từ BFE rồi kiểm tra từng gói tin với tốc độ cao.

{{< mermaid >}}
flowchart TB
    subgraph UM["USER-MODE (Ứng dụng & Quản lý)"]
        WF["Windows Defender Firewall<br/>(MPSSVC)"]
        MyApp["Ứng dụng của bạn<br/>(Rust / C++ / PowerShell)"]
        DLL["fwpuclnt.dll<br/>(WFP Management API)"]
        BFE["Service: BFE<br/>(Base Filtering Engine)"]
        WF --> DLL
        MyApp --> DLL
        DLL -->|"RPC nội bộ"| BFE
    end

    subgraph KM["KERNEL-MODE (Nhân Windows)"]
        FE["Filter Engine<br/>(Kiểm tra rule tốc độ cao)"]
        TCPIP["tcpip.sys<br/>(TCP / UDP / IPv4 / IPv6)"]
        CalloutDrv["Kernel Callout Driver (.sys)<br/>(Tùy chọn: VPN, Antivirus, IDS)"]
        NIC["Card mạng (Wi-Fi / Ethernet)"]

        TCPIP <--> FE
        FE <-->|"fwpkclnt.sys"| CalloutDrv
        TCPIP <--> NIC
    end

    BFE -->|"Đồng bộ rule & policy"| FE
{{< /mermaid >}}

### Vai trò của BFE (Base Filtering Engine)
**BFE** là một Windows Service chạy ngầm (`svchost.exe`, tên service `bfe`). Nó giống như **tổng đài quản lý sổ luật**:
- Nhận yêu cầu thêm/sửa/xóa/xem rule từ User-Mode qua RPC.
- Kiểm tra quyền (ACL) xem bạn có được phép thao tác không.
- Lưu các rule **Persistent** vào Registry để giữ qua lần khởi động lại máy.
- Đồng bộ toàn bộ rule xuống Filter Engine ở Kernel-Mode để lọc gói tin.

> Nếu tắt service `BFE` (mặc định Windows khóa không cho tắt dễ dàng), gần như toàn bộ cơ chế Firewall/IPsec/WFP đều ngừng hoạt động.

---

## 4. Hành trình đơn giản của một gói tin qua WFP

Giả sử bạn mở trình duyệt và truy cập `https://example.com`. Gói tin **đi ra (Outbound)** sẽ lần lượt đi qua những chặng chính sau:

1. Trình duyệt gọi hàm `connect()` của Windows.
2. Yêu cầu đi xuống **tầng `tcpip.sys`** trong Kernel.
3. Dọc theo `tcpip.sys`, Windows đặt sẵn các **điểm kiểm soát** (gọi là **Layer**):
   - Đầu tiên: lúc **mở/bẻ lái kết nối** (vẫn biết rõ ứng dụng nào `.exe`, tài khoản nào đang gọi).
   - Tiếp theo: lúc **phân quyền kết nối** (cho phép hay chặn kết nối này?).
   - Sau đó: từng **gói tin TCP/UDP** rời máy (tầng Transport).
   - Cuối cùng: gói **IP thô** ngay trước khi giao cho driver card Wi-Fi.
4. Tại mỗi điểm kiểm soát, Filter Engine đối chiếu các **Filter** (rule) đang bật:
   - **`PERMIT`**: cho đi tiếp.
   - **`BLOCK`**: vứt bỏ gói tin (drop).
   - **`CALLOUT_*`**: gọi sang một **Kernel Driver `.sys`** để driver đó tự soi payload, sửa gói tin, hoặc bẻ lái sang proxy.
5. Nếu vượt qua hết các trạm, gói tin đi ra card mạng và tới router.

*(Ở chiều đi vào — Inbound — gói tin đi theo thứ tự ngược lại: Card mạng → IP → Transport → ALE → Ứng dụng).*

---

## 5. Sáu khái niệm xương sống của WFP (phải thuộc lòng)

Toàn bộ thế giới WFP xoay quanh đúng **6 đối tượng** này. Mọi API, tool và driver đều chỉ thao tác trên chúng:

| Khái niệm | Tiếng Việt dễ hiểu | Ví dụ thực tế | Tự tạo mới được không? |
| :--- | :--- | :--- | :---: |
| **1. Engine / Session** | Phiên làm việc giữa app và BFE | `FwpmEngineOpen0` (chế độ *Dynamic* hoặc *Standard*) | Có (mỗi kết nối là 1 phiên) |
| **2. Provider** | "Nhãn hiệu / Chủ sở hữu" của nhóm rule | `Microsoft Corporation`, `My Parental Control` | **Có** |
| **3. Layer** | "Trạm kiểm soát cố định" trên TCP/IP stack | `ALE Connect v4`, `Outbound Transport v4` | **Không** (Windows cố định sẵn) |
| **4. SubLayer** | "Ngăn kéo xếp luật" bên trong Layer, có `weight` ưu tiên | `MPSSVC Windows Firewall`, `Universal`, SubLayer riêng của app | **Có** |
| **5. Filter** | Một **rule cụ thể** (điều kiện + hành động + weight + flags) | *Chặn `notepad.exe` nối TCP `443` tới `192.0.2.10`* | **Có** |
| **6. Callout** | Móc hàm mở rộng trỏ sang **kernel driver (`.sys`)** | Driver antivirus soi mã độc, driver VPN bẻ lái gói tin | **Có** (cần kernel driver `.sys`) |

### Một chi tiết hay khiến người mới bối rối: `GUID` và `ID`
- Trong WFP, gần như mọi đối tượng đều có một mã **`Key` dạng GUID** (128-bit, ví dụ `{c38d57d1-05a7-4c33-904f-7fbceee60e83}`). Đây là **tên định danh duy nhất và ổn định** xuyên suốt các máy Windows.
- Một số đối tượng (như Filter, Callout, Layer) còn có thêm **`ID` dạng số nguyên** (ví dụ `#1024`).
  - Với **Layer**, `ID` cố định.
  - Với **Filter**, `filterId` là số **runtime** BFE tự cấp — tắt/mở lại hoặc sang máy khác số này sẽ đổi! Đừng bao giờ lưu cứng `filterId` để quản lý rule; hãy dùng **`filterKey` (GUID)**.

---

## 6. Tự nhìn WFP thật ngay trên máy Windows của bạn

Bạn không cần viết dòng code nào để thấy WFP đang sống trên chính máy mình. Mở **PowerShell (Run as Administrator)** và chạy:

```powershell
# 1. Kiểm tra dịch vụ BFE đang chạy
Get-Service bfe

# 2. Xuất toàn bộ trạng thái WFP (filters, callouts, layers, sublayers) ra file XML
netsh wfp show state file="$env:TEMP\wfp_state.xml"

# 3. Xem nhanh dung lượng file và mở bằng VS Code / Notepad++
Get-Item "$env:TEMP\wfp_state.xml" | Select-Object Name, Length
```

Khi mở `wfp_state.xml`, bạn sẽ thấy hàng trăm filter có sẵn của Windows — ngay cả trên máy mới cài chưa cài thêm antivirus hay VPN nào! Lý do là **Windows Defender Firewall (`MPSSVC`)**, **Windows Defender**, **IPsec**, **Boot-Time Filters** đều đăng ký rule vào WFP.

*(Mẹo: nếu không muốn nhìn XML dài hàng chục nghìn dòng, đến **Phần 5** của series chúng ta sẽ tự viết công cụ bằng **Rust** để liệt kê, giải mã đường dẫn `.exe`, SID, ACL và so sánh snapshot cực gọn!)*

---

## 7. Những hiểu lầm phổ biến nhất của người mới

1. **"Tắt Windows Firewall là tắt hết WFP?"** — **Sai.** Tắt Windows Firewall chỉ thay đổi nhóm rule do `MPSSVC` quản lý. Các rule của driver VPN, Antivirus, Zero Trust hay ứng dụng riêng vẫn chạy bình thường.
2. **"Mở PowerShell Admin thì sửa được mọi thứ trong WFP?"** — **Không phải lúc nào cũng vậy.** Ngoài quyền Admin, WFP còn có **cô lập phiên (`Dynamic Session`)**, **ACL/SDDL** trên từng đối tượng và **kernel callout driver**. Ta sẽ mổ xẻ kỹ ở Phần 3 và Phần 4.
3. **"Rule WFP chặn được theo tên miền như `example.com`?"** — **Không trực tiếp.** Filter tĩnh của WFP chỉ làm việc trên IP/CIDR, Port, Protocol, App `.exe`, User SID, Interface... Muốn lọc theo domain phải kết hợp DNS filtering hoặc đọc HTTP Host / TLS SNI (xem Phần 6).

---

## Tóm tắt nhanh & Bài tiếp theo

- **WFP** là khung lọc mạng thống nhất của Windows, thay thế các cơ chế hook cũ rời rạc.
- Gồm 2 nửa: **User-Mode** (`fwpuclnt.dll` → **BFE**) và **Kernel-Mode** (Filter Engine trong `tcpip.sys` + optional Callout `.sys`).
- Mọi thứ xoay quanh 6 đối tượng: **Session → Provider → Layer → SubLayer → Filter → Callout**.

👉 **Đọc tiếp Phần 2:** *Layers, SubLayers & Giải Mã Toàn Bộ Đường Đi Gói Tin* — nơi ta đi chi tiết từng trạm kiểm soát (ALE, Transport, Stream, IP Packet) và hiểu vì sao chọn sai Layer là code sẽ báo lỗi hoặc bị lọt gói tin.
