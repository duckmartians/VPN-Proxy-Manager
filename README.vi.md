<h1 align="center">VPN Proxy Manager: Biến cấu hình VPN WireGuard thành proxy SOCKS5 và HTTP</h1>

<p align="center"><b>Biến cấu hình VPN WireGuard thành proxy SOCKS5 và HTTP trên máy. Chạy nhiều proxy cùng lúc, mỗi cái một cổng và một IP đi ra riêng, không đổi mạng của cả máy.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-setup.exe"><img alt="VPN Proxy Manager: Tải về Windows" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://apps.microsoft.com/detail/XPDL3R9QLRCS3Z"><img alt="VPN Proxy Manager: Tải về Microsoft Store" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Microsoft%20Store-0067B8?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-mac-arm64.dmg"><img alt="VPN Proxy Manager: Tải về Mac Apple Silicon" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-mac-intel.dmg"><img alt="VPN Proxy Manager: Tải về Mac Intel" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Mac%20Intel-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/vpn-proxy-manager/"><img alt="Trang web" src="https://img.shields.io/badge/Trang%20web-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/vpn-proxy-manager/"><img alt="VPN Proxy Manager - Biến cấu hình VPN WireGuard thành proxy SOCKS5 và HTTP" src="docs/screenshots/vi/cover.webp" width="860"></a></p>

Ứng dụng Windows và macOS miễn phí biến tệp WireGuard .conf (Proton VPN, Mullvad, Surfshark, Cloudflare WARP…) thành proxy SOCKS5 và HTTP trên máy. Nhiều proxy cùng lúc, mỗi cái một IP đi ra, không đổi mạng của cả máy.

