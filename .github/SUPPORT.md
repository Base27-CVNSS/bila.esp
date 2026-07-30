# 🛟 Hỗ trợ tài khoản và thiết bị

Kho GitHub này quản lý mã nguồn mở của firmware Bila ESP/Xiaozhi. Yêu cầu khôi phục tài khoản, xác minh quyền sở hữu thiết bị và dịch vụ đám mây không được xử lý trong Issue công khai.

## 🔓 Gỡ liên kết thiết bị đã qua sử dụng

Nếu bạn mua hoặc nhận một thiết bị cũ vẫn còn liên kết với tài khoản của người khác:

1. Thu thập **mã thiết bị** và **địa chỉ MAC** theo hướng dẫn bên dưới.
2. Gửi riêng cả hai thông tin đến [xiaozhi.ai@tenclass.com](mailto:xiaozhi.ai@tenclass.com?subject=Device%20unbinding%20request).
3. Có thể dùng tiêu đề: `Yêu cầu gỡ liên kết thiết bị - Device ID XXX - MAC address XXX`.

Nếu cần xử lý nhiều thiết bị, hãy đính kèm danh sách mã thiết bị và địa chỉ MAC tương ứng.

> [!CAUTION]
> Chỉ gửi mã thiết bị và địa chỉ MAC qua email riêng. Không đăng các thông tin này trong Issue, Discussion, ảnh chụp màn hình hoặc nhật ký công khai.

### Vì sao cần cả hai thông tin?

- **Địa chỉ MAC** giúp nhận diện phần cứng vật lý.
- **Mã thiết bị** được lấy từ trợ lý AI đang chạy trên thiết bị, qua đó hỗ trợ xác minh người yêu cầu đang có thiết bị và có thể sử dụng thiết bị.

Hai thông tin giúp đội hỗ trợ xác định đúng bản ghi liên kết và giảm nguy cơ gỡ nhầm thiết bị.

### Cách tìm mã thiết bị

Nếu thiết bị có thể kết nối và hội thoại, hãy hỏi:

> Mã thiết bị của tôi là gì?

Ghi lại đầy đủ giá trị thiết bị trả về. Không dùng mã kích hoạt tạm thời để thay thế. Nếu thiết bị không thể hội thoại hoặc không trả về mã, hãy mô tả rõ trong email; đội hỗ trợ có thể yêu cầu bằng chứng sở hữu khác.

### Cách tìm địa chỉ MAC

1. Kết nối thiết bị đang bật với máy tính bằng cáp USB có truyền dữ liệu.
2. Mở cổng nối tiếp bằng phần mềm terminal. Nếu đã cài ESP-IDF, có thể chạy `idf.py monitor`.
3. Giữ cửa sổ terminal mở và khởi động lại thiết bị để thu đủ nhật ký khởi động.
4. Tìm một dòng tương tự:

   ```text
   wifi:mode : sta (aa:bb:cc:dd:ee:ff)
   ```

5. Giá trị trong ngoặc là địa chỉ MAC Wi-Fi cần gửi qua email.

Nếu không có dòng trên, hãy tìm từ khóa `MAC` hoặc `mac_address` trong nhật ký. Nếu vẫn không xác định được, hãy gửi tên chính xác của thiết bị và mô tả tình trạng qua email riêng.

> [!WARNING]
> Không tải nguyên bản nhật ký khởi động lên Issue công khai. Nhật ký có thể chứa địa chỉ MAC, UUID, tên Wi-Fi và dữ liệu riêng tư khác.

## ☁️ Yêu cầu tài khoản và dịch vụ đám mây khác

Đối với mã xác minh, khôi phục mật khẩu, kích hoạt, cấu hình tác nhân, dấu giọng nói, nhân bản giọng nói và các dịch vụ đám mây khác, hãy sử dụng trang [XiaoZhi AI](https://xiaozhi.me/).
