# 🤖 Bila ESP — Trợ lý AI giọng nói cho ESP32

<p align="center">
  <strong>Firmware trợ lý AI mã nguồn mở, ưu tiên tiếng Việt, chạy trên hệ sinh thái ESP32.</strong>
</p>

<p align="center">
  <a href="https://github.com/Base27-CVNSS/bila.esp/actions/workflows/build.yml"><img alt="Trạng thái biên dịch" src="https://github.com/Base27-CVNSS/bila.esp/actions/workflows/build.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="Giấy phép MIT" src="https://img.shields.io/github/license/Base27-CVNSS/bila.esp?style=flat-square"></a>
  <a href="https://github.com/Base27-CVNSS/bila.esp/stargazers"><img alt="Lượt yêu thích" src="https://img.shields.io/github/stars/Base27-CVNSS/bila.esp?style=flat-square"></a>
  <a href="https://github.com/Base27-CVNSS/bila.esp/forks"><img alt="Lượt phân nhánh" src="https://img.shields.io/github/forks/Base27-CVNSS/bila.esp?style=flat-square"></a>
  <a href="https://github.com/Base27-CVNSS/bila.esp/issues"><img alt="Vấn đề đang mở" src="https://img.shields.io/github/issues/Base27-CVNSS/bila.esp?style=flat-square"></a>
</p>

<p align="center">
  <strong>Tiếng Việt</strong> · <a href="README_en.md">English</a> ·
  <a href="README_zh.md">中文</a> · <a href="README_ja.md">日本語</a>
</p>

---

## 🌟 Giới thiệu

**Bila ESP** là firmware trợ lý AI giọng nói dành cho các dòng vi điều khiển ESP32. Thiết bị có thể nghe, hiểu, phản hồi bằng giọng nói, hiển thị trạng thái/cảm xúc và điều khiển phần cứng thông qua giao thức **MCP (Model Context Protocol)**.

Dự án kế thừa nền tảng kỹ thuật từ [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32), đồng thời tập trung xây dựng trải nghiệm dễ tiếp cận hơn cho cộng đồng Việt Nam: tiếng Việt là ngôn ngữ mặc định, tài liệu chính và biểu mẫu hỗ trợ được Việt hóa, còn cấu trúc giao thức và khả năng tương thích ngược vẫn được giữ nguyên.

> [!IMPORTANT]
> Bila ESP là firmware phía thiết bị. Khả năng nhận dạng giọng nói, mô hình ngôn ngữ, tổng hợp giọng nói và một số tính năng đám mây phụ thuộc vào máy chủ mà bạn kết nối.

## 🇻🇳 Trạng thái Việt hóa

| Hạng mục | Trạng thái | Ghi chú |
|---|---:|---|
| README chính | ✅ 100% | Nội dung, hướng dẫn và điều hướng bằng tiếng Việt |
| Chuỗi hiển thị trên thiết bị | ✅ 52/52 | Gói ngôn ngữ `vi-VN` đầy đủ, không thiếu khóa |
| Âm thanh hệ thống tiếng Việt | ✅ 16/16 | Bao gồm số, chào mừng, cấu hình Wi-Fi, kích hoạt và nâng cấp |
| Ngôn ngữ mặc định khi biên dịch | ✅ Tiếng Việt | Có thể đổi lại trong `menuconfig` |
| Biểu mẫu Issue và hướng dẫn hỗ trợ | ✅ 100% | Dành cho người dùng GitHub Việt Nam |
| Tên API, giao thức, mã nguồn và bo mạch | 🔒 Giữ nguyên | Tránh phá vỡ tương thích kỹ thuật và khả năng đồng bộ thượng nguồn |

## 🧭 Điều hướng nhanh