**Hướng dẫn đầy đủ, ảnh và video: [duckspace.net/vpn-proxy-manager](https://duckspace.net/vpn-proxy-manager/)**

---

## Bắt đầu

### Cài đặt

#### Windows

1. Tải **[VPN-Proxy-Manager-setup.exe](https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-setup.exe)** (Windows 10 hoặc 11, 64-bit). Bộ cài có chữ ký số của **DUCKMARTIANS**. Hoặc cài từ **[Microsoft Store](https://apps.microsoft.com/detail/XPDL3R9QLRCS3Z)**.
2. Chạy bộ cài. Ứng dụng cài cho riêng tài khoản Windows của bạn, không cần quyền quản trị.
3. Lần đầu ứng dụng mở bằng tiếng Anh. Vào **Settings** (Cài đặt) để chọn tiếng Việt và giao diện sáng hoặc tối.

#### macOS

1. Tải đúng tệp cho máy Mac của bạn (cần macOS 11 Big Sur trở lên):
   - Chip Apple Silicon (M1, M2, M3, M4...): **[VPN-Proxy-Manager-mac-arm64.dmg](https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-mac-arm64.dmg)**
   - Chip Intel: **[VPN-Proxy-Manager-mac-intel.dmg](https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-mac-intel.dmg)**

   Không chắc máy dùng chip gì? Bấm logo Apple ở góc trên trái > **Giới thiệu về máy Mac này** (About This Mac). Dòng "Chip: Apple M..." là Apple Silicon, dòng "Bộ xử lý: Intel" là Intel.
2. Bấm đúp vào tệp `.dmg`. Trong cửa sổ hiện ra, kéo biểu tượng **VPN Proxy Manager** thả vào thư mục **Applications**. Xong thì bấm nút ⏏ cạnh ổ đĩa ở thanh bên Finder để tháo ổ.
3. Mở **VPN Proxy Manager** trong thư mục Applications (hoặc Launchpad / Spotlight). Luôn mở từ Applications, đừng mở thẳng bên trong tệp `.dmg`.
4. Lần đầu, macOS sẽ chặn vì ứng dụng chưa được Apple công chứng (notarize). Cho phép một lần:
   - **macOS 15 Sequoia trở lên:** bấm **Xong** (Done) ở hộp cảnh báo, mở **Cài đặt hệ thống > Quyền riêng tư & Bảo mật** (System Settings > Privacy & Security), kéo xuống dòng báo về VPN Proxy Manager và bấm **Vẫn mở** (Open Anyway), rồi xác nhận bằng mật khẩu hoặc Touch ID.
   - **macOS 14 Sonoma trở xuống:** trong Applications, bấm chuột phải (hoặc giữ Control rồi bấm) vào **VPN Proxy Manager**, chọn **Mở** (Open), rồi bấm **Mở** lần nữa.
   - Nếu macOS báo ứng dụng **"bị hỏng và không thể mở"** (is damaged), mở **Terminal**, chạy lệnh dưới đây rồi mở lại ứng dụng:

     ```bash
     xattr -dr com.apple.quarantine "/Applications/VPN Proxy Manager.app"
     ```
5. Nếu macOS hỏi cho VPN Proxy Manager dùng khoá trong **Keychain** (Chuỗi khoá), bấm **Luôn cho phép** (Always Allow). Ứng dụng cất khoá mã hoá cấu hình của bạn ở đó.

Trên Mac, ứng dụng nằm ở **thanh menu** (góc trên phải). Bấm đóng cửa sổ thì ứng dụng vẫn chạy ở đó; muốn thoát hẳn thì chọn Thoát từ biểu tượng trên thanh menu.

#### Cập nhật

Ứng dụng tự kiểm tra bản mới trên GitHub và tự cập nhật. Trên Windows, ứng dụng chạy bộ cài mới; trên Mac, ứng dụng mở tệp `.dmg` mới để bạn kéo bản mới vào Applications (thay bản cũ).

### Các bước đầu tiên

1. **Lấy tệp .conf** - Tải cấu hình WireGuard ở trang tài khoản của nhà cung cấp VPN, mỗi máy chủ một tệp. Chưa có VPN thì bấm tạo proxy **Cloudflare WARP** miễn phí ngay trong ứng dụng.
2. **Thêm proxy** - Chọn hoặc kéo thả nhiều tệp (cả tệp .zip) vào cửa sổ, đặt chung một **nhóm** cho mỗi tài khoản VPN.
3. **Bật và dán địa chỉ** - Gạt công tắc, chờ hiện IP đi ra, bấm ô cổng SOCKS5 hoặc HTTP để sao chép rồi dán vào ứng dụng cần đi qua VPN.

[Xem video hướng dẫn](https://www.youtube.com/watch?v=9lguYXSrvCM)

---

## Tính năng

Ảnh chụp bản 1.0.

### Nhiều proxy song song

Mỗi cấu hình có cổng SOCKS5 và HTTP riêng, cấp tự động. Mỗi dòng hiện IP đi ra, quốc gia, độ trễ và tốc độ lưu lượng; proxy đã tắt vẫn giữ độ trễ và IP lần gần nhất (màu xám) để so trước khi chọn. Chỉ ứng dụng nào được trỏ vào proxy mới đi qua VPN, mọi thứ khác trên máy giữ nguyên kết nối thường.

<img alt="VPN Proxy Manager: Nhiều proxy song song" src="docs/screenshots/vi/main.webp" width="760">

### Nhóm, giới hạn và xoay vòng

Gom proxy của cùng một tài khoản VPN vào một nhóm có màu riêng và giới hạn số proxy chạy cùng lúc. Bật xoay vòng thì khi nhóm đủ số, bật proxy mới sẽ tự tắt proxy chạy lâu nhất. Với nhóm có giới hạn, **Bật tất cả** đi lần lượt từng proxy, đo độ trễ thật rồi giữ lại proxy nhanh nhất; các nhóm khác nhau chạy song song.

<img alt="VPN Proxy Manager: Nhóm, giới hạn và xoay vòng" src="docs/screenshots/vi/groups.webp" width="760">

### Dùng được với nhiều nhà cung cấp

Nhà cung cấp nào cho xuất tệp WireGuard `.conf` chuẩn đều dùng được: Proton VPN (có gói miễn phí), Mullvad, Surfshark, Windscribe, IVPN, AirVPN, AmneziaWG và máy chủ tự dựng. Cloudflare WARP tạo được chỉ với một lần bấm, không cần tài khoản.

<img alt="VPN Proxy Manager: Dùng được với nhiều nhà cung cấp" src="docs/screenshots/vi/providers.webp" width="760">

### Chạy ngầm, tự hồi phục

Khởi động cùng máy (Windows hoặc macOS) và chạy ngầm ở khay / thanh menu, mở lại thì bật lại các proxy đang chạy lần trước, proxy mất kết nối tự khởi động lại. Tuỳ chọn tên đăng nhập và mật khẩu cho proxy, chia sẻ cho máy khác trong mạng LAN, sao lưu mọi proxy vào một tệp có mật khẩu.

<img alt="VPN Proxy Manager: Chạy ngầm, tự hồi phục" src="docs/screenshots/vi/settings.webp" width="760">

### Sáng, tối và 10 ngôn ngữ

Giao diện sáng hoặc tối theo hệ thống, cửa sổ mở vừa cỡ màn hình và trên đúng màn hình lần trước. Có Tiếng Việt, Anh, Trung giản thể, Nhật, Hàn, Tây Ban Nha, Bồ Đào Nha (Brazil), Nga, Pháp và Indonesia.

<img alt="VPN Proxy Manager: Sáng, tối và 10 ngôn ngữ" src="docs/screenshots/vi/light.webp" width="760">

---

## Miễn phí

Không tài khoản, không mã bản quyền, không khoá tính năng. Bạn dùng gói VPN của chính mình, hoặc Cloudflare WARP và gói miễn phí của Proton VPN.

- Không giới hạn số proxy
- Sáu dạng chuỗi proxy để sao chép, xuất tệp
- Chọn tên miền đi qua VPN, nối 2 VPN
- Đo tốc độ thật qua proxy
- Ứng dụng tự kiểm tra và cài bản mới từ GitHub

---

## Yêu cầu và thông tin

| | |
|---|---|
| **Hệ điều hành** | Windows 10 / 11 64-bit (x64) · macOS 11 Big Sur trở lên, chip Apple Silicon hoặc Intel |
| **Đã kèm sẵn** | Đường hầm [awg-wireproxy](https://github.com/bropines/awg-wireproxy) (mã nguồn mở, giấy phép ISC) - không cần cài WireGuard |
| **Cổng proxy** | SOCKS5 (TCP + UDP) và HTTP (TCP), mặc định chỉ máy này (127.0.0.1) |
| **Thư mục** | Windows: ứng dụng cài vào `%LOCALAPPDATA%\VPN Proxy Manager`, dữ liệu ở `%APPDATA%\com.vpnproxy.manager\data.json` · macOS: dữ liệu ở `~/Library/Application Support/com.vpnproxy.manager`, khoá mã hoá trong Keychain |
| **Ngôn ngữ** | Tiếng Việt, English, 简体中文, 日本語, 한국어, Español, Português (Brasil), Русский, Français, Bahasa Indonesia |
| **Cài trên Mac** | Mở tệp .dmg, kéo ứng dụng vào **Applications**. Ứng dụng chưa được Apple công chứng: lần đầu vào *Cài đặt hệ thống > Quyền riêng tư &amp; Bảo mật* bấm **Vẫn mở** (macOS 15+), hoặc chuột phải vào ứng dụng > **Mở** (macOS 14 trở xuống). Báo "bị hỏng" thì chạy `xattr -dr com.apple.quarantine "/Applications/VPN Proxy Manager.app"`. Chi tiết trong [README](https://github.com/duckmartians/VPN-Proxy-Manager/blob/main/README.vi.md#macos). |
| **Phiên bản** | [Xem bản mới nhất trên GitHub](https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest) · ứng dụng tự cập nhật |

---

## Nhà cung cấp VPN dùng được

Nhà cung cấp nào cho xuất tệp WireGuard `.conf` chuẩn đều dùng được. Nút **?** trong hộp Thêm proxy liệt kê từng nơi kèm đường dẫn tới trang tài khoản.

| Nhà cung cấp | Ghi chú |
|---|---|
| Proton VPN | Đã chạy thử. Gói miễn phí tạo được nhiều cấu hình nhưng mỗi lúc chỉ chạy một kết nối: để chúng chung một nhóm, giới hạn 1. |
| Mullvad, Surfshark, Windscribe, IVPN, AirVPN | Cấu hình WireGuard chuẩn. |
| Cloudflare WARP | Đã chạy thử. Miễn phí, không cần tài khoản: ứng dụng tự tạo proxy WARP chỉ với một lần bấm. IP đi ra vẫn thuộc quốc gia của bạn, và các proxy WARP thường dùng chung một IP đi ra. |
| AmneziaWG (AmneziaVPN) | WireGuard có làm nhiễu, dùng cho mạng chặn WireGuard thường. |
| Máy chủ WireGuard tự dựng | Tệp `.conf` của máy khách. |

---

## Nơi lưu dữ liệu

| Dữ liệu | Vị trí |
|---|---|
| Danh sách proxy và cài đặt (Windows) | `%APPDATA%\com.vpnproxy.manager\data.json` |
| Danh sách proxy và cài đặt (macOS) | `~/Library/Application Support/com.vpnproxy.manager/data.json` |

Cấu hình WireGuard (gồm khoá riêng) và mật khẩu proxy được mã hoá. Trên Windows dùng DPAPI, chỉ tài khoản Windows của bạn trên máy này đọc được. Trên macOS dùng AES-256-GCM với khoá cất trong Keychain.

---

## Khắc phục sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Trạng thái dừng ở **Đang kết nối** rồi chuyển **Mất kết nối** | Máy chủ VPN không phản hồi. Kiểm tra cấu hình còn hiệu lực trong trang tài khoản của nhà cung cấp, và gói chưa vượt số kết nối cho phép. |
| Proton miễn phí: vài proxy của một tài khoản không bao giờ kết nối được | Gói miễn phí của Proton chỉ nhận các cấu hình dùng gần đây nhất của tài khoản trong một khoảng thời gian. Để giới hạn nhóm là 1 và dùng lần lượt từng proxy. |
| **Cổng ... đang bị chương trình khác dùng** | Chương trình khác đang giữ cổng đó. Mở **Sửa** trong menu của dòng và chọn cổng khác. |
| Proxy Cloudflare WARP báo **Mất kết nối** ngay sau khi mở lại ứng dụng | Cloudflare bỏ qua vài lần bắt tay đầu sau khi ứng dụng bị tắt đột ngột. Ứng dụng tự thử lại và thường nối được sau 2 đến 3 phút. Nếu vẫn không được, mở menu của dòng và chọn **Đăng ký lại thiết bị WARP**. |
| Một ứng dụng không đi qua proxy | Ứng dụng phải có ô cài đặt proxy. Ứng dụng không có thì cần công cụ như Proxifier. |
| macOS báo "không thể mở" hoặc "bị hỏng" | Ứng dụng chưa được Apple công chứng. Làm theo bước 4 phần cài macOS ở trên (Vẫn mở, hoặc lệnh `xattr`). |
| Game hoặc gọi thoại không chạy qua proxy | UDP chỉ đi qua cổng SOCKS5, và ứng dụng phải hỗ trợ SOCKS5 UDP. Cổng HTTP chỉ chở TCP. |

---

## Câu hỏi thường gặp

**Có mất phí không?**<br>
Không. Ứng dụng miễn phí, không có gói trả phí và không cần tài khoản. Bạn chỉ cần cấu hình VPN của mình, hoặc dùng Cloudflare WARP / gói miễn phí của Proton VPN.

**Khác gì ứng dụng VPN thường?**<br>
Ứng dụng VPN thường đổi mạng của cả máy sang một máy chủ. Ở đây mỗi cấu hình thành một proxy riêng: chỉ ứng dụng được trỏ vào proxy mới đi qua VPN, và nhiều proxy chạy cùng lúc với IP đi ra khác nhau.

**Proton VPN miễn phí dùng thế nào?**<br>
Tạo nhiều cấu hình WireGuard trong tài khoản Proton, thêm vào chung một nhóm với giới hạn 1. Gói miễn phí mỗi lúc chỉ chạy một kết nối; **Bật tất cả** sẽ thử lần lượt và giữ lại máy chủ nhanh nhất.

**Game hoặc gọi thoại có chạy qua proxy không?**<br>
UDP chỉ đi qua cổng SOCKS5, và ứng dụng đó phải hỗ trợ SOCKS5 UDP. Cổng HTTP chỉ chở TCP. Ứng dụng không có ô cài đặt proxy thì cần công cụ như Proxifier.

**Khoá VPN của tôi có an toàn không?**<br>
Cấu hình WireGuard (gồm khoá riêng) và mật khẩu proxy được mã hoá: DPAPI trên Windows, AES-256-GCM với khoá trong Keychain trên macOS. Chỉ tài khoản của bạn trên máy này đọc được. Nhật ký che khoá và mật khẩu. Ứng dụng chỉ kết nối tới máy chủ VPN của bạn, dịch vụ tra IP đi ra và GitHub (kiểm tra bản mới). Xem [Chính sách quyền riêng tư](https://duckspace.net/privacy.html#vi).

**Có bản macOS không?**<br>
Có, cho Mac chip Apple Silicon (M1 trở lên) và Intel, macOS 11 trở lên. Tải đúng tệp theo chip máy, mở .dmg rồi kéo ứng dụng vào Applications; lần đầu cần cho phép mở trong Quyền riêng tư &amp; Bảo mật vì ứng dụng chưa được Apple công chứng.

---

## Tài liệu

- [Hướng dẫn chi tiết](docs/GUIDE.vi.md): từng trang, từng tuỳ chọn và mẹo dùng

---

## Ghi công

Đường hầm chạy bằng [awg-wireproxy](https://github.com/bropines/awg-wireproxy) (giấy phép ISC), bản nhánh của [wireproxy](https://github.com/windtf/wireproxy) (giấy phép ISC) có hỗ trợ AmneziaWG, đi kèm ứng dụng.

---

## Công cụ khác

- [Mouse Synchronization](https://duckspace.net/mouse-sync/)
- [Cookie Exporter](https://duckspace.net/cookie-exporter/)
- [G-Labs Video Downloader](https://duckspace.net/video-downloader/)
- [Xem mọi ứng dụng](https://duckspace.net/apps/)

---

<p align="center"><a href="https://duckspace.net/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Dùng VPN và proxy theo điều khoản của nhà cung cấp VPN và luật nơi bạn ở. Proton VPN, Mullvad, Surfshark, Windscribe, IVPN, AirVPN, Cloudflare WARP, AmneziaVPN và WireGuard là thương hiệu của chủ sở hữu tương ứng; ứng dụng không liên kết hay được các bên này bảo trợ.</sub>
