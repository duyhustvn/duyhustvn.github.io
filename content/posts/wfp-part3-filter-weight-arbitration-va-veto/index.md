---
title: "WFP Từ A Đến Z (Phần 3): Filter, Weight, Action Rights & Quy Tắc Trọng Tài (Arbitration)"
date: 2026-12-30T08:50:00+07:00
draft: false
description: "Giải mã toàn bộ quy tắc phân xử xung đột trong Windows Filtering Platform: cấu trúc một FWPM_FILTER0, công thức 64-bit của effectiveWeight (FWP_EMPTY, FWP_UINT8, FWP_UINT64), Soft vs Hard Action với cờ FWPM_FILTER_FLAG_CLEAR_ACTION_RIGHT và ngoại lệ Callout Veto."
summary: "Khi một rule bảo PERMIT và một rule khác bảo BLOCK, WFP chọn cái nào? Tìm hiểu tận gốc effectiveWeight 64-bit, thứ tự ưu tiên SubLayer vs Filter, Soft/Hard Permit, cờ CLEAR_ACTION_RIGHT và cơ chế Callout Veto."
tags: ["WFP", "Windows", "Security", "Firewall", "Networking", "Arbitration"]
categories: ["Windows", "Networking", "Security"]
series: ["Windows Filtering Platform từ A đến Z"]
series_order: 3
showTableOfContents: true
---

Ở [Phần 2](/posts/wfp-part2-layers-sublayers-va-thu-tu-xu-ly/), ta đã biết gói tin lần lượt đi qua các `Layer` và trong mỗi `Layer` có nhiều `SubLayer`. Câu hỏi tiếp theo là câu hỏi kinh điển nhất của mọi kỹ sư làm Firewall, VPN hay Parental Control:

> **"Nếu có 10 rule cùng khớp một kết nối — vài cái bảo `PERMIT`, vài cái bảo `BLOCK`, lại thêm 1 cái `CALLOUT_TERMINATING` — cuối cùng Windows nghe theo rule nào?"**

Quy trình phân xử đó trong WFP gọi là **Filter Arbitration** (trọng tài lọc). Hiểu sai nó, bạn sẽ tốn hàng giờ debug kiểu *"tôi đã đặt `weight = 15` mà sao vẫn bị chặn?!"*.

---

## 1. Giải phẫu một `Filter` (`FWPM_FILTER0`)

Mỗi rule WFP thực chất là một struct `FWPM_FILTER0` gồm các thành phần chính:

| Trường | Ý nghĩa | Ghi chú quan trọng |
| :--- | :--- | :--- |
| **`filterId`** | Số nguyên `u64` do BFE cấp tự động | **KHÔNG** phải thứ tự ưu tiên! Chỉ là ID runtime. |
| **`filterKey`** | GUID duy nhất (`{...}`) | Dùng để tìm/xóa/so sánh rule ổn định. |
| **`layerKey`** | GUID của Layer | Xác định trạm kiểm soát nào. |
| **`subLayerKey`** | GUID của SubLayer | Xác định nằm trong ngăn luật nào. |
| **`providerKey`** | GUID của Provider (tùy chọn) | Xác định chủ sở hữu rule. |
| **`weight`** | Độ ưu tiên bạn *đề nghị* | Kiểu `FWP_EMPTY`, `FWP_UINT8` (`0..=15`) hoặc `FWP_UINT64`. |
| **`effectiveWeight`** | Độ ưu tiên `u64` **thực tế** BFE tính ra | Giá trị thật dùng để so sánh trong cùng SubLayer! |
| **`flags`** | Các cờ hành vi | `PERSISTENT`, `BOOTTIME`, `CLEAR_ACTION_RIGHT`, `DISABLED`... |
| **`filterCondition`** | Danh sách điều kiện (phép **AND**) | Nếu **rỗng (0 điều kiện)** = khớp 100% traffic trên Layer đó! |
| **`action`** | `PERMIT`, `BLOCK`, hoặc `CALLOUT_*` | Quyết định áp dụng khi mọi điều kiện đều khớp. |

