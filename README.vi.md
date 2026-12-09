<h1 align="center">VPN Proxy Manager</h1>

<p align="center"><b>Ứng dụng Windows biến cấu hình VPN WireGuard thành proxy SOCKS5 và HTTP trên máy. Chạy nhiều proxy cùng lúc, mỗi cái một cổng và một IP đi ra riêng, không đổi mạng của cả máy.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center"><b>Ứng dụng chưa hoàn thiện. Hiện chưa có bản tải về.</b></p>

<p align="center">
  Tác giả <b>duckmartians</b> ·
  <a href="https://duckspace.net">duckspace.net</a> ·
  <a href="https://www.youtube.com/@duckmartians">YouTube</a> ·
  <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a>
</p>

<p align="center"><img src="docs/screenshots/main.webp" alt="Cửa sổ chính của VPN Proxy Manager" width="900"></p>

---

## Tình trạng

Ứng dụng đang được hoàn thiện và chưa phát hành. Hiện chưa có bộ cài để tải. Trang này sẽ có đường dẫn tải khi bản đầu tiên sẵn sàng.

Phần dưới đây mô tả cách ứng dụng hoạt động ở trạng thái hiện tại.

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
| Cloudflare WARP | Đã chạy thử. Miễn phí, không cần tài khoản: ứng dụng tự tạo proxy WARP chỉ với một lần bấm. IP đi ra vẫn thuộc quốc gia của bạn, và các proxy WARP thường dùng chung một IP đi ra. |
| AmneziaWG (AmneziaVPN) | WireGuard có làm nhiễu, dùng cho mạng chặn WireGuard thường. |
| Máy chủ WireGuard tự dựng | File `.conf` của máy khách. |

## Tính năng

- **Nhiều proxy song song** - mỗi cấu hình có cổng SOCKS5 và HTTP riêng, cấp tự động. SOCKS5 chở được cả UDP.
- **Cloudflare WARP miễn phí một chạm** - chưa mua VPN vẫn dùng được ngay.
- **AmneziaWG** - cấu hình WireGuard làm nhiễu chạy chung với cấu hình thường.
- **Thêm hàng loạt** - chọn hoặc kéo thả nhiều file (hoặc file .zip) vào bất kỳ chỗ nào trong cửa sổ, hoặc dán liền nhiều cấu hình, kèm nhãn tài khoản VPN và đăng nhập proxy dùng chung. Có thể bật ngay sau khi thêm.
- **Thao tác hàng loạt** - đánh dấu nhiều dòng để bật, tắt, gán tài khoản, đặt mật khẩu, sao chép hoặc xoá cùng lúc. Giữ Shift khi bấm để chọn cả đoạn.
- **Chặn cấu hình trùng** - file có khoá WireGuard đã được proxy khác dùng sẽ bị từ chối, vì hai proxy chung một khoá sẽ tranh nhau kết nối.
- **Thay cấu hình** - đổi file `.conf` mới cho một proxy mà giữ nguyên tên, cổng và đăng nhập.
- **Trạng thái trực tiếp** - IP đi ra, quốc gia, độ trễ, tốc độ lưu lượng và lần bắt tay gần nhất của từng proxy. Kiểm tra cùng lúc mọi proxy đang chọn.
- **Tự hồi phục** - proxy mất kết nối hoặc tiến trình bị tắt sẽ được khởi động lại.
- **Sao chép và xuất** - sáu dạng chuỗi proxy, sao chép từng cái, tất cả, hoặc xuất ra file văn bản.
- **Đăng nhập proxy** - tuỳ chọn tên đăng nhập và mật khẩu cho từng proxy, và tuỳ chọn chia sẻ proxy cho máy khác trong mạng LAN.
- **Lọc và sắp xếp** - lọc theo trạng thái và tài khoản VPN, sắp theo tên, trạng thái, IP đi ra hoặc độ trễ. Có cảnh báo khi một tài khoản chạy quá số kết nối gói cho phép (đặt riêng từng tài khoản hoặc dùng số chung).
- **An toàn mạng LAN** - khi mở proxy cho mạng LAN, proxy nào chưa có mật khẩu sẽ bị nêu ra kèm nút đặt mật khẩu nhanh.
- **Gọn gàng** - khởi động cùng Windows và chạy ngầm ở khay, thu xuống khay hệ thống, mở lại thì bật lại các proxy đang chạy lần trước.
- **10 ngôn ngữ** - Tiếng Việt, Anh, Trung giản thể, Nhật, Hàn, Tây Ban Nha, Bồ Đào Nha (Brazil), Nga, Pháp và Indonesia. Lần đầu mở là tiếng Anh, chọn ngôn ngữ khác trong Cài đặt thì được lưu lại.
- **Sao lưu** - lưu mọi proxy vào một file có mật khẩu và khôi phục ở máy khác.
- **Nhật ký an toàn** - khoá và mật khẩu được che trong nhật ký, gửi đi hỏi trợ giúp không lộ gì.
- **Phím tắt** - Ctrl+F tìm, Ctrl+N thêm, Ctrl+A chọn hết, Delete xoá phần đang chọn, Esc bỏ chọn.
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
| Game hoặc gọi thoại không chạy qua proxy | UDP chỉ đi qua cổng SOCKS5, và ứng dụng phải hỗ trợ SOCKS5 UDP. Cổng HTTP chỉ chở TCP. |

## Tác giả

Làm bởi **duckmartians**.

- Trang chủ: [duckspace.net](https://duckspace.net)
- YouTube: [@duckmartians](https://www.youtube.com/@duckmartians)
- Telegram: [vào nhóm](https://t.me/+eXFkN4vi1Tg3Zjg9)

## Ghi công

Đường hầm chạy bằng [awg-wireproxy](https://github.com/bropines/awg-wireproxy) (giấy phép ISC), bản nhánh của [wireproxy](https://github.com/windtf/wireproxy) (giấy phép ISC) có hỗ trợ AmneziaWG, đi kèm ứng dụng.