- [Tính năng nổi bật](#-tính-năng-nổi-bật)
- [Kiến trúc hoạt động](#-kiến-trúc-hoạt-động)
- [Phần cứng hỗ trợ](#-nền-tảng-và-phần-cứng-hỗ-trợ)
- [Cài đặt nhanh](#-cài-đặt-nhanh)
- [Biên dịch từ mã nguồn](#bien-dich-tu-ma-nguon)
- [Cấu hình tiếng Việt](#-cấu-hình-tiếng-việt)
- [Tài liệu kỹ thuật](#-tài-liệu-kỹ-thuật)
- [Giấy phép và ghi nhận](#giay-phep-va-ghi-nhan)

## ✨ Tính năng nổi bật

| Nhóm | Khả năng |
|---|---|
| 🎙️ Hội thoại giọng nói | ASR + LLM + TTS dạng luồng; hỗ trợ mô hình giọng nói thời gian thực đầu-cuối |
| 🗣️ Đánh thức ngoại tuyến | ESP-SR, cho phép tùy chỉnh từ khóa đánh thức |
| 🔊 Âm thanh | Truyền Opus, VAD, ngắt lời; phần cứng có AEC hỗ trợ hội thoại song công thời gian thực |
| 🌐 Kết nối | Wi-Fi, Ethernet có dây, USB RNDIS, 4G Cat.1 qua ML307/EC801E hoặc NT26 |
| 🔌 Giao thức | WebSocket hoặc MQTT + UDP |
| 🧠 MCP trên thiết bị | Điều khiển loa, LED, servo, GPIO và các ngoại vi khác |
| ☁️ MCP phía máy chủ | Mở rộng sang nhà thông minh, máy tính, tìm kiếm tri thức, email và dịch vụ bên ngoài |
| 🖥️ Hiển thị | OLED/LCD, biểu tượng cảm xúc, nền hội thoại và đầu vào camera trên bo mạch phù hợp |
| 👤 Nhận diện người nói | Tích hợp với [3D-Speaker](https://github.com/modelscope/3D-Speaker) ở phía dịch vụ |
| 🔋 Năng lượng | Hiển thị pin, theo dõi sạc và quản lý nguồn |
| 🌍 Đa ngôn ngữ | 38 ngôn ngữ; Bila ESP ưu tiên `vi-VN` |
| 📡 Cấp mạng | Điểm phát Wi-Fi hoặc BluFi |

## 🏗️ Kiến trúc hoạt động

```mermaid
flowchart TD
    A["🎙️ Micrô / từ khóa đánh thức"] --> B["Xử lý âm thanh trên ESP32"]
    B --> C{"Giao thức truyền"}
    C -->|WebSocket| D["Máy chủ hội thoại AI"]
    C -->|MQTT + UDP| D
    D --> E["ASR → LLM → TTS"]
    E --> F["🔊 Loa / 🖥️ màn hình"]
    D <--> G["MCP phía máy chủ"]
    B <--> H["MCP trên thiết bị: LED, GPIO, servo"]
```

Luồng chính:

1. Thiết bị thu âm sau khi được đánh thức hoặc khi người dùng nhấn nút.
2. Âm thanh được tiền xử lý và mã hóa Opus.
3. Dữ liệu được truyền qua WebSocket hoặc MQTT + UDP.
4. Máy chủ thực hiện nhận dạng giọng nói, suy luận mô hình ngôn ngữ và tổng hợp tiếng nói.
5. ESP32 phát âm thanh phản hồi, cập nhật màn hình và thực thi công cụ MCP nếu có.

<p align="center">
  <img src="docs/mcp-based-graph.jpg" alt="Sơ đồ điều khiển thiết bị qua MCP" width="520">
</p>

## 🧩 Nền tảng và phần cứng hỗ trợ

### Dòng chip

- ESP32
- ESP32-C3
- ESP32-C5
- ESP32-C6
- ESP32-S3
- ESP32-S31
- ESP32-P4

### Ma trận bo mạch

Nhánh hiện tại chứa **138 thư mục bo mạch** và **171 biến thể phát hành**. Có thể xem danh sách chính xác bằng lệnh:

```bash
python3 scripts/build.py --list-boards
```

Một số bo mạch tiêu biểu:

- Espressif ESP32-S3-BOX-3, ESP32-S3-Korvo, ESP32-P4 Function EV Board
- M5Stack CoreS3, Tab5, AtomS3R + Echo Base, CoreP4
- Waveshare ESP32-S3/C6/P4 với LCD, AMOLED hoặc e-paper
- LILYGO T-Circle-S3, T-CameraPlus-S3
- SenseCAP Watcher, DFRobot K10 và nhiều thiết kế cộng đồng

<p align="center">
  <img src="docs/v1/espbox3.jpg" alt="ESP32-S3-BOX-3" width="210">
  <img src="docs/v1/m5cores3.jpg" alt="M5Stack CoreS3" width="210">
  <img src="docs/v1/waveshare.jpg" alt="Waveshare AMOLED" width="210">
  <img src="docs/v1/sensecap_watcher.jpg" alt="SenseCAP Watcher" width="210">
</p>

## 🚀 Cài đặt nhanh

### Cách 1 — Nạp firmware có sẵn

Phù hợp với người mới, không cần cài môi trường lập trình:

1. Xác định đúng tên bo mạch và dung lượng Flash/PSRAM.
2. Tải đúng firmware tương ứng từ mục [Releases](https://github.com/Base27-CVNSS/bila.esp/releases).
3. Kết nối bo mạch bằng cáp USB có truyền dữ liệu.
4. Nạp firmware theo hướng dẫn của nhà sản xuất bo mạch.
5. Khởi động lại, kết nối điểm phát cấu hình và nhập thông tin Wi-Fi.

> [!CAUTION]
> Không nạp firmware của bo mạch “gần giống”. Hai sản phẩm có cùng hình dáng vẫn có thể dùng chân GPIO, màn hình, codec âm thanh hoặc bộ nhớ khác nhau.

### Cách 2 — Biên dịch từ mã nguồn

Phù hợp với nhà phát triển muốn tùy biến phần cứng, từ khóa đánh thức hoặc giao thức.

<a id="bien-dich-tu-ma-nguon"></a>

## 🛠️ Biên dịch từ mã nguồn

### Yêu cầu

- Git
- Python 3
- CMake/Ninja do ESP-IDF quản lý
- VS Code hoặc Cursor với tiện ích ESP-IDF
- **ESP-IDF v6.0.2** được khuyến nghị
- ESP-IDF 5.5.x chỉ dùng cho các bo mạch cũ đã được tài liệu hóa

Linux thường cho tốc độ biên dịch nhanh và ít lỗi trình điều khiển hơn Windows.

### Các bước cơ bản

```bash
git clone https://github.com/Base27-CVNSS/bila.esp.git
cd bila.esp

# Kích hoạt môi trường ESP-IDF
source /duong-dan-den-esp-idf/export.sh

# Kiểm tra phiên bản
idf.py --version

# Xem toàn bộ bo mạch/biến thể hợp lệ
python3 scripts/build.py --list-boards

# Ví dụ biên dịch một biến thể
python3 scripts/build.py bread-compact-wifi --name bread-compact-wifi
```

Hoặc cấu hình thủ công:

```bash
idf.py set-target esp32s3
idf.py menuconfig
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```

Trên Windows, thay cổng nối tiếp bằng giá trị thực tế, ví dụ `COM5`.

## 🇻🇳 Cấu hình tiếng Việt

Tiếng Việt đã là lựa chọn mặc định. Để kiểm tra hoặc thay đổi:

```bash
idf.py menuconfig
```

Đi tới:

```text
Bila ESP - Trợ lý AI
└── Ngôn ngữ mặc định
    └── Tiếng Việt
```

Tài nguyên nằm tại:

```text
main/assets/locales/vi-VN/
├── language.json
├── welcome.ogg
├── wificonfig.ogg
├── activation.ogg
├── upgrade.ogg
└── ...
```

Không sửa trực tiếp `main/assets/lang_config.h` vì đây là tệp được sinh tự động khi biên dịch.

## 📚 Tài liệu kỹ thuật

| Nội dung | Tài liệu |
|---|---|
| Tương thích và chuyển đổi ESP-IDF 6 | [Hướng dẫn ESP-IDF 6](docs/esp-idf-6-migration.md) |
| Tạo bo mạch mới | [Hướng dẫn bo mạch tùy chỉnh](docs/custom-board.md) |
| Kiến trúc âm thanh | [Thiết kế hệ thống âm thanh](main/audio/README.md) |
| Điều khiển IoT bằng MCP | [Cách sử dụng MCP](docs/mcp-usage.md) |
| Luồng tương tác MCP | [Đặc tả giao thức MCP](docs/mcp-protocol.md) |
| Truyền thông WebSocket | [Đặc tả WebSocket](docs/websocket.md) |
| Truyền thông MQTT + UDP | [Đặc tả MQTT + UDP](docs/mqtt-udp.md) |
| Quy chuẩn mã nguồn | [Quy tắc viết mã](docs/code_style.md) |
| Cấu hình BluFi | [Hướng dẫn BluFi](docs/blufi.md) |

## 🗂️ Cấu trúc dự án

```text
bila.esp/
├── main/
│   ├── application.*          # Vòng lặp chính và hành vi cấp cao
│   ├── audio/                 # Codec, tác vụ âm thanh, VAD, đánh thức
│   ├── boards/                # Cấu hình theo từng bo mạch
│   ├── display/               # OLED, LCD, LVGL và biểu cảm
│   ├── protocols/             # WebSocket, MQTT + UDP
│   ├── assets/locales/vi-VN/  # Chuỗi và âm thanh tiếng Việt
│   └── mcp_server.*           # Công cụ MCP trên thiết bị
├── docs/                      # Tài liệu kỹ thuật
├── scripts/                   # Biên dịch, sinh tài nguyên, kiểm thử
└── .github/                   # CI và biểu mẫu hỗ trợ
```

## ✅ Kiểm thử

```bash
# Kiểm thử công cụ biên dịch phía máy chủ
python3 -m unittest discover -s scripts/tests -v

# Kiểm tra danh sách bo mạch
python3 scripts/build.py --list-boards

# Biên dịch biến thể cần xác minh
python3 scripts/build.py <thu-muc-bo-mach> --name <ten-bien-the>
```

Biên dịch thành công không thay thế kiểm thử trên phần cứng thật. Với thay đổi âm thanh, cần kiểm tra thu/phát, đánh thức, VAD, ngắt lời, kết nối lại và AEC nếu bo mạch hỗ trợ.

## 🔐 Quyền riêng tư và hỗ trợ

- Không đăng công khai token, mật khẩu Wi-Fi, UUID, địa chỉ MAC, mã thiết bị hoặc nhật ký chưa che thông tin nhạy cảm.
- Lỗi mã nguồn/firmware: tạo [Issue mới](https://github.com/Base27-CVNSS/bila.esp/issues/new/choose).
- Gỡ liên kết thiết bị cũ và yêu cầu tài khoản: xem [Hướng dẫn hỗ trợ](.github/SUPPORT.md).
- Dịch vụ cấu hình tác nhân và đám mây: truy cập [xiaozhi.me](https://xiaozhi.me/).

## 🤝 Đóng góp

1. Fork kho mã nguồn.
2. Tạo nhánh theo tính năng hoặc lỗi cần sửa.
3. Giữ thay đổi tập trung, không định dạng hàng loạt tệp không liên quan.
4. Chạy kiểm thử phù hợp và ghi rõ bo mạch đã xác minh.
5. Mở Pull Request với mô tả, ảnh/log và cách kiểm thử.

Mã C/C++ tuân theo phong cách Google và cấu hình `.clang-format` của dự án.

<a id="giay-phep-va-ghi-nhan"></a>

## ⚖️ Giấy phép và ghi nhận

Dự án được phát hành theo [Giấy phép MIT](LICENSE). Bạn được phép sử dụng, sao chép, sửa đổi, hợp nhất, xuất bản, phân phối, cấp phép lại và thương mại hóa theo các điều kiện của giấy phép.

Khi phân phối bản sao hoặc phần đáng kể của phần mềm, cần giữ lại:

1. Thông báo bản quyền gốc.
2. Toàn văn thông báo cấp phép MIT.

Không thay thế hoặc xóa tệp `LICENSE`. Xem thêm [Hướng dẫn tuân thủ bản quyền và thương mại hóa](THONG_TIN_PHAP_LY.md).

### Nguồn dự án

- Dự án thượng nguồn: [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
- Bản quyền: Shenzhen Xinzhi Future Technology Co., Ltd. và các cộng tác viên dự án
- Bản Việt hóa/định hướng cộng đồng: [Base27-CVNSS](https://github.com/Base27-CVNSS)

---

<p align="center">
  <strong>⭐ Nếu Bila ESP hữu ích, hãy đánh dấu sao để ủng hộ cộng đồng phần cứng AI tiếng Việt.</strong>
</p>