*(Lưu ý: các điều kiện trong **1 filter** kết nối với nhau bằng phép **AND**. Muốn làm phép **OR** — ví dụ chặn port `80` HOẶC port `443` — bạn tạo 2 filter riêng).*

---

## 2. Giải mã toán học 64-bit của `effectiveWeight`

Bên trong BFE, **mọi** filter cuối cùng đều được quy đổi về một con số nguyên không dấu 64-bit gọi là **`effectiveWeight`** (giá trị càng lớn → ưu tiên càng cao). Có đúng **3 cách** bạn chỉ định `weight` khi tạo filter:

### Cách 1: `FWP_EMPTY` (Để Windows tự tính)
- BFE tự chấm điểm độ cụ thể của điều kiện (filter có nhiều điều kiện hẹp hơn như IP `/32` + Port sẽ được điểm cao hơn filter rỗng) và gán `effectiveWeight` vào khoảng:

$$0 \le \text{effectiveWeight} < 2^{60}$$

*(Tức là **4 bit cao nhất** luôn bằng `0000`!).*

### Cách 2: `FWP_UINT8` (Giá trị `0` đến `15`)
- Bạn chia không gian 64-bit thành **16 bậc ưu tiên lớn** (`0..=15`).
- BFE lấy giá trị `w` bạn truyền vào nhét vào **4 bit cao nhất** (bits 63..60), còn 60 bit thấp vẫn tự tính như `FWP_EMPTY`:

$$w \times 2^{60} \le \text{effectiveWeight} < (w + 1) \times 2^{60}$$

Hãy xem con số thực tế (rất dễ gặp khi soi rule Windows!):
- Rule có `weight = EMPTY` → nằm ở bậc **`0`**.
- Rule có `weight = 1` → `effectiveWeight` ≈ `1,152,921,504,606,846,976` (tức khoảng $1 \times 2^{60}$).
- Rule có `weight = 15` → nằm trong dải $[15 \times 2^{60}, 16 \times 2^{60})$ — **chắc chắn cao hơn mọi rule `EMPTY` và mọi rule `0..=14`!**

### Cách 3: `FWP_UINT64` (Tự đặt trực tiếp cả 64 bit)
- BFE dùng thẳng con số `u64` bạn đưa vào (từ `0` đến `u64::MAX = 18,446,744,073,709,551,615`).
- Thường dùng khi bạn muốn kiểm soát tuyệt đối thứ tự giữa các filter trong **chính SubLayer của mình**.

> **Ghi nhớ cực quan trọng:** `filter.weight` / `effectiveWeight` **chỉ dùng để phân thắng thua giữa các filter nằm trong CÙNG MỘT SubLayer!** Nó không bao giờ giúp thắng một filter nằm ở SubLayer khác có `SubLayer.weight` cao hơn.

---

## 3. Trọng tài 2 cấp: Bên trong SubLayer vs Giữa nhiều SubLayer

Trong **một Layer bất kỳ**, WFP chạy thuật toán trọng tài theo đúng 2 cấp:

{{< mermaid >}}
flowchart TB
    Start["Gói tin đi vào 1 Layer"] --> SortSub["Sắp xếp các SubLayer theo<br/>SubLayer.weight GIẢM DẦN (65535 → 0)"]
    SortSub --> Sub1["SubLayer có weight cao nhất"]
    Sub1 --> Pick["Tìm filter khớp có effectiveWeight cao nhất<br/>(Filter thấp hơn trong SubLayer này KHÔNG chạy!)"]
    Pick --> Action1["Ghi kết quả tạm (PERMIT/BLOCK)<br/>và kiểm tra cờ FWPS_RIGHT_ACTION_WRITE"]
    Action1 --> NextSub{"Còn SubLayer weight<br/>thấp hơn không?"}
    NextSub -->|"Có"| Sub2["SubLayer kế tiếp (đánh giá độc lập)"]
    Sub2 --> Pick2["Tìm filter khớp có effectiveWeight cao nhất"]
    Pick2 --> Arb["Phân xử với kết quả tạm<br/>(Soft/Hard Action & Callout Veto)"]
    Arb --> NextSub
    NextSub -->|"Hết"| Final["Quyết định cuối cùng của Layer"]
{{< /mermaid >}}

