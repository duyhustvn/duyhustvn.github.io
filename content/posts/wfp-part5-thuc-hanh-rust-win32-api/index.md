---
title: "WFP Từ A Đến Z (Phần 5): Thực Hành Lập Trình WFP User-Mode Bằng Rust (fwpuclnt.dll)"
date: 2026-12-30T09:10:00+07:00
draft: false
description: "Hướng dẫn thực hành lập trình Windows Filtering Platform (WFP) ở User-Mode bằng Rust và crate windows-sys. Thiết kế kiến trúc sạch tách Core/Mock/Win32, quản lý bộ nhớ an toàn bằng RAII, gọi FwpmFilterEnum0, FwpmTransaction, giải mã NT Path, SID, SDDL và kiểm thử tự động."
summary: "Bắt tay vào code thật với Rust + fwpuclnt.dll: RAII chống rò rỉ bộ nhớ, liệt kê Filters/Callouts/Layers/SubLayers, thêm/xóa rule trong Transaction nguyên tử, giải mã đường dẫn ổ đĩa & SID, và chiến lược viết unit/integration test an toàn."
tags: ["WFP", "Rust", "Windows", "Win32", "Systems-Programming", "Testing"]
categories: ["Windows", "Rust", "Networking"]
series: ["Windows Filtering Platform từ A đến Z"]
series_order: 5
showTableOfContents: true
---

Bốn phần trước đã trang bị cho bạn nền tảng lý thuyết vững chắc nhất về WFP. Ở Phần 5 này, chúng ta bắt tay vào **lập trình thực tế ở User-Mode bằng Rust** (gọi thẳng `fwpuclnt.dll` qua crate `windows-sys` — không cần viết kernel driver, chạy gọn nhẹ và an toàn bộ nhớ tối đa).

---

## 1. Thiết kế kiến trúc ứng dụng WFP sạch & dễ test

Sai lầm phổ biến nhất khi viết tool Win32 là trộn thẳng mọi lệnh `unsafe` vào giao diện UI → không thể viết unit test, khó bảo trì và rất dễ quên giải phóng bộ nhớ.

Kiến trúc nên tách làm **2 tầng (2 crate trong Cargo workspace)**:

```text
wfp-manager/
├── Cargo.toml
├── wfp-core/              # Thư viện lõi (không dính UI)
│   └── src/
│       ├── model.rs       # Struct dữ liệu, validation, lọc, sort, xuất JSON/CSV
│       ├── backend.rs     # Trait WfpBackend + MockWfpBackend + Win32WfpBackend
│       ├── manager.rs     # Nghiệp vụ cấp cao + ProtectedRule safety guard
│       ├── resolve.rs     # GUID, CIDR IPv4/IPv6, NT Path -> DOS Path
│       ├── security.rs    # Parser SDDL -> Owner, DACL ACE, đánh giá bảo vệ
│       └── win32.rs       # Toàn bộ FFI unsafe gọi fwpuclnt.dll (bọc RAII)
└── wfp-gui/               # Giao diện desktop (egui / eframe)
```

### Cấu hình `wfp-core/Cargo.toml`
Chỉ bật đúng các feature cần thiết của `windows-sys`:

```toml
[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
windows-sys = { version = "0.59", features = [
    "Win32_Foundation",
    "Win32_NetworkManagement_WindowsFilteringPlatform",
    "Win32_Security",
    "Win32_Security_Authorization",
    "Win32_Storage_FileSystem",
    "Win32_System_Memory",
    "Win32_System_Rpc",
] }
```

---

## 2. Quy tắc vàng khi gọi Win32 WFP API: Bọc **RAII (`Drop`)** cho mọi handle

Trong WFP, nếu bạn mở handle rồi gặp lỗi giữa chừng (`?`) mà quên đóng hoặc quên `FwpmFreeMemory0`, chương trình sẽ rò rỉ bộ nhớ — và tệ hơn, nếu quên `Abort` transaction, BFE sẽ kẹt khóa giao dịch!

Ta dùng mẫu **RAII guard** của Rust cho 3 thứ:

