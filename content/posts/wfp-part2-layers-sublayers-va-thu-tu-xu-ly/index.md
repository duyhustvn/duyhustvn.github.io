---
title: "WFP Từ A Đến Z (Phần 2): Layers, SubLayers & Giải Mã Toàn Bộ Đường Đi Gói Tin"
date: 2026-12-30T08:40:00+07:00
draft: false
description: "Phân biệt chính xác Layer và SubLayer trong Windows Filtering Platform. Khám phá toàn bộ các nhóm Layer quan trọng (ALE, Transport, Datagram, Stream, IP Packet), thứ tự xử lý thật sự của gói tin Outbound/Inbound, điều kiện lọc hợp lệ ở từng tầng và vai trò của Provider."
summary: "Hiểu sâu bản chất của Layer (trạm chốt cố định) vs SubLayer (ngăn xếp luật có weight), thứ tự xử lý gói tin từ ALE đến IP Packet, bảng điều kiện lọc hợp lệ và cách chọn đúng Layer cho Firewall, VPN hay Parental Control."
tags: ["WFP", "Windows", "Networking", "Security", "TCP-IP", "Firewall"]
categories: ["Windows", "Networking", "Security"]
series: ["Windows Filtering Platform từ A đến Z"]
series_order: 2
showTableOfContents: true
---

Ở [Phần 1](/posts/wfp-part1-tong-quan-va-kien-truc/), bạn đã biết bức tranh tổng thể về WFP và 6 khái niệm xương sống. Nếu chỉ nhớ một điều từ Phần 2 này, hãy nhớ: **chọn sai Layer là sai lầm số một của người mới học WFP** — hoặc rule bị API từ chối ngay khi tạo, hoặc rule tạo thành công nhưng gói tin vẫn lọt qua.

Trong bài này, chúng ta sẽ mổ xẻ **Layer**, **SubLayer**, **Provider**, và đi dọc theo đúng thứ tự xử lý gói tin trong nhân Windows.

---

## 1. Phân biệt rành mạch: `Layer` vs `SubLayer`

Đây là cặp khái niệm dễ nhầm nhất khi mới bắt đầu. Hãy nhìn hình ảnh một **tòa nhà sân bay**:

- **`Layer` (Tầng kiểm soát):** Là các **cổng an ninh cố định** do Windows xây sẵn trên đường đi (Check-in, Soi chiếu hành lý, Hải quan, Cửa lên máy bay).
  - Bạn **không thể** tự xây thêm cổng mới.
  - Ở mỗi cổng, bạn chỉ nhìn thấy **những thông tin có sẵn tại thời điểm đó** (ví dụ: lúc đang ở cửa Check-in thì biết rõ tên hành khách — tương đương `.exe` & User SID; nhưng xuống tới đường băng bốc xếp hành lý thì chỉ còn thấy mã kiện hàng — tương đương IP/Port).
- **`SubLayer` (Lớp con / Ngăn kéo luật):** Nằm **bên trong** các cổng an ninh, là nơi nhiều hãng khác nhau (Microsoft Defender, VPN, Antivirus, app của bạn) **xếp sổ luật riêng của mình** mà không đè lẫn lộn lên nhau.
  - Bạn **tự tạo mới** được `SubLayer`.
  - Mỗi `SubLayer` có một số **`weight` (`0` đến `65535`)** để Windows biết ngăn luật nào được xét trước, ngăn nào xét sau.

```text
Layer: ALE_AUTH_CONNECT_V4   (Điểm chốt cố định của Windows)
 ├── SubLayer A (weight 65500): Phần mềm Bảo mật / Chính sách ưu tiên cao
 │     ├── Filter 1
 │     └── Filter 2
 ├── SubLayer B (weight 32767): Ứng dụng của bạn
 │     └── Filter 3
 └── SubLayer C (weight  1000): Windows Defender Firewall (hoặc bên khác)
       └── Filter 4
```

> **Lưu ý cực quan trọng:** Một `SubLayer` **không bị trói vào một `Layer` duy nhất**! Cùng một `SubLayer` có thể chứa rule ở `ALE_AUTH_CONNECT_V4`, rule ở `OUTBOUND_TRANSPORT_V4`, và rule ở `ALE_AUTH_RECV_ACCEPT_V6`.

---

## 2. Thứ tự các `Layer` trên đường đi gói tin

Một kết nối **đi ra (Outbound)** thông thường (TCP HTTPS) sẽ đi qua các nhóm Layer theo thứ tự từ **trên xuống dưới** như sơ đồ sau:

{{< mermaid >}}
flowchart TB
    App["Ứng dụng gọi connect() / send()"] --> BIND
    BIND["1. ALE_BIND_REDIRECT_V4/V6<br/>(Khi socket gọi bind)"] --> CONNRED
    CONNRED["2. ALE_CONNECT_REDIRECT_V4/V6<br/>(Bẻ lái kết nối trước khi xác thực)"] --> ALEAUTH
    ALEAUTH["3. ALE_AUTH_CONNECT_V4/V6<br/>(Cho phép hay chặn kết nối? Biết .exe & SID)"] --> FLOW
    FLOW["4. ALE_FLOW_ESTABLISHED_V4/V6<br/>(Phiên đã thiết lập — theo dõi/thống kê)"] --> STREAM
    STREAM["5. STREAM_V4/V6<br/>(Luồng byte TCP — đọc HTTP/TLS SNI)"] --> TRANS
    TRANS["6. OUTBOUND_TRANSPORT_V4/V6<br/>(Từng gói TCP/UDP rời máy ở tầng L4)"] --> IPPKT
    IPPKT["7. OUTBOUND_IPPACKET_V4/V6<br/>(Gói IP thô ở tầng L3)"] --> NIC["Card mạng (Wi-Fi / Ethernet)"]
{{< /mermaid >}}

*(Ghi chú: với kết nối **đi vào / Inbound**, thứ tự là `INBOUND_IPPACKET` → `INBOUND_TRANSPORT` → `ALE_AUTH_RECV_ACCEPT` → `ALE_FLOW_ESTABLISHED` → `STREAM` → Ứng dụng. Với **UDP**, gói đi qua `DATAGRAM_DATA_V4/V6` thay vì `STREAM`).*

### Không có so sánh `weight` xuyên `Layer`!
Đây là quy tắc vàng: **mỗi Layer là một phiên tòa độc lập**.
- Một rule `PERMIT` với `weight` cao nhất ở `ALE_AUTH_CONNECT_V4` **không** bảo đảm gói tin sẽ thoát qua `OUTBOUND_TRANSPORT_V4` hay `OUTBOUND_IPPACKET_V4`.
- Ngược lại, một rule `BLOCK` ở **bất kỳ Layer nào** trên đường đi cũng đủ chặn đứng gói tin.

---

## 3. Chi tiết 5 nhóm `Layer` quan trọng nhất

### 3.1. Nhóm `ALE` (Application Layer Enforcement)
Đây là nhóm tầng **dễ dùng và giàu thông tin nhất** (vì Windows giữ ngữ cảnh ứng dụng & tài khoản):

- **`ALE_BIND_REDIRECT_V4/V6`**: Kích hoạt khi ứng dụng gọi `bind()` để gắn socket vào IP/port cục bộ. Thường dùng kèm proxy để kiểm soát luồng socket/UDP. *Không có địa chỉ/port đích (remote).*
- **`ALE_CONNECT_REDIRECT_V4/V6`**: Kích hoạt **rất sớm**, ngay khi socket TCP/UDP chuẩn bị kết nối đi ra. Cho phép **callout driver sửa đích kết nối** (ví dụ đổi `203.0.113.5:443` → `127.0.0.1:8080` để đưa vào local proxy User-Mode) trước cả khi firewall chính xác thực!
- **`ALE_AUTH_CONNECT_V4/V6`**: Tầng "kinh điển" cho Firewall và Parental Control khi muốn **cho phép / chặn kết nối đi ra** theo `.exe`, User SID, IP đích, Port đích, Giao thức. Chỉ chạy **lúc mở kết nối mới** nên rất nhẹ CPU (không phải soi lại hàng nghìn gói của cùng 1 phiên TCP).
- **`ALE_AUTH_RECV_ACCEPT_V4/V6`**: Tương tự `AUTH_CONNECT` nhưng cho **kết nối đi vào (Inbound)** (vd: ai được phép kết nối vào cổng `3389` RDP hay web server trên máy).
- **`ALE_AUTH_LISTEN_V4/V6`**: Kích hoạt khi một ứng dụng gọi `listen()` để mở cổng lắng nghe.
- **`ALE_FLOW_ESTABLISHED_V4/V6`**: Kích hoạt sau khi kết nối đã được phép — thường dùng để **giám sát, đếm lưu lượng** hoặc gắn context theo phiên.

