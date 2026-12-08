---
title: "Hiểu dứt điểm cách DNS hoạt động trên Ubuntu: Từ /etc/resolv.conf, systemd-resolved đến bài toán đụng cổng 53"
date: 2026-12-05T18:10:00+07:00
draft: true
description: "Hướng dẫn chi tiết và dễ hiểu về cơ chế phân giải DNS trên Ubuntu thuần: Phân biệt Stub Resolver, Recursor và Authoritative; luồng hoạt động của glibc, /etc/hosts, /etc/resolv.conf, systemd-resolved; hiểu bản chất dải loopback 127.0.0.0/8, 2 cách xử lý lỗi đụng cổng 53 khi tự dựng DNS Server, cùng bộ lệnh debug thực chiến."
summary: "Giải mã toàn bộ luồng phân giải DNS trên Ubuntu mặc định: tại sao /etc/resolv.conf lại trỏ vào 127.0.0.53, systemd-resolved hoạt động ra sao, cách xử lý lỗi đụng cổng 53 khi cài DNS Server mà không làm mất mạng máy chủ, kèm cheat sheet lệnh debug."
tags: ["Linux", "Ubuntu", "DNS", "systemd-resolved", "Networking", "DevOps", "Troubleshooting", "Sysadmin"]
categories: ["Networking & DevOps", "Linux", "Deep Dive"]
showTableOfContents: true
---

Khi làm việc với Ubuntu Server hay VPS Linux — đặc biệt là lúc cần sửa lỗi không phân giải được tên miền hoặc tự dựng một DNS Server (như PowerDNS, `dnsdist`, CoreDNS, BIND, Pi-hole) — rất nhiều kỹ sư thường bối rối trước những câu hỏi quen thuộc:

- Tại sao mở `/etc/resolv.conf` trên Ubuntu lại chỉ thấy mỗi dòng `nameserver 127.0.0.53` thay vì `8.8.8.8` hay `1.1.1.1`?
- `systemd-resolved` thực chất làm gì? Tại sao nó luôn chiếm sẵn cổng `53`, khiến lúc bật DNS Server của mình lên thì bị báo lỗi `Address already in use`?
- Tại sao nó lại nghe ở `127.0.0.53` mà không phải `127.0.0.1` hay `0.0.0.0`?
- Khi muốn chạy DNS Server trên cổng `53` của máy Ubuntu, nên giữ nguyên `systemd-resolved` hay phải tắt nó đi? Tắt đi rồi máy Ubuntu có bị mất mạng không?

Bài viết này sẽ giải thích từ gốc tới ngọn cơ chế DNS mặc định trên một máy Ubuntu thuần, từ hành trình của một câu lệnh `curl` đơn giản cho tới cách xử lý dứt điểm bài toán cổng `53` khi vận hành thực tế.

---

## 1. Phân biệt 3 vai trò trong thế giới DNS

Trước khi đi vào Ubuntu, cần phân biệt rõ 3 vai trò mà người mới rất hay gom chung dưới cái tên "DNS server":

| Vai trò | Nó làm gì? | Ví dụ thực tế |
| :--- | :--- | :--- |
| **Stub Resolver** | Nằm trên chính máy người dùng/server, **không tự đi hỏi Internet**. Chỉ nhận yêu cầu từ ứng dụng rồi chuyển tiếp lên Recursor (thường kèm bộ nhớ đệm cache). | `systemd-resolved` trên Ubuntu (`127.0.0.53:53`) |
| **Recursive Resolver (Recursor)** | Nhận câu hỏi kiểu *"example.com có IP là gì?"*, tự đi hỏi tuần tự từ Root Server → `.com` → DNS của `example.com` để tìm ra câu trả lời cuối cùng. | `1.1.1.1` (Cloudflare), `8.8.8.8` (Google), PowerDNS Recursor, Unbound |
| **Authoritative Server** | Nơi nắm giữ **dữ liệu gốc (zone)** của một tên miền cụ thể; không đi hỏi hộ cho tên miền của người khác. | Cloudflare DNS, AWS Route 53, PowerDNS Authoritative |

