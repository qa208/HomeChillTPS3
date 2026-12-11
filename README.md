# HomeChillTPS

Plugin Paper 26.3 tích hợp Discord bot.

## Yêu cầu
- Paper 26.3
- Java 25
- Maven 3.9+
- Discord bot token và ID kênh text Discord

## Build
Mở terminal tại thư mục chứa `pom.xml` và chạy:

```bash
mvn clean package
```

File plugin sau khi build:
`target/HomeChillTPS-1.0.0.jar`

## Cài đặt
1. Copy `HomeChillTPS-1.0.0.jar` vào thư mục `plugins/`.
2. Khởi động server một lần để tạo `plugins/HomeChillTPS/config.yml`.
3. Tắt server, mở `plugins/HomeChillTPS/config.yml`.
4. Điền `discord.token` và `discord.channel-id`.
5. Bật Developer Mode trong Discord để copy Channel ID.
6. Mời bot vào server Discord với quyền View Channel, Send Messages, Embed Links, Read Message History và Use Application Commands.
7. Khởi động lại server.

## Lệnh trong Discord
- `/status`: Embed tổng quan.
- `/tps`: TPS Paper thực tế 1m/5m/15m.
- `/ping`: ping trung bình của người chơi đang online.
- `/motd`: MOTD.
- `/list`: danh sách người chơi online.

Lệnh slash có thể mất một khoảng thời gian để hiển thị sau lần đăng ký đầu tiên.

## Lệnh trong Minecraft
- `/hctps`: xem trạng thái.
- `/hctps reload`: tải lại cấu hình.

Permission: `homechilltps.admin` (mặc định OP).

## Cách tính Ping
Plugin hiển thị trung bình `Player#getPing()` của người chơi đang online. Đây là ping người chơi tới server, không phải ping từ Discord bot tới máy chủ.

## Lưu ý về danh sách người chơi
Discord giới hạn độ dài Embed. `display.max-player-names-in-embed` đặt số tên tối đa hiển thị trên Embed tự động; `/list` có thể hiển thị tối đa 100 tên trong một phản hồi. Muốn danh sách dài hơn nữa cần chia thành nhiều trang.

## Bảo mật
- Không đăng tải `config.yml` sau khi đã điền token.
- Nếu token bị lộ, hãy reset token trong Discord Developer Portal.
- Không cấp quyền Administrator cho bot nếu không cần thiết.

## Lưu ý phiên bản
Dự án cấu hình Paper API `26.3.build.+` và Java 25 theo hướng dẫn PaperMC. Nếu Paper 26.3 bạn đang dùng là build khác kênh hoặc API chưa được Maven resolve, hãy đổi `paper.version` sang build 26.3 cụ thể đang chạy.
