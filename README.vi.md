<h1 align="center">VPN Proxy Manager</h1>

<p align="center"><b>Ứng dụng Windows biến cấu hình VPN WireGuard thành proxy SOCKS5 và HTTP trên máy. Chạy nhiều proxy cùng lúc, mỗi cái một cổng và một IP đi ra riêng, không đổi mạng của cả máy.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-setup.exe"><img alt="Tải cho Windows" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>
</p>

<p align="center"><img src="docs/screenshots/main.webp" alt="Cửa sổ chính của VPN Proxy Manager" width="900"></p>

---

## Cài đặt

### Bước 1 - Tải về

| Máy của bạn | Tải về | Ghi chú |
|---|---|---|
| Windows 10 / 11 (64-bit) | [`VPN-Proxy-Manager-setup.exe`](https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-setup.exe) | Bộ cài |

Không cần cài thêm gì. Ứng dụng dùng WebView2 có sẵn trong Windows 10 và 11.

### Bước 2 - Cài

1. Mở file **`VPN-Proxy-Manager-setup.exe`** vừa tải.
2. Nếu hiện **"Windows protected your PC"** (SmartScreen), bấm **More info** rồi **Run anyway**.
3. Chờ cài xong, mở **VPN Proxy Manager** từ **Start Menu**.

Không cần quyền quản trị và không tạo card mạng ảo.

## Lần chạy đầu

1. Vào trang tài khoản của nhà cung cấp VPN, tạo **cấu hình WireGuard** và tải file `.conf` về. Mỗi máy chủ một file.
2. Trong ứng dụng, bấm **Thêm proxy**, chọn một hoặc nhiều file `.conf` (hoặc kéo thả, hoặc dán nội dung).
3. Gạt công tắc ở dòng proxy. Khi trạng thái chuyển sang **Đang chạy**, IP đi ra và quốc gia sẽ hiện lên.
4. Bấm vào ô cổng (**SOCKS5** hoặc **HTTP**) để sao chép địa chỉ proxy, rồi dán vào phần cài đặt proxy của ứng dụng bạn muốn cho đi qua VPN.

Chỉ ứng dụng nào được trỏ vào proxy mới đi qua VPN. Mọi thứ khác trên máy giữ nguyên kết nối thường.

## Nhà cung cấp VPN dùng được

Nhà cung cấp nào cho xuất file WireGuard `.conf` chuẩn đều dùng được. Nút **?** trong hộp Thêm proxy liệt kê từng nơi kèm đường dẫn tới trang tài khoản.

| Nhà cung cấp | Ghi chú |
|---|---|
| Proton VPN | Đã chạy thử. Gói miễn phí tạo được cấu hình, mỗi lúc một kết nối. |
| Mullvad, Surfshark, Windscribe, IVPN, AirVPN | Cấu hình WireGuard chuẩn. |
| Cloudflare WARP | Qua công cụ `wgcf`. |
| Máy chủ WireGuard tự dựng | File `.conf` của máy khách. |

Chưa dùng được: file OpenVPN (`.ovpn`), NordVPN và ExpressVPN (không cho xuất WireGuard), AmneziaWG.

## Tính năng

- **Nhiều proxy song song** - mỗi cấu hình có cổng SOCKS5 và HTTP riêng, cấp tự động.
- **Thêm hàng loạt** - chọn hoặc kéo thả nhiều file, hoặc dán liền nhiều cấu hình, kèm nhãn tài khoản VPN và đăng nhập proxy dùng chung.
- **Trạng thái trực tiếp** - IP đi ra, quốc gia, độ trễ của từng proxy, kiểm tra định kỳ.
- **Tự hồi phục** - proxy mất kết nối hoặc tiến trình bị tắt sẽ được khởi động lại.
- **Sao chép và xuất** - sáu dạng chuỗi proxy, sao chép từng cái, tất cả, hoặc xuất ra file văn bản.
- **Đăng nhập proxy** - tuỳ chọn tên đăng nhập và mật khẩu cho từng proxy, và tuỳ chọn chia sẻ proxy cho máy khác trong mạng LAN.
- **Bộ lọc** - theo trạng thái và theo tài khoản VPN, có cảnh báo khi một tài khoản chạy quá số kết nối gói cho phép.
- **Gọn gàng** - thu xuống khay hệ thống, mở lại thì bật lại các proxy đang chạy lần trước.
- **Tự cập nhật** - kiểm tra bản mới trên GitHub, tải bộ cài và đối chiếu SHA-256 trước khi chạy.

## Nơi lưu dữ liệu

| Dữ liệu | Vị trí |
|---|---|
| Danh sách proxy và cài đặt | `%APPDATA%\com.vpnproxy.manager\data.json` |

Cấu hình WireGuard (gồm khoá riêng) và mật khẩu proxy được mã hoá bằng DPAPI của Windows, nên chỉ tài khoản Windows của bạn trên máy này đọc được.

## Khắc phục sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Trạng thái dừng ở **Đang kết nối** rồi chuyển **Mất kết nối** | Máy chủ VPN không phản hồi. Kiểm tra cấu hình còn hiệu lực trong trang tài khoản của nhà cung cấp, và gói chưa vượt số kết nối cho phép. |
| **Cổng ... đang bị chương trình khác dùng** | Chương trình khác đang giữ cổng đó. Mở **Sửa** trong menu của dòng và chọn cổng khác. |
| Một ứng dụng không đi qua proxy | Ứng dụng phải có ô cài đặt proxy. Ứng dụng không có thì cần công cụ như Proxifier. |
| Game hoặc gọi thoại không chạy qua proxy | Proxy chỉ chuyển TCP. |

## Ghi công

Đường hầm WireGuard chạy bằng [wireproxy](https://github.com/pufferffish/wireproxy) (giấy phép ISC), đi kèm ứng dụng.