> 💡 **Điểm mấu chốt cần nhớ:**
> Một máy Ubuntu mới cài **chỉ chạy Stub Resolver** (`systemd-resolved`) để phục vụ các chương trình chạy bên trong chính máy đó. Khi bạn cài `dnsdist`, PowerDNS hay BIND, bạn đang dựng thêm một **DNS Server** để phục vụ truy vấn cho các máy khác ngoài mạng.

---

## 2. Chuyện gì xảy ra khi bạn gõ `curl https://example.com` trên Ubuntu?

Khi một chương trình trên Linux (`curl`, `apt`, `ssh`, `python`, app backend...) cần đổi tên miền thành địa chỉ IP, nó gọi hàm chuẩn `getaddrinfo()` của thư viện hệ thống `glibc`. Luồng xử lý diễn ra tuần tự như sau:

{{< mermaid >}}
flowchart TD
    A["App trên Ubuntu (curl, apt, ssh...)"] --> B["glibc đọc /etc/nsswitch.conf"]
    B --> C{"Bước 1: Tìm trong /etc/hosts?"}
    C -- "Có" --> R["Trả IP ngay cho App"]
    C -- "Không" --> D["Bước 2: Đọc /etc/resolv.conf"]
    D --> E["Thấy nameserver 127.0.0.53"]
    E --> F["Gửi gói UDP/TCP 53 tới systemd-resolved"]
    F --> G{"Có trong Cache RAM?"}
    G -- "Có" --> R
    G -- "Không" --> H["Gửi lên DNS upstream của card mạng (DHCP / Netplan)"]
    H --> I["DNS Server bên ngoài (ISP, 1.1.1.1, 8.8.8.8...)"]
    I --> J["Nhận IP và lưu Cache"]
    J --> R

    style A fill:#1e293b,stroke:#475569,stroke-width:2px,color:#fff
    style F fill:#0f4c81,stroke:#38bdf8,stroke-width:2px,color:#fff
    style R fill:#065f46,stroke:#34d399,stroke-width:2px,color:#fff
{{< /mermaid >}}

### Đi qua từng bước cụ thể

1. **Đọc thứ tự tra cứu ở `/etc/nsswitch.conf`:**
   File này quy định thứ tự nguồn dữ liệu cho `glibc`. Dòng liên quan đến tên miền thường có dạng:
   ```text
   hosts: files dns
   ```
   Nghĩa là: tìm trong `files` (`/etc/hosts`) trước; nếu không thấy mới hỏi qua `dns`.

2. **Kiểm tra `/etc/hosts`:**
   Đây là bảng ánh xạ tĩnh dạng `IP  tên_miền` (ví dụ `127.0.0.1 localhost`). Nếu khớp, kết quả được trả về tức thì mà không gửi bất kỳ gói mạng nào.

3. **Đọc `/etc/resolv.conf`:**
   Trên Ubuntu mặc định, file này chứa:
   ```text
   nameserver 127.0.0.53
   options edns0 trust-ad
   ```
   Ứng dụng sẽ gửi gói truy vấn DNS (UDP cổng `53`) tới địa chỉ `127.0.0.53:53` — nơi `systemd-resolved` đang lắng nghe.

4. **`systemd-resolved` xử lý và chuyển tiếp:**
   - Kiểm tra **cache trong RAM**: nếu tên miền vừa hỏi gần đây và còn hạn (TTL), trả về ngay lập tức.
   - Nếu chưa có trong cache: chuyển truy vấn ra **DNS upstream** mà card mạng (ví dụ `eth0` / `eno1`) nhận được từ DHCP hoặc cấu hình Netplan (chẳng hạn `1.1.1.1`, `8.8.8.8`, hoặc DNS của nhà cung cấp VPS), rồi trả kết quả lại cho ứng dụng.

---

## 3. Giải mã `/etc/resolv.conf` và `systemd-resolved`

### Tại sao Ubuntu không ghi thẳng `nameserver 8.8.8.8` vào `/etc/resolv.conf`?

