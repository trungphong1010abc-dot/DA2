# Đồ án II — Hệ thống nhúng IoT đo gián tiếp biến dạng đất phục vụ cảnh báo sạt lở

Hệ thống theo dõi **độ ẩm đất và sự thay đổi góc nghiêng** tại điểm quan trắc. Khi đất ẩm hơn, sức kháng cắt có thể giảm. Khi khối đất dịch chuyển, góc nghiêng tại vị trí gắn cảm biến có thể thay đổi. Kết hợp hai tín hiệu này với mức rung động giúp đánh giá xu hướng mất ổn định của đất.

Mô hình gồm hai ESP32. **Node** đo tại chỗ và truyền dữ liệu qua LoRa 433 MHz. **Gateway** tính các chỉ số ổn định, phân loại mức cảnh báo và gửi kết quả lên ThingsBoard để theo dõi từ xa. Điểm đo chỉ cần kết nối LoRa tới Gateway.

**Đại học Bách khoa Hà Nội** · Trường Điện – Điện tử · Khoa Tự động hóa · Tháng 7/2026

- Sinh viên thực hiện — Nguyễn Trung Phong (20222355) và Lương Thị Ngọc Hà (20222261)
- Giảng viên hướng dẫn — Hoàng Mạnh Cường
- [Báo cáo Đồ án II](B%C3%81O%20C%C3%81O%20%C4%90%E1%BB%92%20%C3%81N%202.docx)

## Hệ thống hoạt động như thế nào?

~~~text
Cảm biến độ ẩm đất ─┐
                    ├─► Node ESP32 ── LoRa 433 MHz ──► Gateway ESP32 ── Wi-Fi/MQTT ──► ThingsBoard
MPU6050 ────────────┘              ◄───── ACK ───────
~~~

1. **Đo độ ẩm.** Node lấy trung vị của 11 mẫu ADC hợp lệ từ cảm biến điện dung. Hai mốc hiệu chuẩn khô và ướt quy đổi giá trị này thành độ ẩm tương đối trên thang 0–100%.
2. **Đo độ nghiêng và rung động.** Node lọc gia tốc ba trục của MPU6050 trong khoảng 2 giây, tính góc nghiêng từ pitch và roll, rồi so sánh với lần đo trước để tính tốc độ thay đổi góc. Phần dao động của gia tốc cho biết mức rung RMS.
3. **Truyền dữ liệu.** Gateway kiểm tra CRC-16, mã thiết bị và số thứ tự gói để phát hiện gói trùng. Nếu sau 2,5 giây vẫn chưa nhận được ACK hợp lệ, Node lưu một gói trong bộ nhớ RTC để thử gửi lại ở chu kỳ đo tiếp theo.
4. **Phân tích và hiển thị.** Gateway tính các chỉ số, đưa bản tin JSON vào hàng đợi và gửi ACK cho Node. Hàng đợi RAM chứa tối đa 8 bản tin để gửi lên ThingsBoard khi có kết nối MQTT. ACK xác nhận việc tiếp nhận tại Gateway. Trạng thái cập nhật trên ThingsBoard được kiểm tra riêng.

**Chu kỳ đo hiện tại** — Node đo ngay khi khởi động, sau đó ngủ sâu và thức dậy mỗi 5 phút. Cứ 6 lần thức, Node thực hiện một lần đo, tương đương khoảng 30 phút. Gateway gửi thời gian ngủ đề xuất trong ACK theo mức cảnh báo. Firmware Node hiện chỉ in giá trị này ra Serial và dùng chu kỳ cố định.

## Cách đánh giá nguy cơ sạt lở

Gateway ước tính áp lực nước lỗ rỗng từ độ ẩm, sau đó dùng góc nghiêng và các tham số đất để tính ứng suất gây trượt và sức kháng cắt. Ba chỉ số được gửi lên ThingsBoard cùng dữ liệu cảm biến.

| Chỉ số | Ý nghĩa |
| --- | --- |
| `fs` — Hệ số an toàn FS | Tỷ số giữa sức kháng cắt và ứng suất gây trượt. FS càng thấp, đất càng dễ mất ổn định theo mô hình. |
| `di` — Chỉ số động DI | Kết hợp tốc độ thay đổi góc nghiêng và rung động RMS sau khi chuẩn hóa theo ngưỡng, với trọng số lần lượt là 70% và 30%. |
| `epsilon_star` — Chỉ số biến dạng gián tiếp ε* | Nghịch đảo của FS, không có đơn vị. Chỉ số này biểu thị xu hướng biến dạng theo mô hình. |

Với dữ liệu hợp lệ, Gateway ưu tiên mức nguy hiểm cao nhất khi bất kỳ chỉ số nào chạm ngưỡng.

