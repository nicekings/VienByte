# VienByte 0.4.7 trên Windows 11 x64

[Hướng dẫn sử dụng](VienByte-047.md) · [Bộ cài](https://github.com/nicekings/VienByte/releases/download/v0.4.7/VienByte-0.4.7-Setup-x64.exe) · [Portable](https://github.com/nicekings/VienByte/releases/download/v0.4.7/VienByte-0.4.7-win-x64.zip) · [SHA-256](https://github.com/nicekings/VienByte/releases/download/v0.4.7/VienByte-0.4.7-SHA256.txt)

## Phạm vi sửa lỗi

Bản 0.4.7 xử lý 85 lỗi và các nghi vấn ghi nhận khi kiểm thử 0.4.6, cùng lỗi ứng dụng có thể dừng đột ngột nếu mở đúng lúc đến lịch quét (BUG-086). Một số trường hợp dưới đây mới được xử lý một phần.

## Những gì đã kiểm tra

- Bộ kiểm thử tự động xUnit đạt **1.267/1.267 ca**. Bộ cài vượt qua bước tự kiểm tra.
- Cả **610 tệp** trong ZIP đều khớp mã SHA-256 của tệp tương ứng trong thư mục phát hành.
- Trong máy ảo Windows 11, bản 0.4.7 cài song song với 0.4.6. Cả 610 tệp cài ra khớp với gói. Các trang chính mở được và lựa chọn giao diện của bản trước được giữ lại. Gỡ 0.4.7 vẫn giữ bản 0.4.6, lịch sử và cài đặt cá nhân.
- Khi thử gỡ ứng dụng desktop bằng công cụ khác, VienByte giữ mốc qua lần đóng và mở lại. Với ứng dụng mẫu, thư mục được đánh dấu giữ lại vẫn còn sau khi dọn. Chức năng hoàn tác khôi phục các mục đã dọn trong phép thử. Khi chưa ghi mốc, danh sách dấu vết chỉ cho phép xem.

## Những trường hợp mới xử lý một phần

| Mục | Hành vi của phiên bản 0.4.7 |
| --- | --- |
| BUG-061 | Windows vẫn có thể hỏi quyền quản trị cho từng việc. VienByte báo trước số lần trong hộp xác nhận. |
| NGHI-014 | VienByte chưa tự lưu kết quả kiểm tra ổ đĩa. Bạn có thể sao chép lệnh để chạy lại. |
| NGHI-016 | Bản thu gọn Registry không giữ quyền riêng của từng khóa. Ứng dụng hiển thị cảnh báo. |
| NGHI-018 | Bộ cài cho biết phiên bản VienByte khác còn trên máy và cách gỡ. Người dùng quyết định có gỡ bản đó hay không. |

## Giới hạn

- Chưa kiểm tra trên Windows 10, chưa thử tạo USB trên thiết bị thật hoặc khởi động máy từ USB đã tạo.
- Kết quả với ứng dụng mẫu chưa bao quát trường hợp nâng cấp, hai bản 32 và 64 bit trùng tên hoặc gỡ ứng dụng thật qua WinGet.
- Bản thử nghiệm chưa ký số.