### Cấp 1 — Bên trong CÙNG một SubLayer
- BFE tìm filter **terminating** (gồm `PERMIT`, `BLOCK`, `CALLOUT_TERMINATING`) có `effectiveWeight` **cao nhất** mà khớp điều kiện.
- **Đúng 1 filter thắng** cho SubLayer đó. Các filter terminating khác thấp hơn trong **cùng SubLayer** **không được chạy** (kể cả callout!).
- *(Ngoại lệ: **`CALLOUT_INSPECTION`** chỉ quan sát chứ không ra phán quyết nên vẫn có thể chạy để ghi log/giám sát).*

### Cấp 2 — Giữa NHIỀU SubLayer khác nhau (trong cùng 1 Layer)
- BFE lần lượt đi từ `SubLayer` có `SubLayer.weight` **cao nhất** (`65535`) xuống **thấp nhất** (`0`).
- **Điểm khiến nhiều người bất ngờ:** Dù SubLayer trên đã chọn `PERMIT`, BFE **vẫn tiếp tục chạy** các SubLayer thấp hơn!

---

## 4. Soft Action, Hard Action (`CLEAR_ACTION_RIGHT`) & `Veto`

Vậy làm sao WFP phân xử khi SubLayer cao bảo `PERMIT` mà SubLayer thấp lại bảo `BLOCK` (hoặc ngược lại)? Microsoft dùng một cờ nội bộ tên là **`FWPS_RIGHT_ACTION_WRITE`** (quyền ghi lại hành động):

- **Soft Action** *(mặc định khi **không** gắn cờ `FWPM_FILTER_FLAG_CLEAR_ACTION_RIGHT`)*:
  - Cờ `FWPS_RIGHT_ACTION_WRITE` vẫn được **bật**.
  - Các SubLayer thấp hơn **được quyền ghi đè** kết quả tạm đó.
- **Hard Action** *(khi **có** gắn cờ **`FWPM_FILTER_FLAG_CLEAR_ACTION_RIGHT`**)*:
  - BFE **xóa cờ `FWPS_RIGHT_ACTION_WRITE`**.
  - Các filter thường ở SubLayer thấp hơn thấy mất quyền ghi sẽ **không thể ghi đè** được nữa.

### Bảng phân xử chuẩn của Microsoft Learn

| Hành động của SubLayer **cao hơn** | Hành động của SubLayer **thấp hơn** | Kết quả cuối |
| :--- | :--- | :--- |
| **Soft `PERMIT`** | `BLOCK` | **`BLOCK`** *(bị ghi đè)* |
| **Hard `PERMIT`** (`CLEAR_ACTION_RIGHT`) | `BLOCK` thường | **`PERMIT`** *(được bảo vệ trước override thường)* |
| **Hard `PERMIT`** (`CLEAR_ACTION_RIGHT`) | **Callout `Veto` (`BLOCK`)** | **`BLOCK`** *(callout vẫn veto được!)* |
| **Soft `BLOCK`** | `PERMIT` | **`PERMIT`** *(bị ghi đè)* |
| **Hard `BLOCK`** (`CLEAR_ACTION_RIGHT`) | `PERMIT` (kể cả Hard) | **`BLOCK`** *(chặn cứng tuyệt đối)* |