| Mức cảnh báo | Điều kiện |
| --- | --- |
| `DANGER` — Nguy hiểm | FS ≤ 1,0 hoặc DI ≥ 1,0 hoặc ε* ≥ 1,0 |
| `WARNING` — Cần theo dõi | FS ≤ 1,3 hoặc DI ≥ 0,5 hoặc ε* ≥ 0,77 khi chưa đạt mức `DANGER` |
| `NORMAL` — Ổn định | FS > 1,3 và DI < 0,5 và ε* < 0,77 |

Khi cảm biến báo lỗi hoặc phép tính mất hiệu lực, Gateway trả về `WARNING` kèm `risk_status` là `SENSOR_ERROR` hoặc `ANALYSIS_INVALID`. Các tham số địa kỹ thuật hiện dùng giá trị giả định. Việc áp dụng ngoài hiện trường cần hiệu chuẩn cảm biến và xác định lại tham số theo mẫu đất tại điểm đo.

## Kết quả thực nghiệm

Chương 4 của báo cáo ghi nhận các kết quả sau trên mô hình thí nghiệm. Bài thử LoRa dùng chu kỳ **5 giây/gói**, mỗi khoảng cách thử 5 lần, mỗi lần 30 gói.

| Thử nghiệm | Kết quả |
| --- | --- |
| Phân loại cảnh báo với hộp đất có thể thay đổi góc nghiêng | 15/15 lần khớp mức dự kiến, gồm 5 lần cho mỗi mức |
| Truyền LoRa ở 10 m | Gateway nhận 149/150 gói (99,33%) |
| Truyền LoRa ở 50 m | Gateway nhận 144/150 gói (96%) |
| Hiển thị trên ThingsBoard | Hiển thị đủ 293 gói Gateway nhận được, độ trễ cập nhật trung bình 1,77 giây |
| Theo dõi Node trong 72 giờ | Hoàn thành 144 chu kỳ đo và truyền, 0 lần reset |

## Lắp ráp và chạy thử

Firmware viết bằng C++ với Arduino framework và PlatformIO. Cần hai ESP32 DevKit V1, hai module LoRa RA-02 (SX1278) có anten, một MPU6050 và một cảm biến độ ẩm đất điện dung.

### Kết nối phần cứng

| Thiết bị | Chân tín hiệu | Node | Gateway |
| --- | --- | --- | --- |
| RA-02 | SCK / MISO / MOSI | GPIO18 / 19 / 23 | GPIO18 / 19 / 23 |
| RA-02 | NSS (CS) / RST / DIO0 | GPIO5 / 14 / 26 | GPIO33 / 14 / 26 |
| MPU6050 | SDA / SCL | GPIO21 / 22 | — |
| Cảm biến độ ẩm | AOUT | GPIO34 | — |

Nối VCC với 3V3 và GND với GND trên từng mạch. Cấu hình chân nằm trong [project_config.h](src/common/project_config.h).

### Cấu hình và nạp firmware

1. Mở thư mục dự án bằng PlatformIO. Trong [project_config.h](src/common/project_config.h), điền `WIFI_SSID`, `WIFI_PASSWORD` và `TB_TOKEN` của thiết bị trên ThingsBoard. Kiểm tra `TB_HOST` và `TB_PORT` theo máy chủ đang dùng.
2. Cập nhật `SOIL_ADC_DRY`, `SOIL_ADC_WET` và các giá trị bù sai lệch của MPU6050 theo kết quả hiệu chuẩn.
3. Kết nối từng ESP32 qua USB và chạy lệnh tương ứng từ thư mục gốc. Nạp Gateway trước để sẵn sàng nhận lần đo đầu tiên của Node.

~~~bash
pio run -e gateway -t upload
pio run -e node -t upload
~~~

Mở Serial Monitor ở **115200 baud**. Trên Node, kiểm tra dòng `[DATA]` và phản hồi `[LoRa] ACK`. Trên Gateway, gõ `STATUS` để xem trạng thái LoRa, mạng và bộ đệm. Trên ThingsBoard, kiểm tra các trường `h_soil`, `beta_deg`, `fs`, `di` và `alert_level` của cùng một `packet_id`.

## Mã nguồn

| Tệp | Chức năng |
| --- | --- |
| [platformio.ini](platformio.ini) | Cấu hình hai môi trường `node` và `gateway`, thư viện LoRa và PubSubClient |
| [src/node/main.cpp](src/node/main.cpp) | Đọc cảm biến, lọc dữ liệu, gửi LoRa và quản lý deep sleep |
| [src/gateway/main.cpp](src/gateway/main.cpp) | Nhận gói, gửi ACK, quản lý hàng đợi và gửi dữ liệu qua MQTT |
| [src/common/protocol.cpp](src/common/protocol.cpp) | Định dạng gói tin, tạo và kiểm tra CRC |
| [src/common/analysis.cpp](src/common/analysis.cpp) | Mô hình địa kỹ thuật, tính chỉ số và phân loại cảnh báo |