### 3.2. Nhóm `Transport` & `Datagram` (Tầng L4)
- **`OUTBOUND_TRANSPORT_V4/V6`** và **`INBOUND_TRANSPORT_V4/V6`**: Soi **từng gói tin L4** (TCP/UDP/ICMP...) rời khỏi hoặc đi vào máy.
  - **Ưu điểm:** Bắt được cả những gói không đi qua bước mở kết nối mới ở ALE (chẳng hạn gói của kết nối đang mở hoặc gói inject từ driver khác).
  - **Nhược điểm:** **Không có** trường `ALE_APP_ID` (đường dẫn `.exe`) và `ALE_USER_ID` (SID tài khoản)!
- **`DATAGRAM_DATA_V4/V6`**: Soi payload của gói **UDP** (chẳng hạn phân tích DNS port `53` hoặc phát hiện gói QUIC/HTTP3 port `443`).

### 3.3. Nhóm `Stream` (`STREAM_V4` / `STREAM_V6`)
- Nhìn thấy **dữ liệu TCP đã được Windows ráp lại theo đúng thứ tự luồng byte** (không lo bị phân mảnh TCP segment).
- Dùng để đọc **HTTP `Host` header**, **TLS `ClientHello` (SNI)** để lọc theo tên miền, hoặc quét mã độc.
- *Lưu ý:* Tầng này yêu cầu **kernel callout driver (`.sys`)**; không thể dùng filter tĩnh thuần User-Mode để đọc payload.

### 3.4. Nhóm `Network / IP Packet` (Tầng L3)
- **`OUTBOUND_IPPACKET_V4/V6`**, **`INBOUND_IPPACKET_V4/V6`**, **`IPFORWARD_V4/V6`**.
- Thấp hơn tầng Transport: thấy cả IP header thô, gói ICMP, hoặc gói đang được **chuyển tiếp (forward)** khi máy bật chia sẻ mạng / Mobile Hotspot / định tuyến VPN.
- Không có thông tin ứng dụng `.exe`.

### 3.5. Nhóm `MAC / Link` (Tầng L2)
- Thấy frame Ethernet / 802.11 ở mức rất thấp. Hiếm khi dùng trong ứng dụng mạng thông thường (chủ yếu dành cho công cụ kiểm soát mạng đặc thù / Hyper-V switch).

---

## 4. Điều kiện lọc (`FWPM_CONDITION_*`) nào hợp lệ ở Layer nào?

Một lỗi rất hay gặp khi mới code WFP là truyền **`ALE_APP_ID`** vào `OUTBOUND_TRANSPORT` → Windows trả lỗi `FWP_E_INCOMPATIBLE_LAYER` / `FWP_E_INVALID_CONDITION` ngay!

Bảng tra nhanh các điều kiện phổ biến nhất:

| Điều kiện lọc | `ALE_AUTH_CONNECT` / `RECV_ACCEPT` | `ALE_CONNECT_REDIRECT` | `ALE_BIND_REDIRECT` | `TRANSPORT` (In/Out) | `IPPACKET` (In/Out) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`ALE_APP_ID` (đường dẫn `.exe`)** | ✅ Có | ✅ Có | ✅ Có | ❌ Không | ❌ Không |
| **`ALE_USER_ID` (User SID)** | ✅ Có | ✅ Có | ✅ Có | ❌ Không | ❌ Không |
| **`IP_PROTOCOL` (TCP/UDP/ICMP)** | ✅ Có | ✅ Có | ✅ Có | ✅ Có | ✅ Có |
| **`IP_LOCAL_ADDRESS` / `PORT`** | ✅ Có | ✅ Có | ✅ Có | ✅ Có | ⚠️ Chỉ Address* |
| **`IP_REMOTE_ADDRESS` / `PORT`** | ✅ Có | ✅ Có | ❌ Không | ✅ Có | ⚠️ Chỉ Address* |
| **`IP_LOCAL_INTERFACE`** | ✅ Có | ✅ Có | ✅ Có | ✅ Có | ✅ Có |

*(\* Ở `IPPACKET` chưa tách sẵn cổng TCP/UDP thành field `IP_LOCAL_PORT`/`IP_REMOTE_PORT` như ở tầng Transport).*

> **Mẹo kiểm tra chắc chắn 100%:** Mỗi Layer trên Windows có thuộc tính `numFields` và danh sách `field` hỗ trợ riêng. Khi xem qua `FwpmLayerEnum0`, bạn sẽ thấy máy Windows 10/11 hiện đại có khoảng **90–100+ Layer** (tính cả các biến thể `_DISCARD`, `V4`, `V6`, `RESOURCE_ASSIGNMENT`, `ICMP_ERROR`...).

---

## 5. `SubLayer` phổ biến & vai trò của `Provider`

