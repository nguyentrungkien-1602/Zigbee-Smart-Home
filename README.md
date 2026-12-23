# Zigbee Smart Home

Hệ thống giám sát và điều khiển thiết bị trong nhà. Các node **STM32** đọc cảm biến và đóng ngắt đèn, quạt; **ESP32** làm gateway, đưa dữ liệu lên **ThingsBoard** qua MQTT. Gateway và các node trao đổi qua mô-đun **Zigbee** giao tiếp UART, 115200 baud.

```
ThingsBoard <--MQTT / Wi-Fi--> ESP32 gateway <--UART--> Zigbee ~~~ Zigbee <--UART--> STM32 nodes
```

## Thành phần

| Thư mục | Vi điều khiển | Chức năng |
| --- | --- | --- |
| `esp32_zigbee` | ESP32 | Gateway: MQTT, chế độ tự động, hàng đợi lệnh |
| `node1` | STM32F103C8T6 | Hai phòng: DHT11, BH1750, relay đèn và quạt |
| `node2` | STM32F103C8T6 | Đo dòng AC bằng ACS712 5 A, tính công suất |
| `node2_f4` | STM32F401CCU6 | Bản `node2` chạy trên STM32F4 |

## Đấu nối

| Board | Chân | Nối với |
| --- | --- | --- |
| ESP32 | GPIO16 (RX), GPIO17 (TX) | Mô-đun Zigbee |
| Các node STM32 | PA9 (TX), PA10 (RX) | Mô-đun Zigbee |
| `node1` | PB6 (SCL), PB7 (SDA) | Hai cảm biến BH1750 |
| `node1` | PB14, PB15 | DHT11 phòng 1, phòng 2 |
| `node1` | PA3, PA5 | Relay đèn phòng 1, phòng 2 |
| `node1` | PC13, PC14 | Relay quạt phòng 1, phòng 2 |
| `node2`, `node2_f4` | PA0 | Đầu ra ACS712 |

Relay kích ở mức thấp.

## Chạy dự án

1. Mở `esp32_zigbee/esp32_zigbee.ino` bằng Arduino IDE, cài thư viện `PubSubClient`, điền `ssid`, `password` và `token` (access token của thiết bị trên ThingsBoard) rồi nạp cho ESP32.
2. Nạp `node1` bằng STM32CubeIDE; nạp `node2` bằng Keil MDK, hoặc `node2_f4` bằng STM32CubeIDE.
3. Cấp nguồn cho gateway và các node. Dữ liệu hiện ở mục telemetry của thiết bị trên ThingsBoard.

## Dữ liệu và điều khiển

Telemetry: `room1_temp`, `room1_hum`, `room1_light`, `room1_led`, `room1_fan`, `room1_auto` (tương tự `room2_*`), `ac_current`, `ac_power`.

Điều khiển bằng RPC của ThingsBoard, lệnh nằm trong trường `cmd`:

- `NODE1:1:LED:ON`, `NODE1:2:FAN:OFF`: bật, tắt đèn hoặc quạt; số ở giữa là phòng.
- `NODE1:1:AUTO:ON`: chuyển phòng sang chế độ tự động.

Chế độ tự động: đèn bật khi ánh sáng dưới 30 lux, tắt khi trên 1000 lux và đã bật hơn 10 giây; quạt bật khi nhiệt độ trên 23 °C, tắt khi dưới 20 °C.

## Khung dữ liệu UART

| Chiều | Khung |
| --- | --- |
| Node → gateway | `NODE1:<phòng>:TEMP\|HUMID\|LUX:<giá trị>` |
| Node → gateway | `NODE2:1:AC\|AC_POWER:<giá trị>` |
| Gateway → node | `CMD:<id>:NODE1:<phòng>:LED\|FAN:ON\|OFF` |
| Node → gateway | `ACK:<id>:OK` |

Nếu chưa nhận được ACK, gateway gửi lại lệnh tối đa 3 lần, cách nhau 500 ms.
