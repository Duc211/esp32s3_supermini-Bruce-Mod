# Bruce - Bản Madara cho S3 SuperMini

![Bruce Main Menu](./media/pictures/bruce_banner.jpg)

Đây là bản firmware Bruce đã được tùy biến cho **ESP32-S3 SuperMini Madara**, không phải bản build đa board của dự án Bruce chính thức.

- Tên build: `v1.17 Duc211`
- Nền tảng: ESP32-S3 / Arduino
- Bo mạch mục tiêu: `S3_supermini_madara`
- Màn hình: ST7789, 172 x 320
- Điều khiển: 3 nút vật lý `UP / DOWN / OK`
- Dung lượng flash: 4 MB
- Hỗ trợ RGB LED, buzzer, Grove/I2C, UART, SPI và các module mở rộng
- Firmware sẵn có: `Bruce-S3_supermini_madara.bin`

Dự án gốc và tài liệu chính thức:

- [Repository Bruce gốc](https://github.com/pr3y/Bruce)
- [Trang Bruce](https://bruce.computer)
- [Wiki Bruce](https://wiki.bruce.computer/)

> Chỉ sử dụng các tính năng kiểm thử mạng và phát triển trên thiết bị và hệ thống bạn có quyền kiểm tra. Không sử dụng để can thiệp vào mạng của người khác.

## Khác với Bruce gốc trên GitHub

| Phần | Bruce gốc | Bản Madara này |
|---|---|---|
| Phần cứng hỗ trợ | Nhiều board và thiết bị khác nhau | Chỉ build mặc định cho `S3_supermini_madara` |
| Màn hình | Phụ thuộc từng board | ST7789 172 x 320, xoay 1 |
| Nút bấm | Phụ thuộc giao diện của từng board | 3 nút: UP = GPIO 3, DOWN = GPIO 2, OK = GPIO 1 |
| Flash | Phân vùng tùy từng board | Partition riêng cho 4 MB |
| Tên build | Theo nhãn phiên bản Bruce gốc | `v1.17 Duc211` |
| Menu BW16 | Không phải cấu hình riêng của bản gốc | Thêm giao diện BW16 qua UART cho firmware Madara |
| Đồng hồ thời gian thực | Phụ thuộc board và module RTC | Thêm hỗ trợ DS3231 tại địa chỉ I2C `0x68` |
| Phân bố chân | Độc lập theo từng board | Cấu hình cố định theo S3 SuperMini Madara |

Bản này được thu gọn sang một phần cứng duy nhất và bỏ một số board/module để tiết kiệm dung lượng flash. Một số thay đổi nằm ngoài nhánh Bruce gốc, vì vậy cần xem lịch sử git trước khi nâng cấp trực tiếp từ branch gốc.

### Bổ sung và thay đổi cụ thể

- Thêm menu **BW16** với quét Wi-Fi, chọn mạng mục tiêu, Bad BLE, Evil Portal và ghi log thông tin thu thập qua UART.
- Thêm đọc/ghi thời gian **DS3231** và các chức năng kiểm tra đồng hồ trong phần cài đặt.
- Giữ lại các biến thể phát triển trong nguồn, như menu spectrum/attack cũ khi build vẫn bao gồm.
- Thêm giao diện 3 nút phù hợp với bo mạch, không phụ thuộc bàn phím vật lý đầy đủ.
- Loại bỏ hỗ trợ đa board khỏi môi trường build mặc định; chỉ còn `S3_supermini_madara`.
- Điều chỉnh màn hình, đèn RGB, buzzer, bus I2C, SPI, UART, RF, IR và thẻ nhớ SD.
- Xây dựng với Arduino framework và thư viện FastLED cho LED RGB.

Một số module có trong Bruce gốc có thể không được kích hoạt trong bản này vì đã bị loại bỏ hoặc không phù hợp với flash 4 MB, ví dụ: Ethernet, FM, GPS, LoRa và WireGuard.

## Cấu hình phần cứng mặc định

| Chức năng | GPIO |
|---|---:|
| Nút OK | 1 |
| Nút DOWN | 2 |
| Nút UP | 3 |
| I2C SDA / Grove | 4 |
| I2C SCL / Grove | 5 |
| Pin đo pin battery | 6 |
| SD CS | 7 |
| TFT/SD/SPI MISO | 8 |
| TFT SCLK | 10 |
| TFT MOSI | 11 |
| TFT RST | 12 |
| TFT DC | 13 |
| CC1101 GDO0 | 16 |
| CC1101 GDO2 | 17 |
| NRF24 CS | 18 |
| NRF24 CE | 21 |
| Buzzer | 42 |
| TFT CS | 44 |
| TFT backlight | 43 |
| RGB LED | 48 |

UART mặc định dùng TX `4`, RX `5`. Bus SPI chung dùng SCLK `10`, MISO `8`, MOSI `11` và CS riêng cho từng module.

## Cài đặt firmware

### Dùng firmware `.bin` có sẵn

Tải `Bruce-S3_supermini_madara.bin`, sau đó nạp bằng `esptool.py`:

```bash
esptool.py --chip esp32s3 --port COM5 erase_flash
esptool.py --chip esp32s3 --port COM5 write_flash 0x0 Bruce-S3_supermini_madara.bin
```

Trên Linux/macOS:

```bash
esptool.py --chip esp32s3 --port /dev/ttyACM0 erase_flash
esptool.py --chip esp32s3 --port /dev/ttyACM0 write_flash 0x0 Bruce-S3_supermini_madara.bin
```

Thay `COM5` hoặc `/dev/ttyACM0` bằng cổng serial thực tế.

### Build từ mã nguồn

Yêu cầu:

- [PlatformIO](https://platformio.org/)
- Python 3
- Git

Tải phụ thuộc và build:

```bash
pio run -e S3_supermini_madara
```

Nạp trực tiếp:

```bash
pio run -e S3_supermini_madara -t upload
```

Chọn cổng serial nếu cần:

```bash
pio run -e S3_supermini_madara -t upload --upload-port /dev/ttyACM0
```

File `.bin` sau khi build thường nằm trong:

```text
.pio/build/S3_supermini_madara/firmware.bin
```

## Các tính năng chính

Bản này kế thừa các nhóm tính năng Bruce gốc phù hợp với phần cứng:

- Quét Wi-Fi, AP, Evil Portal và các công cụ mạng
- Quét và spam BLE
- RF 433 / CC1101
- RFID / NFC: PN532, ST25R3916
- IR, NRF24 và spectrum 2.4 GHz
- BadUSB / BadBLE
- JavaScript interpreter
- UART, I2C, SPI, JTAG, multimeter và serial CLI
- Quản lý SD, LittleFS, WebUI và file
- Đồng hồ thời gian thực DS3231
- Tính năng BW16 riêng cho firmware Madara

Danh sách có thể thay đổi tùy build và phần cứng kết nối. Menu của thiết bị là nguồn xác thực cuối cùng cho các tính năng đang hoạt động.

## Cấu trúc quan trọng

```text
boards/S3_supermini_madara/       Cấu hình và GPIO của board
boards/_jsonfiles/                JSON/pin variant của ESP32
src/core/menu_items/BW16Menu.cpp  Tính năng menu BW16
src/core/ds3231_clock.cpp         Đọc/ghi đồng hồ DS3231
platformio.ini                    Env và framework chung
custom_4Mb_madara.csv             Partition table 4 MB
Bruce-S3_supermini_madara.bin     Binary đã build
```

## Giấy phép và nguồn truyền thông

Bruce và các thư viện bên thứ ba trong dự án tuân theo giấy phép của dự án gốc và từng thư viện. Xem:

- [LICENSE](./LICENSE)
- [THIRD_PARTY.md](./THIRD_PARTY.md)