```rust
use std::ffi::c_void;
use std::ptr;
use windows_sys::Win32::Foundation::{ERROR_SUCCESS, HANDLE};
use windows_sys::Win32::NetworkManagement::WindowsFilteringPlatform::{
    FwpmEngineClose0, FwpmEngineOpen0, FwpmFilterCreateEnumHandle0,
    FwpmFilterDestroyEnumHandle0, FwpmFreeMemory0, FwpmTransactionAbort0,
    FwpmTransactionBegin0, FwpmTransactionCommit0, FWPM_SESSION0,
    FWPM_SESSION_FLAG_DYNAMIC,
};
use windows_sys::Win32::System::Rpc::RPC_C_AUTHN_WINNT;

// 1. Giải phóng bộ nhớ do fwpuclnt.dll cấp phát
pub unsafe fn free_wfp_ptr<T>(p: *mut T) {
    if !p.is_null() {
        let mut raw = p as *mut c_void;
        FwpmFreeMemory0(&mut raw);
    }
}

// 2. Tự động đóng Enum Handle khi ra khỏi scope
struct FilterEnumHandle {
    engine: HANDLE,
    handle: HANDLE,
}

impl Drop for FilterEnumHandle {
    fn drop(&mut self) {
        if !self.handle.is_null() {
            unsafe { FwpmFilterDestroyEnumHandle0(self.engine, self.handle) };
        }
    }
}

// 3. Tự động Rollback Transaction nếu chưa kịp commit()
struct WfpTransaction {
    engine: HANDLE,
    committed: bool,
}

impl WfpTransaction {
    fn begin(engine: HANDLE) -> Result<Self, u32> {
        let status = unsafe { FwpmTransactionBegin0(engine, 0) };
        if status != ERROR_SUCCESS {
            return Err(status);
        }
        Ok(Self { engine, committed: false })
    }

    fn commit(mut self) -> Result<(), u32> {
        let status = unsafe { FwpmTransactionCommit0(self.engine) };
        if status != ERROR_SUCCESS {
            return Err(status);
        }
        self.committed = true;
        Ok(())
    }
}

impl Drop for WfpTransaction {
    fn drop(&mut self) {
        if !self.committed {
            unsafe { FwpmTransactionAbort0(self.engine) };
        }
    }
}
```

> **Tại sao `WfpTransaction` lại hay đến vậy?** Khi thêm rule lần đầu, bạn cần thực hiện 3 bước: tạo `Provider` → tạo `SubLayer` → tạo `Filter`. Nếu bước 3 lỗi (ví dụ sai điều kiện lọc), `Drop` tự gọi `FwpmTransactionAbort0` để hoàn tác sạch cả bước 1 và bước 2!

---

## 3. Mở phiên WFP (Dynamic mặc định)

```rust
pub fn open_engine(dynamic: bool) -> Result<HANDLE, u32> {
    let mut handle: HANDLE = ptr::null_mut();
    let mut session: FWPM_SESSION0 = unsafe { std::mem::zeroed() };
    let session_ptr = if dynamic {
        session.flags = FWPM_SESSION_FLAG_DYNAMIC;
        &session as *const FWPM_SESSION0
    } else {
        ptr::null()
    };

    let status = unsafe {
        FwpmEngineOpen0(
            ptr::null(),          // Local machine
            RPC_C_AUTHN_WINNT,    // Xác thực Windows
            ptr::null(),
            session_ptr,
            &mut handle,
        )
    };
    if status != ERROR_SUCCESS {
        return Err(status);
    }
    Ok(handle)
}
```

*(Đừng quên bọc `handle` trong struct `Win32Engine` và gọi `FwpmEngineClose0(self.handle)` trong `impl Drop`!)*

---

## 4. Liệt kê Filters theo batch (và áp dụng tương tự cho Callouts / Layers / SubLayers)

`FwpmFilterEnum0` không trả hết 1 lần mà trả theo từng lô (`BATCH_SIZE = 256`). Bạn lặp đến khi `num_returned < BATCH_SIZE`:

```rust
const BATCH_SIZE: u32 = 256;

let mut enum_handle: HANDLE = ptr::null_mut();
unsafe { FwpmFilterCreateEnumHandle0(engine, ptr::null(), &mut enum_handle) };
let _guard = FilterEnumHandle { engine, handle: enum_handle };

loop {
    let mut entries: *mut *mut FWPM_FILTER0 = ptr::null_mut();
    let mut num_returned: u32 = 0;

    let status = unsafe {
        FwpmFilterEnum0(engine, enum_handle, BATCH_SIZE, &mut entries, &mut num_returned)
    };
    if status != ERROR_SUCCESS || num_returned == 0 || entries.is_null() {
        unsafe { free_wfp_ptr(entries) };
        break;
    }

    let slice = unsafe { std::slice::from_raw_parts(entries, num_returned as usize) };
    for &filter_ptr in slice {
        if !filter_ptr.is_null() {
            let filter = unsafe { &*filter_ptr };
            // Đọc filter.filterId, filter.filterKey, filter.layerKey,
            // filter.subLayerKey, filter.action, filter.flags, filter.filterCondition...
        }
    }

    unsafe { free_wfp_ptr(entries) };
    if num_returned < BATCH_SIZE {
        break;
    }
}
```

Cùng đúng mẫu lặp này, bạn chỉ cần thay tên API để đọc toàn bộ bản đồ WFP trên máy:
- `FwpmCalloutCreateEnumHandle0` / `FwpmCalloutEnum0` / `FwpmCalloutDestroyEnumHandle0`
- `FwpmLayerCreateEnumHandle0` / `FwpmLayerEnum0` / `FwpmLayerDestroyEnumHandle0`
- `FwpmSubLayerCreateEnumHandle0` / `FwpmSubLayerEnum0` / `FwpmSubLayerDestroyEnumHandle0`

Và dùng `LookupCache` (`HashMap<GuidKey, String>`) khi gọi `FwpmLayerGetByKey0`, `FwpmSubLayerGetByKey0`, `FwpmProviderGetByKey0`, `FwpmCalloutGetByKey0` để không lặp lại hàng trăm RPC trùng nhau!

---

## 5. Ba kỹ thuật giải mã khiến dữ liệu "đọc được như người"

Dữ liệu thô từ WFP rất khó đọc nếu bạn không giải mã 3 thứ sau:

### 5.1. Đổi đường dẫn NT (`\device\harddiskvolume3\...`) → `C:\...`
Trong điều kiện `ALE_APP_ID`, Windows lưu đường dẫn ứng dụng ở dạng **NT Device Path** chữ thường (mã hóa UTF-16LE kèm null terminator trong `FWP_BYTE_BLOB`).
- Quét ký tự ổ đĩa `A:` → `Z:` bằng **`QueryDosDeviceW`**.
- Tạo bảng ánh xạ (ví dụ `\device\harddiskvolume3` → `C:`).
- Dùng **so khớp tiền tố dài nhất** (longest-prefix match, không phân biệt hoa thường) để tránh nhầm `\Device\HarddiskVolume1` với `\Device\HarddiskVolume10`!

### 5.2. Giải mã `SID` → `DOMAIN\Username`
Trong `ALE_USER_ID` (hoặc Security Descriptor), Windows lưu con trỏ `PSID`.
- Gọi `ConvertSidToStringSidW` để lấy chuỗi `S-1-5-...` (giải phóng bằng **`LocalFree`**, *không* phải `FwpmFreeMemory0`!).
- Gọi `LookupAccountSidW` để đổi ra tên tài khoản đọc được (vd `NT AUTHORITY\SYSTEM`, `BUILTIN\Administrators`).

### 5.3. Đọc ACL / Security Descriptor → chuỗi `SDDL`
Tải **theo yêu cầu (on-demand)** khi người dùng bấm chọn 1 rule/SubLayer để không làm chậm lúc liệt kê:
- Gọi `FwpmFilterGetSecurityInfoByKey0` (hoặc `SubLayer` / `Provider`) với cờ `OWNER_SECURITY_INFORMATION | GROUP_SECURITY_INFORMATION | DACL_SECURITY_INFORMATION`.
- Đổi sang SDDL bằng `ConvertSecurityDescriptorToStringSecurityDescriptorW` (dùng `SDDL_REVISION_1`, nhớ `LocalFree` chuỗi trả về và `free_wfp_ptr` cho `PSECURITY_DESCRIPTOR`!).
- Viết một hàm `parse_sddl` thuần Rust để tách `O:`, `G:`, `D:P(...)`, ánh xạ `SY/BA/BU/WD` và các bit quyền `FWPM_ACTRL_*`.

