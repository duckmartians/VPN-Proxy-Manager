# VPN Proxy Manager: hướng dẫn chi tiết

[Về README](../README.vi.md) · [duckspace.net/vpn-proxy-manager](https://duckspace.net/vpn-proxy-manager/)

---

## Lần chạy đầu

1. Chưa có VPN thì mở mũi tên cạnh nút **Thêm proxy**, chọn **Tạo proxy Cloudflare WARP miễn phí**, rồi bỏ qua bước 2. Có VPN thì vào trang tài khoản của nhà cung cấp, tạo **cấu hình WireGuard** và tải tệp `.conf` về, mỗi máy chủ một tệp.
2. Bấm **Thêm proxy**, chọn một hoặc nhiều tệp `.conf` (hoặc kéo thả vào bất kỳ chỗ nào trong cửa sổ, hoặc dán nội dung). Đặt cho chúng một **nhóm**, thường mỗi tài khoản VPN là một nhóm.
3. Gạt công tắc ở dòng proxy. Khi trạng thái chuyển sang **Đang chạy**, IP đi ra và quốc gia sẽ hiện lên.
4. Bấm vào ô cổng (**SOCKS5** hoặc **HTTP**) để sao chép địa chỉ proxy, rồi dán vào phần cài đặt proxy của ứng dụng bạn muốn cho đi qua VPN.

Chỉ ứng dụng nào được trỏ vào proxy mới đi qua VPN. Mọi thứ khác trên máy giữ nguyên kết nối thường.

---

## Tính năng

- **Nhiều proxy song song** - mỗi cấu hình có cổng SOCKS5 và HTTP riêng, cấp tự động. SOCKS5 chở được cả UDP.
- **Cloudflare WARP miễn phí một chạm** - chưa mua VPN vẫn dùng được ngay.
- **AmneziaWG** - cấu hình WireGuard làm nhiễu chạy chung với cấu hình thường.
- **Nhóm** - gom proxy của cùng một tài khoản VPN vào một nhóm. Mỗi nhóm có màu riêng, nhãn trên từng dòng, và giới hạn số proxy chạy cùng lúc. **Gom theo nhóm** xếp proxy dưới tiêu đề nhóm, kèm nút bật, tắt, chọn cả nhóm.
- **Xoay vòng trong giới hạn của gói** - bật xoay vòng thì khi nhóm đã đủ số, bật proxy mới sẽ tự tắt proxy chạy lâu nhất, nhà cung cấp không bao giờ thấy quá số kết nối gói cho phép.
- **Bật tất cả, lần lượt từng cái** - với nhóm có giới hạn, **Bật tất cả** đi lần lượt: bật một proxy, chờ có số đo độ trễ thật, tắt rồi sang proxy kế, cuối cùng giữ lại proxy nhanh nhất. Các nhóm khác nhau chạy song song.
- **Thêm hàng loạt** - chọn hoặc kéo thả nhiều tệp (hoặc tệp .zip) vào bất kỳ chỗ nào trong cửa sổ, hoặc dán liền nhiều cấu hình, kèm nhóm và đăng nhập proxy dùng chung.
- **Thao tác hàng loạt** - đánh dấu nhiều dòng để bật, tắt, chuyển nhóm, đặt mật khẩu, kiểm tra, sao chép hoặc xoá cùng lúc. Kéo dọc cột ô đánh dấu để chọn nhiều dòng, giữ Shift khi bấm để chọn cả đoạn.
- **Chặn cấu hình trùng** - tệp có khoá WireGuard đã được proxy khác dùng sẽ bị từ chối, vì hai proxy chung một khoá sẽ tranh nhau kết nối. Cấu hình có khoá bị che (`*****`) cũng bị từ chối.
- **Thay cấu hình** - đổi tệp `.conf` mới cho một proxy mà giữ nguyên tên, cổng và đăng nhập.
- **Trạng thái trực tiếp** - IP đi ra, quốc gia, độ trễ, tốc độ lưu lượng và lần bắt tay gần nhất của từng proxy. Proxy đã tắt vẫn giữ độ trễ và IP đi ra gần nhất (màu xám) để so sánh trước khi chọn.
- **Tự hồi phục** - proxy mất kết nối hoặc tiến trình bị tắt sẽ được khởi động lại.
- **Sao chép và xuất** - sáu dạng chuỗi proxy, sao chép từng cái, tất cả, hoặc xuất ra tệp văn bản.
- **Đăng nhập proxy** - tuỳ chọn tên đăng nhập và mật khẩu cho từng proxy (lưu được làm mặc định), và tuỳ chọn chia sẻ proxy cho máy khác trong mạng LAN.
- **Lọc và sắp xếp** - lọc theo trạng thái và nhóm, sắp theo tên, trạng thái, IP đi ra hoặc độ trễ. Các dòng chỉ đổi chỗ khi bạn đổi cách sắp xếp, không nhảy khi số đo cập nhật.
- **An toàn mạng LAN** - khi mở proxy cho mạng LAN, proxy nào chưa có mật khẩu sẽ bị nêu ra kèm nút đặt mật khẩu nhanh.
- **Gọn gàng** - khởi động cùng Windows (hoặc khi đăng nhập Mac) và chạy ngầm ở khay / thanh menu, thu xuống đó, mở lại thì bật lại các proxy đang chạy lần trước.
- **Sáng và tối** - mặc định theo hệ thống, hoặc chọn trong Cài đặt.
- **Vừa màn hình** - cửa sổ mở ở cỡ hợp với màn hình (Full HD, 2K, 4K, màn siêu rộng) và trên đúng màn hình lần trước.
- **10 ngôn ngữ** - Tiếng Việt, Anh, Trung giản thể, Nhật, Hàn, Tây Ban Nha, Bồ Đào Nha (Brazil), Nga, Pháp và Indonesia.
- **Đo tốc độ** - tải 10 MB qua proxy để biết tốc độ thật.
- **Chọn tên miền đi qua VPN** - chỉ những tên miền đã chọn (kèm tên miền con) đi qua VPN, còn lại đi thẳng.
- **Nối 2 VPN** - cho đường hầm của một proxy đi xuyên qua proxy khác, máy chủ VPN thứ hai chỉ thấy IP của VPN thứ nhất.
- **Sao lưu** - lưu mọi proxy vào một tệp có mật khẩu và khôi phục ở máy khác.
- **Nhật ký an toàn** - khoá và mật khẩu được che trong nhật ký, gửi đi hỏi trợ giúp không lộ gì.
- **Phím tắt** - Ctrl+F tìm, Ctrl+N thêm, Ctrl+A chọn hết, Delete xoá phần đang chọn, Esc bỏ chọn.
- **Tự cập nhật** - kiểm tra bản mới trên GitHub, tải bộ cài và đối chiếu SHA-256 trước khi chạy.

---

## Các màn hình

<img alt="Thêm tệp .conf" src="screenshots/vi/add.webp" width="760">

<img alt="Menu của một proxy" src="screenshots/vi/menu.webp" width="760">