### `Veto` là gì? (Điểm đắt giá nhất trong WFP!)
Theo tài liệu Microsoft Docs về *Filter Arbitration*, **Veto** là quyền đặc biệt của **kernel callout filter**:
- Ngay cả khi một SubLayer có `weight` cao hơn đã phát ra **Hard `PERMIT`** (xóa `FWPS_RIGHT_ACTION_WRITE`), WFP **vẫn gọi** hàm `classifyFn` của callout ở SubLayer thấp hơn.
- Nếu callout đó viết đúng kiểu mẫu chuẩn kiểm tra `if (!(classifyOut->rights & FWPS_RIGHT_ACTION_WRITE)) return;`, nó sẽ lịch sự tôn trọng Hard Permit.
- Nhưng nếu callout **chủ động trả `FWP_ACTION_BLOCK` bất chấp quyền ghi đã bị xóa**, hành động đó được gọi là **Veto** — gói tin **vẫn bị chặn**!

> **Ý nghĩa thiết kế thực tế:** Với các ứng dụng bảo mật nghiêm túc (như **Firewall doanh nghiệp, Antivirus, Parental Control**), việc chỉ dùng static rule User-Mode có thể gặp xung đột từ rule của app khác có quyền Admin. Một **kernel callout driver** kết hợp **SubLayer weight cao** + **`Hard BLOCK`** mang lại độ chắc chắn cao hơn hẳn.

---

## 5. Bốn hiểu lầm tai hại thường gặp (hãy tránh ngay!)

1. **"Đặt `filter.weight = u64::MAX` là thắng hết mọi rule trên máy!"**
   - **Sai.** `filter.weight` chỉ so trong **cùng 1 SubLayer**. Nếu bạn đặt rule trong SubLayer có `weight = 100`, một SubLayer khác `weight = 50000` vẫn được xét trước bạn dù filter trong đó chỉ có `weight = 1`.
2. **"Tôi đặt `PERMIT` weight `15` ở `ALE_AUTH_CONNECT`, sao gói vẫn bị chặn?"**
   - **Hai lý do phổ biến:** (a) rule chặn nằm ở **Layer khác** (như `OUTBOUND_TRANSPORT`), hoặc (b) rule chặn nằm ở **SubLayer khác** (và bạn không dùng Hard Permit — hoặc bên kia là Callout có veto).
3. **"Filter ID càng nhỏ/càng lớn càng chạy trước?"**
   - **Sai.** `filterId` chỉ là số thứ tự cấp phát, không liên quan gì tới ưu tiên.
4. **"Hard Permit (`CLEAR_ACTION_RIGHT`) sẽ bỏ qua không cho các callout khác chạy nữa?"**
   - **Sai.** WFP vẫn gọi callout ở SubLayer thấp hơn; nó chỉ xóa quyền ghi `FWPS_RIGHT_ACTION_WRITE` chứ không tắt lời gọi hàm `classifyFn`. Chỉ có thắng **trong cùng 1 SubLayer** mới ngăn các filter terminating thấp hơn trong SubLayer đó chạy.

---

## Tóm tắt nhanh & Bài tiếp theo

- Trong **1 SubLayer**: chỉ **1 filter terminating** có `effectiveWeight` cao nhất thắng.
- `FWP_EMPTY` ∈ $[0, 2^{60})$; `FWP_UINT8 = w` ∈ $[w \times 2^{60}, (w+1) \times 2^{60})$.
- Giữa **nhiều SubLayer** (cùng 1 Layer): xét theo **`SubLayer.weight` giảm dần**; tất cả SubLayer đều được chạy qua.
- `FWPM_FILTER_FLAG_CLEAR_ACTION_RIGHT` tạo **Hard Action** bằng cách xóa `FWPS_RIGHT_ACTION_WRITE` — nhưng **callout vẫn có thể *veto* `BLOCK`**.
- **Không** có so sánh ưu tiên xuyên qua các `Layer` khác nhau.

👉 **Đọc tiếp Phần 4:** *Session, Persistence, Boot-Time & Bảo Mật ACL (SDDL)* — hiểu vì sao có lỗi `FWP_E_WRONG_SESSION`, cách rule sống qua reboot, và cách đọc/khóa ACL để không bị app khác chèn hay xóa mất rule của bạn.