---

## 6. Thêm rule an toàn & 4 "bẫy" FFI chí mạng

### Các bẫy bộ nhớ dễ dính nhất với `FwpmFilterAdd0`
1. **Con trỏ treo (Dangling Pointer) trong điều kiện lọc:**
   - Trong `FWPM_FILTER_CONDITION0`, các kiểu `FWP_BYTE_BLOB` (`ALE_APP_ID`), `FWP_V4_ADDR_AND_MASK`, `FWP_V6_ADDR_AND_MASK`, `FWP_RANGE0` (Port Range) đều lưu **con trỏ thô**.
   - Nếu bạn tạo biến cục bộ trong vòng lặp `for` hoặc `if`, Rust sẽ `drop` nó trước khi `FwpmFilterAdd0` chạy! **Giải pháp:** gom hết vào `Option<Box<...>>` / `Vec<Box<...>>` ở scope ngoài và giữ sống cho tới **sau** khi `FwpmFilterAdd0` trả về.
2. **Đổi `.exe` → App ID đúng cách:**
   - Luôn dùng **`FwpmGetAppIdFromFileName0`** (đừng tự ghép chuỗi UTF-16LE thủ công), sao chép bytes ra `Vec<u8>`, rồi gọi `free_wfp_ptr` ngay.
3. **Validation chặn lỗi trước khi chạm BFE:**
   - Từ chối rule `BLOCK` **không có bất kỳ điều kiện nào** (tránh tự cắt mạng toàn máy!).
   - Từ chối `ALE_APP_ID` trên tầng `Transport`; từ chối `Remote IP/Port` trên `ALE_BIND_REDIRECT`.
   - Từ chối `Port` khi không chọn `TCP` hoặc `UDP`; từ chối `ICMP` với `IPv6` (và ngược lại).
4. **UAC Manifest cho `--release` nhưng KHÔNG gắn cho `cargo test`:**
   - Trong `build.rs`, chỉ nhúng manifest `requireAdministrator` khi `PROFILE == "release"`. Nếu nhúng cả vào debug test binary, `cargo test` sẽ không chạy trực tiếp được từ terminal thường!

---

## 7. Chiến lược kiểm thử an toàn (không bao giờ mất mạng)

1. **Tầng Unit & Integration với `MockWfpBackend`:**
   - Test toàn bộ bộ lọc, sort, validation theo từng Layer, parser SDDL (NULL DACL vs Empty DACL, DENY ưu tiên ALLOW), export/import JSON & CSV, so sánh snapshot (Diff engine) mà **không cần quyền Admin** và **không chạm vào firewall thật**.
2. **Tầng Live Integration (chỉ chạy khi có quyền Admin):**
   - Nếu `FwpmEngineOpen0` trả `ERROR_ACCESS_DENIED` (`5`), test tự `[SKIP]` gọn gàng.
   - Khi chạy elevated: mở **Dynamic Session**, kiểm chứng guard chặn xóa rule hệ thống thật, thêm đúng **1 rule vô hại** chặn `notepad.exe` tới IP tài liệu **RFC 5737 `192.0.2.254:65432`**, đọc lại kiểm tra điều kiện giải mã đúng, rồi xóa sạch.

---

## Tóm tắt nhanh & Bài tiếp theo

- Tách riêng `wfp-core` (logic thuần + trait `WfpBackend`) và `wfp-gui` giúp test hầu hết code không cần Admin.
- Bọc `HANDLE`, `EnumHandle`, `Transaction` bằng **RAII `Drop`** để miễn nhiễm với rò rỉ tài nguyên và kẹt transaction.
- Nắm chắc **lifetime con trỏ** cho `FWP_BYTE_BLOB` / `FWP_V4_ADDR_AND_MASK` / `FWP_RANGE0`, phân biệt `FwpmFreeMemory0` vs `LocalFree`.

👉 **Đọc tiếp Phần 6 (Bài cuối):** *Kernel Callout Driver, Local Proxy & Áp Dụng Vào Ứng Dụng Thực Tế (VPN / Parental Control)* — khi nào User-Mode chạm trần, cách các hãng thiết kế driver `.sys` + IOCTL + Local Proxy, và checklist chống bypass cho ứng dụng thực tế.
