<h1 align="center">VPN Proxy Manager</h1>

<p align="center"><b>Ứng dụng Windows biến cấu hình VPN WireGuard thành proxy SOCKS5 và HTTP trên máy. Chạy nhiều proxy cùng lúc, mỗi cái một cổng và một IP đi ra riêng, không đổi mạng của cả máy.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-setup.exe"><img alt="Tải về cho Windows" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>
</p>

<p align="center">
  Tác giả <b>duckmartians</b> ·
  <a href="https://duckspace.net/vpn-proxy-manager/">Trang sản phẩm</a> ·
  <a href="https://duckspace.net">duckspace.net</a> ·
  <a href="https://www.youtube.com/@duckmartians">YouTube</a> ·
  <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a>
</p>

<p align="center"><img src="docs/screenshots/main.vi.webp" alt="Cửa sổ chính của VPN Proxy Manager" width="900"></p>

---

## Cài đặt

1. Tải **[VPN-Proxy-Manager-setup.exe](https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-setup.exe)** (Windows 10 hoặc 11, 64-bit). Bộ cài có chữ ký số của **DUCKMARTIANS**.
2. Chạy bộ cài. Ứng dụng cài cho riêng tài khoản Windows của bạn, không cần quyền quản trị.
3. Lần đầu ứng dụng mở bằng tiếng Anh. Vào **Settings** (Cài đặt) để chọn tiếng Việt và giao diện sáng hoặc tối.

Ứng dụng tự kiểm tra bản mới trên GitHub và tự cập nhật.

## Lần chạy đầu

1. Chưa có VPN thì mở mũi tên cạnh nút **Thêm proxy**, chọn **Tạo proxy Cloudflare WARP miễn phí**, rồi bỏ qua bước 2. Có VPN thì vào trang tài khoản của nhà cung cấp, tạo **cấu hình WireGuard** và tải file `.conf` về, mỗi máy chủ một file.
2. Bấm **Thêm proxy**, chọn một hoặc nhiều file `.conf` (hoặc kéo thả vào bất kỳ chỗ nào trong cửa sổ, hoặc dán nội dung). Đặt cho chúng một **nhóm**, thường mỗi tài khoản VPN là một nhóm.
3. Gạt công tắc ở dòng proxy. Khi trạng thái chuyển sang **Đang chạy**, IP đi ra và quốc gia sẽ hiện lên.
4. Bấm vào ô cổng (**SOCKS5** hoặc **HTTP**) để sao chép địa chỉ proxy, rồi dán vào phần cài đặt proxy của ứng dụng bạn muốn cho đi qua VPN.

Chỉ ứng dụng nào được trỏ vào proxy mới đi qua VPN. Mọi thứ khác trên máy giữ nguyên kết nối thường.

## Nhà cung cấp VPN dùng được

Nhà cung cấp nào cho xuất file WireGuard `.conf` chuẩn đều dùng được. Nút **?** trong hộp Thêm proxy liệt kê từng nơi kèm đường dẫn tới trang tài khoản.

| Nhà cung cấp | Ghi chú |
|---|---|
| Proton VPN | Đã chạy thử. Gói miễn phí tạo được nhiều cấu hình nhưng mỗi lúc chỉ chạy một kết nối: để chúng chung một nhóm, giới hạn 1. |
| Mullvad, Surfshark, Windscribe, IVPN, AirVPN | Cấu hình WireGuard chuẩn. |
| Cloudflare WARP | Đã chạy thử. Miễn phí, không cần tài khoản: ứng dụng tự tạo proxy WARP chỉ với một lần bấm. IP đi ra vẫn thuộc quốc gia của bạn, và các proxy WARP thường dùng chung một IP đi ra. |
| AmneziaWG (AmneziaVPN) | WireGuard có làm nhiễu, dùng cho mạng chặn WireGuard thường. |
| Máy chủ WireGuard tự dựng | File `.conf` của máy khách. |

## Tính năng