Kiểu truyền thống (ghi thẳng IP DNS vào `/etc/resolv.conf`) gặp 3 bất tiện lớn:
1. **Dễ bị ghi đè lẫn nhau:** Khi máy có nhiều card mạng (LAN, WiFi, mạng nội bộ, đường hầm mạng...), các dịch vụ cấu hình mạng dễ tranh nhau ghi đè cùng một file `/etc/resolv.conf`.
2. **Không quản lý DNS theo từng card mạng:** Với một file duy nhất, hệ điều hành không thể cấu hình riêng DNS cho từng interface (ví dụ card mạng nội bộ dùng DNS riêng cho tên miền nội bộ, card mạng ngoài dùng DNS công cộng).
3. **Không có cache dùng chung:** Mỗi lần một chương trình chạy lên lại phải gửi truy vấn DNS mới ra ngoài mạng.

`systemd-resolved` đứng giữa làm **một đầu mối quản lý DNS tập trung** để giải quyết cả 3 vấn đề đó.

### Các chế độ của `/etc/resolv.conf` trên Ubuntu

Thực tế `/etc/resolv.conf` trên Ubuntu mặc định không phải file bình thường mà là một **symlink** (liên kết mềm). Kiểm tra bằng `ls -la /etc/resolv.conf`:

| `/etc/resolv.conf` trỏ tới đâu? | Chế độ | Ý nghĩa |
| :--- | :--- | :--- |
| `../run/systemd/resolve/stub-resolv.conf` | **Stub (mặc định Ubuntu)** | Ghi `nameserver 127.0.0.53`. Mọi truy vấn đi qua `systemd-resolved`. |
| `../run/systemd/resolve/resolv.conf` | **Uplink** | Chứa thẳng danh sách DNS upstream thật (do DHCP/Netplan cấp). Bỏ qua stub `127.0.0.53`. |
| File văn bản tĩnh (không phải symlink) | **Static** | Người quản trị tự viết tay (ví dụ ghi thẳng `nameserver 1.1.1.1`); `systemd-resolved` không ghi đè. |

### Cấu hình của `systemd-resolved` nằm ở đâu?

`systemd-resolved` tổng hợp cấu hình từ 2 nguồn:

1. **Cấu hình tĩnh trên đĩa (ưu tiên từ thấp tới cao):**
   - `/etc/systemd/resolved.conf`: File cấu hình chính (mặc định toàn bộ các dòng đều được comment, dùng giá trị mặc định của hệ thống với `DNSStubListener=yes`).
   - `/etc/systemd/resolved.conf.d/*.conf`: Thư mục chứa các file **drop-in** ghi đè từng phần cấu hình theo thứ tự bảng chữ cái (cách khuyến nghị khi muốn tùy chỉnh mà không sửa trực tiếp file gốc).
2. **Cấu hình động theo từng card mạng (per-link):**
   - Do `Netplan` (`/etc/netplan/*.yaml`), `systemd-networkd` (nhận qua DHCP) hoặc `NetworkManager` đẩy trực tiếp vào `systemd-resolved` lúc card mạng khởi động.

> 💡 **2 lệnh xem cấu hình chuẩn nhất:**
> - Xem cấu hình tĩnh sau khi đã gộp file gốc và mọi drop-in:
>   ```bash
>   systemd-analyze cat-config systemd/resolved.conf
>   ```
> - Xem trạng thái DNS thực tế đang chạy (cả Global lẫn từng card mạng như `eno1`/`eth0`):
>   ```bash
>   resolvectl status
>   ```

---

## 4. Bản chất dải Loopback `127.0.0.0/8` và lỗi đụng cổng 53

Đây là kiến thức cốt lõi giúp bạn xử lý dứt điểm lỗi `Address already in use` mỗi khi dựng DNS Server trên Ubuntu.

### Loopback không chỉ có mỗi `127.0.0.1`!

Trên Linux, toàn bộ dải **`127.0.0.0/8`** (từ `127.0.0.1` đến `127.255.255.254`) đều là địa chỉ cục bộ trên interface `lo`:
- Chỉ các tiến trình chạy **trên chính máy Linux đó** mới gửi gói tin tới được.
- Bên ngoài Internet **không bao giờ** kết nối vào được dải này (đảm bảo `systemd-resolved` không bao giờ bị lộ ra ngoài thành open resolver).
- Nhiều tiến trình có thể **cùng lắng nghe cổng 53** miễn là mỗi tiến trình bind một địa chỉ IP khác nhau!

Đó là lý do `systemd-resolved` cố tình chọn **`127.0.0.53:53`** thay vì `127.0.0.1:53` (để nhường `127.0.0.1:53` cho phần mềm khác nếu cần).