### Một số `SubLayer` mặc định của Windows
Khi liệt kê bằng `FwpmSubLayerEnum0` trên máy thật, bạn sẽ thường xuyên gặp:
- **`FWPM_SUBLAYER_MPSSVC_WF`**: Nơi Windows Defender Firewall đặt toàn bộ rule Inbound/Outbound.
- **`FWPM_SUBLAYER_UNIVERSAL`**: Ngăn mặc định khi bạn tạo filter mà không chỉ định `subLayerKey`.
- **`FWPM_SUBLAYER_IPSEC_*`**: Các ngăn cho IPsec (Security, Tunnel, Forward, Dosp).
- **`FWPM_SUBLAYER_TEREDO`**, **`FWPM_SUBLAYER_LIPS`**, **`FWPM_SUBLAYER_SECURE_SOCKET`**, **`FWPM_SUBLAYER_RPC_AUDIT`**.

### Tại sao luôn nên tạo `Provider` riêng?
`Provider` giống như **thẻ tên nhà sản xuất** gắn lên `SubLayer`, `Filter`, `Callout`:
1. **Dễ nhận diện & dọn dẹp:** Khi người dùng gỡ cài đặt ứng dụng của bạn, bạn chỉ cần lọc theo `providerKey` là biết chính xác đâu là rule của mình để xóa sạch — không bao giờ xóa nhầm rule của Windows Firewall hay phần mềm khác.
2. **Quản lý quyền (ACL) tập trung:** Có thể khóa quyền sửa/xóa theo Provider và SubLayer riêng (chi tiết ở Phần 4).
3. **Tránh xung đột `Universal`:** Không nên nhét rule sản phẩm vào `FWPM_SUBLAYER_UNIVERSAL` cùng hàng loạt tool linh tinh khác.

---

## 6. Bảng chọn Layer theo bài toán thực tế

| Bài toán bạn muốn làm | Layer nên dùng | Lý do |
| :--- | :--- | :--- |
| Chặn 1 app `.exe` ra Internet | `ALE_AUTH_CONNECT_V4` + `V6` | Có `ALE_APP_ID`, chỉ check lúc tạo kết nối, siêu nhẹ |
| Chặn theo **tài khoản Windows** (vd: trẻ em vs phụ huynh) | `ALE_AUTH_CONNECT_V4/V6` | Có `ALE_USER_ID` (User SID) |
| Chặn cứng IP/Port bất chấp app nào | `OUTBOUND_TRANSPORT_V4/V6` (+ `ALE_AUTH_CONNECT`) | Bắt chặt từng gói L4, cả gói của phiên đang mở |
| Chặn chia sẻ mạng / Hotspot | `IPFORWARD_V4/V6` | Bắt lưu lượng định tuyến qua máy |
| Chuyển hướng TCP vào **Local Proxy** (VPN / lọc HTTPS) | `ALE_CONNECT_REDIRECT_V4/V6` | Đổi đích kết nối trước khi xác thực |
| Đọc **TLS SNI / HTTP Host** ngay trong kernel | `STREAM_V4/V6` (callout driver) | Có sẵn luồng byte TCP đã ráp đúng thứ tự |
| Lọc **DNS (UDP 53)** / **QUIC (UDP 443)** | `DATAGRAM_DATA_V4/V6` hoặc `OUTBOUND_TRANSPORT` | Bắt đúng gói UDP |

> **Đừng bao giờ quên IPv6!** Hầu hết mọi layer mạng đều có **cặp `_V4` và `_V6`**. Nếu bạn chỉ đặt rule chặn ở `_V4`, ứng dụng vẫn có thể kết nối bình thường qua IPv6 (`2001:db8::...`).

---

## Tóm tắt nhanh & Bài tiếp theo

- **`Layer`** = cổng kiểm soát cố định của Windows; **`SubLayer`** = ngăn luật có `weight` (`0..65535`) nằm bên trong Layer.
- WFP **không** so `weight` xuyên giữa 2 Layer khác nhau — mỗi Layer xét độc lập.
- Muốn lọc theo `.exe` hay User SID → bắt buộc dùng nhóm **ALE**; muốn kiểm soát từng gói TCP/UDP không phụ thuộc app → dùng **Transport**.
- Luôn tạo rule cho **cả `_V4` lẫn `_V6`**, và đặt trong **`Provider` + `SubLayer` riêng**.

👉 **Đọc tiếp Phần 3:** *Filter, Weight, Action Rights & Quy Tắc Trọng Tài (Arbitration)* — câu hỏi "nếu 2 rule đánh nhau (`PERMIT` vs `BLOCK`), cái nào thắng?" sẽ được giải thích bằng toán học 64-bit rõ ràng đến từng bit.