- **Nhiều proxy song song** - mỗi cấu hình có cổng SOCKS5 và HTTP riêng, cấp tự động. SOCKS5 chở được cả UDP.
- **Cloudflare WARP miễn phí một chạm** - chưa mua VPN vẫn dùng được ngay.
- **AmneziaWG** - cấu hình WireGuard làm nhiễu chạy chung với cấu hình thường.
- **Nhóm** - gom proxy của cùng một tài khoản VPN vào một nhóm. Mỗi nhóm có màu riêng, nhãn trên từng dòng, và giới hạn số proxy chạy cùng lúc. **Gom theo nhóm** xếp proxy dưới tiêu đề nhóm, kèm nút bật, tắt, chọn cả nhóm.
- **Xoay vòng trong giới hạn của gói** - bật xoay vòng thì khi nhóm đã đủ số, bật proxy mới sẽ tự tắt proxy chạy lâu nhất, nhà cung cấp không bao giờ thấy quá số kết nối gói cho phép.
- **Bật tất cả, lần lượt từng cái** - với nhóm có giới hạn, **Bật tất cả** đi lần lượt: bật một proxy, chờ có số đo độ trễ thật, tắt rồi sang proxy kế, cuối cùng giữ lại proxy nhanh nhất. Các nhóm khác nhau chạy song song.
- **Thêm hàng loạt** - chọn hoặc kéo thả nhiều file (hoặc file .zip) vào bất kỳ chỗ nào trong cửa sổ, hoặc dán liền nhiều cấu hình, kèm nhóm và đăng nhập proxy dùng chung.
- **Thao tác hàng loạt** - đánh dấu nhiều dòng để bật, tắt, chuyển nhóm, đặt mật khẩu, kiểm tra, sao chép hoặc xoá cùng lúc. Kéo dọc cột ô đánh dấu để chọn nhiều dòng, giữ Shift khi bấm để chọn cả đoạn.
- **Chặn cấu hình trùng** - file có khoá WireGuard đã được proxy khác dùng sẽ bị từ chối, vì hai proxy chung một khoá sẽ tranh nhau kết nối. Cấu hình có khoá bị che (`*****`) cũng bị từ chối.
- **Thay cấu hình** - đổi file `.conf` mới cho một proxy mà giữ nguyên tên, cổng và đăng nhập.
- **Trạng thái trực tiếp** - IP đi ra, quốc gia, độ trễ, tốc độ lưu lượng và lần bắt tay gần nhất của từng proxy. Proxy đã tắt vẫn giữ độ trễ và IP đi ra gần nhất (màu xám) để so sánh trước khi chọn.
- **Tự hồi phục** - proxy mất kết nối hoặc tiến trình bị tắt sẽ được khởi động lại.
- **Sao chép và xuất** - sáu dạng chuỗi proxy, sao chép từng cái, tất cả, hoặc xuất ra file văn bản.
- **Đăng nhập proxy** - tuỳ chọn tên đăng nhập và mật khẩu cho từng proxy (lưu được làm mặc định), và tuỳ chọn chia sẻ proxy cho máy khác trong mạng LAN.
- **Lọc và sắp xếp** - lọc theo trạng thái và nhóm, sắp theo tên, trạng thái, IP đi ra hoặc độ trễ. Các dòng chỉ đổi chỗ khi bạn đổi cách sắp xếp, không nhảy khi số đo cập nhật.
- **An toàn mạng LAN** - khi mở proxy cho mạng LAN, proxy nào chưa có mật khẩu sẽ bị nêu ra kèm nút đặt mật khẩu nhanh.
- **Gọn gàng** - khởi động cùng Windows và chạy ngầm ở khay, thu xuống khay hệ thống, mở lại thì bật lại các proxy đang chạy lần trước.
- **Sáng và tối** - mặc định theo Windows, hoặc chọn trong Cài đặt.
- **Vừa màn hình** - cửa sổ mở ở cỡ hợp với màn hình (Full HD, 2K, 4K, màn siêu rộng) và trên đúng màn hình lần trước.
- **10 ngôn ngữ** - Tiếng Việt, Anh, Trung giản thể, Nhật, Hàn, Tây Ban Nha, Bồ Đào Nha (Brazil), Nga, Pháp và Indonesia.
- **Đo tốc độ** - tải 10 MB qua proxy để biết tốc độ thật.
- **Chọn tên miền đi qua VPN** - chỉ những tên miền đã chọn (kèm tên miền con) đi qua VPN, còn lại đi thẳng.
- **Nối 2 VPN** - cho đường hầm của một proxy đi xuyên qua proxy khác, máy chủ VPN thứ hai chỉ thấy IP của VPN thứ nhất.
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
| Proton miễn phí: vài proxy của một tài khoản không bao giờ kết nối được | Gói miễn phí của Proton chỉ nhận các cấu hình dùng gần đây nhất của tài khoản trong một khoảng thời gian. Để giới hạn nhóm là 1 và dùng lần lượt từng proxy. |
| **Cổng ... đang bị chương trình khác dùng** | Chương trình khác đang giữ cổng đó. Mở **Sửa** trong menu của dòng và chọn cổng khác. |
| Proxy Cloudflare WARP báo **Mất kết nối** ngay sau khi mở lại ứng dụng | Cloudflare bỏ qua vài lần bắt tay đầu sau khi ứng dụng bị tắt đột ngột. Ứng dụng tự thử lại và thường nối được sau 2 đến 3 phút. Nếu vẫn không được, mở menu của dòng và chọn **Đăng ký lại thiết bị WARP**. |
| Một ứng dụng không đi qua proxy | Ứng dụng phải có ô cài đặt proxy. Ứng dụng không có thì cần công cụ như Proxifier. |
| Game hoặc gọi thoại không chạy qua proxy | UDP chỉ đi qua cổng SOCKS5, và ứng dụng phải hỗ trợ SOCKS5 UDP. Cổng HTTP chỉ chở TCP. |

## Tác giả

Làm bởi **duckmartians**.

- Trang chủ: [duckspace.net](https://duckspace.net)
- YouTube: [@duckmartians](https://www.youtube.com/@duckmartians)
- Telegram: [vào nhóm](https://t.me/+eXFkN4vi1Tg3Zjg9)

## Ghi công

Đường hầm chạy bằng [awg-wireproxy](https://github.com/bropines/awg-wireproxy) (giấy phép ISC), bản nhánh của [wireproxy](https://github.com/windtf/wireproxy) (giấy phép ISC) có hỗ trợ AmneziaWG, đi kèm ứng dụng.
