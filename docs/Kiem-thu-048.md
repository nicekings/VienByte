# VienByte 0.4.8 trên Windows 11 x64

[Hướng dẫn sử dụng](VienByte-048.md) · [Bộ cài](https://github.com/nicekings/VienByte/releases/download/v0.4.8/VienByte-0.4.8-Setup-x64.exe) · [Portable](https://github.com/nicekings/VienByte/releases/download/v0.4.8/VienByte-0.4.8-win-x64.zip) · [SHA-256](https://github.com/nicekings/VienByte/releases/download/v0.4.8/VienByte-0.4.8-SHA256.txt)

## Những gì đã kiểm tra

- Bộ kiểm thử tự động xUnit đạt **1.327/1.327 ca**. Bộ cài vượt qua bước tự kiểm tra.
- Cả **610 tệp** trong ZIP đều khớp mã SHA-256 của tệp tương ứng trong thư mục phát hành. Cài trong máy ảo Windows 11 cũng cho đủ 610 tệp khớp.
- Bốn bộ tự kiểm giao diện đều đạt trên bản đóng gói cuối. Phần kiểm bố cục gồm 256 phép đo, có cửa sổ hẹp và giao diện tối.

| Nhóm | Kết quả trong máy ảo Windows 11 |
| --- | --- |
| Thanh bên và Bộ công cụ | Mở đúng 9 nhóm và Cài đặt, đủ 69 công cụ. |
| Tối ưu Windows | Đổi tab vẫn giữ lựa chọn. Áp dụng và hoàn tác đúng với nút Chế độ xem tác vụ và một dịch vụ. |
| Điểm khôi phục | Windows có điểm mới sau khi xác nhận. Nếu không tạo được, ứng dụng hỏi lại. Khi chọn dừng, không có thay đổi nào chạy. |
| Tiếng Anh | Các trang trong bộ tự kiểm không lẫn tiếng Việt. |
| Cài và gỡ | Gỡ xong, lịch sử vẫn còn. Phép thử cài cạnh 0.4.7 đạt trên một bản dựng trước đó của 0.4.8. |

## Lỗi đã sửa

- **Ứng dụng tự đóng với mã 0xC000027B.** Lỗi xảy ra khi luồng giao diện phải chờ một khóa trong lúc Windows đang vẽ trang. Phép thử tái hiện trước đây sập 8/8 lần, nay đạt 8/8 lần. Lỗi liên quan được Microsoft theo dõi tại [CsWinRT 2422](https://github.com/microsoft/CsWinRT/issues/2422).
- **Bộ nhớ tăng khi chuyển trang.** Một số trang cũ không được giải phóng. Sau khi sửa, bộ nhớ .NET đứng yên ở khoảng 2,5 MB qua 560 lần mở trang.
- **Kho phần mềm tốn nhiều bộ nhớ.** Bộ nhớ để lại sau mỗi lần mở giảm từ 30,9 MB xuống 7,5 MB.

## Giới hạn

- **Tải tệp ISO Windows 11** chưa được kiểm thử với một lượt tải thật. Microsoft có thể không cấp liên kết cho một số mạng. Khi đó, hãy dùng Media Creation Tool trong cùng trang.
- Sức khỏe và nhiệt độ ổ đĩa chưa được đối chiếu trên máy thật.
- Chưa kiểm tra trên Windows 10, chưa thử tạo USB trên thiết bị thật hoặc khởi động máy từ USB đã tạo.
- Một số mục trong bảng được kiểm trên các bản dựng trước trong cùng đợt, không chạy lại trên bản cuối.
- Mở và đóng Kho phần mềm dồn dập vẫn có thể đưa bộ nhớ lên 237 đến 386 MB. Mức này không tăng mãi.
- Bản thử nghiệm chưa ký số.