### Tại sao bind `0.0.0.0:53` lại báo lỗi `Address already in use`?

Giả sử VPS Ubuntu của bạn có IP public là `205.0.1.100` (trên card `eno1`). Khi bạn chạy một DNS Server mới:

| Địa chỉ DNS Server bind | Ý nghĩa đối với Linux Kernel | Có đụng `127.0.0.53:53` không? |
| :--- | :--- | :--- |
| `0.0.0.0:53` | Chiếm cổng `53` trên **TẤT CẢ mọi IPv4** của máy (bao gồm cả `eno1`, `lo`, `127.0.0.53`...) | **CÓ — Lỗi ngay**, vì `127.0.0.53:53` đang thuộc về `systemd-resolved`. |
| `205.0.1.100:53` | Chỉ nghe duy nhất trên IP public `205.0.1.100` của card `eno1` | **KHÔNG — Chạy song song hoàn toàn bình thường.** |
| `127.0.0.1:53` | Chỉ nghe trên `127.0.0.1` (khác `127.0.0.53`) | **KHÔNG** (nhưng máy bên ngoài không gọi tới được). |

---

## 5. Thực chiến: 2 cách xử lý cổng 53 khi tự dựng DNS Server trên Ubuntu

Khi bạn muốn cài một DNS Server (ví dụ `dnsdist`, PowerDNS, BIND, CoreDNS...) lên máy Ubuntu có IP public `205.0.1.100` để phục vụ client bên ngoài qua cổng `53`, bạn có **2 cách làm rõ ràng**:

### Cách 1: Bind đích danh IP của card mạng — Không cần tắt `systemd-resolved`

Cấu hình DNS Server chỉ nghe trên `205.0.1.100:53` thay vì `0.0.0.0:53`. Lúc này `systemd-resolved` (`127.0.0.53:53`) và DNS Server của bạn (`205.0.1.100:53`) hoạt động hoàn toàn độc lập:

{{< mermaid >}}
flowchart LR
    subgraph VPS ["VPS Ubuntu (205.0.1.100)"]
        APP["App trên VPS (apt, curl...)"] -->|"/etc/resolv.conf"| RES["systemd-resolved<br/>127.0.0.53:53"]
        RES -->|"DNS từ DHCP / Netplan"| ISP["DNS Upstream (1.1.1.1 / ISP)"]

        DNS["DNS Server tự dựng<br/>(dnsdist / BIND / CoreDNS)<br/>205.0.1.100:53"]
    end

    CLIENT["Client ngoài Internet"] -->|"UDP/TCP 53"| DNS
    DNS -->|"Phân giải Internet"| ROOT["Internet DNS"]

    style RES fill:#0f4c81,stroke:#38bdf8,stroke-width:2px,color:#fff
    style DNS fill:#065f46,stroke:#34d399,stroke-width:2px,color:#fff
{{< /mermaid >}}

- **Ưu điểm:** Không cần đụng vào cấu hình mạng hệ thống; cực kỳ an toàn, không bao giờ lo máy Ubuntu tự mất khả năng phân giải tên miền kể cả khi bạn tắt DNS Server tự dựng.
- **Lưu ý nhỏ:** Khi đứng ngay trên VPS để test DNS Server bằng `dig`, bạn gõ `dig @205.0.1.100 example.com` (chứ không phải `dig @127.0.0.1`).

### Cách 2: Tắt `DNSStubListener` để DNS Server tự do bind `0.0.0.0:53`

Phù hợp khi bạn dựng **máy chủ DNS chuyên dụng** và muốn DNS Server nghe trên `0.0.0.0:53` (cả IP public lẫn `127.0.0.1`).

1. Tắt stub listener `127.0.0.53:53` của `systemd-resolved`:
   ```bash
   sudo mkdir -p /etc/systemd/resolved.conf.d
   printf '[Resolve]\nDNSStubListener=no\n' | sudo tee /etc/systemd/resolved.conf.d/no-stub.conf
   sudo systemctl restart systemd-resolved
   ```
