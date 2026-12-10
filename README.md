# B2ZS_STM32

## Giới thiệu

Dự án minh họa việc mã hóa dữ liệu theo **B2ZS (Bipolar 2-Zero Substitution)** trên vi điều khiển **STM32F103C8T6** và xuất tín hiệu đường truyền qua DAC ngoài **MCP4725**. Dữ liệu được nhận từ máy tính qua UART, mã hóa thành các mức điện áp tương ứng với ký hiệu B2ZS, sau đó gửi đến DAC qua giao tiếp I2C theo nhịp timer.

Kho mã cũng có script MATLAB `Decode1.m` để thu và phân tích tín hiệu, đồng bộ bằng tương quan với header, giải mã chuỗi B2ZS và khôi phục dữ liệu.

## Chức năng chính

- Nhận dữ liệu qua USART1 bằng ngắt, cấu hình 115200 baud.
- Thêm header 8 bit và trường độ dài 16 bit trước dữ liệu đầu vào.
- Mã hóa chuỗi bit thành các mức `-1`, `0`, `+1` theo quy tắc B2ZS được triển khai trong firmware.
- Dùng TIM1 để điều khiển thời điểm cập nhật tín hiệu; gửi giá trị đến MCP4725 qua I2C1.
- Có script MATLAB hỗ trợ thu tín hiệu, đồng bộ, giải mã và chuyển dữ liệu bit thành ký tự.

## Phần cứng và cấu hình

- Vi điều khiển: STM32F103C8T6 (Blue Pill tương thích).
- DAC: MCP4725, địa chỉ I2C được cấu hình trong firmware là `0x60`.
- I2C1: PB6 (SCL), PB7 (SDA).
- USART1: PA9 (TX), PA10 (RX), 115200 baud.
- TIM1 tạo nhịp cập nhật tín hiệu.
- Cấu hình ngoại vi được lưu trong `da1.ioc` (STM32CubeMX).

> Đảm bảo nối chung GND giữa STM32 và DAC. Kiểm tra điện áp nguồn và mức logic của module MCP4725 trước khi kết nối.

## Cách sử dụng

1. Mở `da1.ioc` bằng STM32CubeMX/STM32CubeIDE hoặc mở project trong `MDK-ARM` bằng Keil MDK.
2. Kết nối MCP4725 với I2C1 và kết nối máy tính với USART1 qua USB-to-UART.
3. Nạp firmware lên STM32.
4. Gửi **40 byte** dữ liệu qua UART. Firmware hiện diễn giải ký tự `'1'` thành bit 1 và mọi ký tự khác thành bit 0.
5. Quan sát tín hiệu analog tại ngõ ra MCP4725 bằng oscilloscope hoặc thiết bị thu phù hợp.
6. Dùng `Decode1.m` trong MATLAB để thử thu, đồng bộ và giải mã tín hiệu. Script hiện được cấu hình ghi âm ở 8 kHz trong 15 giây; cần điều chỉnh ngưỡng và tham số lấy mẫu nếu thiết bị hoặc điều kiện đo khác nhau.

## Cấu trúc đáng chú ý

- `Core/Src/main.c`: khởi tạo ngoại vi, nhận UART, mã hóa B2ZS và điều khiển DAC.
- `da1.ioc`: cấu hình STM32CubeMX.
- `Decode1.m`: script MATLAB minh họa quy trình thu và giải mã.
- `dac.pdf`, `frame1.png`, `frame2.png`, `timer.png`: tài liệu/hình ảnh liên quan đến mạch và tín hiệu.

## Lưu ý

Đây là project thực nghiệm/đồ án minh họa truyền dữ liệu và xử lý tín hiệu. Hãy kiểm tra sơ đồ kết nối, tốc độ lấy mẫu và thời gian bit thực tế trước khi dùng kết quả giải mã cho một cấu hình phần cứng khác.