2. **Đừng quên bước trỏ lại `/etc/resolv.conf`!** Nếu `/etc/resolv.conf` vẫn trỏ vào `stub-resolv.conf` (`127.0.0.53`) trong khi stub đã tắt, chính máy Ubuntu sẽ không phân giải được tên miền nữa. Chuyển symlink sang file uplink thật:
   ```bash
   sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
   ```
   *(Hoặc tạo file tĩnh `/etc/resolv.conf` ghi `nameserver 1.1.1.1` / `nameserver 8.8.8.8` nếu muốn cố định DNS cho máy host).*
3. Kiểm tra cổng `53` đã trống hoàn toàn:
   ```bash
   sudo ss -lunpt 'sport = :53'
   ```
   Lúc này DNS Server của bạn có thể bind `0.0.0.0:53` thoải mái, còn bản thân máy Ubuntu vẫn ra mạng bình thường qua DNS uplink trong `/etc/resolv.conf`.

---

## 6. Một điểm hay gây bẫy: Docker Container phân giải DNS như thế nào?

Khi chạy container bằng bridge network mặc định của Docker trên Ubuntu:
- Mỗi container có **network namespace** và interface `lo` riêng, nên địa chỉ `127.0.0.53` bên trong container **không thể** chạm tới `systemd-resolved` của máy host.
- Docker Daemon xử lý điều này bằng cách phát hiện `/etc/resolv.conf` của host đang chỉ vào loopback (`127.0.0.53`), sau đó nó tự đọc danh sách DNS upstream thật từ `/run/systemd/resolve/resolv.conf` (hoặc fallback sang `8.8.8.8` / `8.8.4.4` nếu không có IP non-loopback) để gắn vào `/etc/resolv.conf` bên trong container.
- Ngược lại, với các container chạy **`network_mode: host`**, container dùng chung hoàn toàn mạng và interface `lo` với máy host, nên hoạt động y hệt tiến trình cài trực tiếp trên Ubuntu.

---

## 7. Bộ lệnh bỏ túi để kiểm tra & debug DNS trên Ubuntu

| Mục đích | Lệnh | Ghi chú |
| :--- | :--- | :--- |
| Xem tiến trình nào đang giữ cổng 53 | `sudo ss -lunpt 'sport = :53'` | Chú ý cột `Local Address:Port` và `Process` |
| Xem DNS nào đang có hiệu lực | `resolvectl status` | Xem cả phần `Global` lẫn từng card mạng (`eno1`, `eth0`...) |
| Hỏi DNS đúng theo luồng `systemd-resolved` | `resolvectl query example.com` | Hiện rõ câu trả lời lấy từ DNS server nào và card mạng nào |
| Xem thống kê cache & xoá cache | `resolvectl statistics`<br>`sudo resolvectl flush-caches` | Hữu ích khi vừa đổi DNS nhưng vẫn dính kết quả cũ trong cache |
| Xem toàn bộ config `resolved.conf` sau khi gộp drop-in | `systemd-analyze cat-config systemd/resolved.conf` | Phát hiện ngay file trong `resolved.conf.d/` đang ghi đè |
| Hỏi thẳng một DNS server cụ thể | `dig @205.0.1.100 example.com`<br>`dig @1.1.1.1 example.com +short` | Bỏ qua `/etc/resolv.conf` và `/etc/hosts` |
| Truy vết hành trình phân giải từ Root → Authoritative | `dig +trace example.com` | Nhìn trực quan cách Recursor tìm IP qua từng tầng DNS |
| Kiểm tra giống hệt cách ứng dụng (`glibc`) phân giải | `getent ahosts example.com` | Có tính cả `/etc/hosts` theo thứ tự `/etc/nsswitch.conf` |

> 💡 **Mẹo nhớ nhanh để tránh nhầm lẫn khi debug:**
> - `dig example.com` **bỏ qua `/etc/hosts`**, chỉ gửi gói tin thẳng tới DNS server trong `/etc/resolv.conf`.
> - `getent ahosts example.com` (cũng như `curl`, `ping`, `ssh`) đi qua `glibc` → **đọc `/etc/hosts` trước**, sau đó mới hỏi DNS.
> - Vì vậy nếu bạn vừa thêm dòng mới vào `/etc/hosts` mà gõ `dig` không thấy ăn thì đó là hành vi bình thường của `dig` — hãy kiểm tra bằng `getent ahosts`!
