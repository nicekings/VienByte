# VienByte 0.4.8 cho Windows x64

## Điểm mới trong 0.4.8

- **Thanh bên mới:** 9 nhóm theo việc cần làm và **Cài đặt** ở cuối. Mỗi nhóm mở ngay một trang làm việc với một hàng tab. Các công cụ còn lại nằm trong **Thêm**. **Bộ công cụ** dùng cùng cách chia nhóm.
- **Tổng quan:** xem cấu hình máy, sức khỏe và nhiệt độ ổ đĩa khi máy hỗ trợ, cùng danh sách việc cần xem.
- **Tối ưu Windows:** các thiết lập hiện sẵn trong từng tab, không cần mở khung. Thanh hành động nằm cố định ở dưới.
- **Điểm khôi phục:** khi xác nhận thay đổi, bạn có thể tạo điểm khôi phục Windows trước khi chạy. Lựa chọn này bật sẵn nếu có việc cần quyền quản trị. Nếu không tạo được, ứng dụng hỏi bạn có muốn tiếp tục không.
- **Ứng dụng đã cài:** khối **Gỡ bằng công cụ khác** thu còn một dòng kèm số ứng dụng. Bấm vào dòng này để mở.
- **Tải tệp ISO Windows 11:** chọn ngôn ngữ trong danh sách Microsoft cung cấp (mặc định English), VienByte lấy liên kết tải trực tiếp và đối chiếu mã SHA-256 với trang Microsoft. Phần tải thật chưa được kiểm thử. Nếu Microsoft không cấp liên kết, hãy dùng **Media Creation Tool** trong cùng trang.
- **Bộ nhớ và độ ổn định:** sửa một lỗi khiến ứng dụng tự đóng, giảm bộ nhớ khi chuyển trang và khi mở Kho phần mềm.
- **Giữ đủ công cụ của bản trước.** **Ctrl+K** dùng như trước.

Xem [các thay đổi và tình trạng kiểm thử](Kiem-thu-048.md).

## Lần đầu sử dụng

Mở bộ cài và chọn **Portable · Dùng ngay** để giải nén vào thư mục bạn chọn rồi chạy VienByte. Cách này giữ nguyên menu Bắt đầu. Bạn cũng có thể giải nén gói ZIP và mở VienByte.exe. Luôn di chuyển cả thư mục cùng các thư viện đi kèm.

Chọn **Cài đặt trên máy** để cài cho tài khoản Windows hiện tại và tạo lối tắt trong menu Bắt đầu. Mở lại bộ cài cùng phiên bản để gỡ. Các phiên bản được cài song song. Bộ cài cho biết bản khác còn trên máy và cách gỡ, không tự xóa bản đó. Cả hai cách đều dùng các tệp có sẵn trong bộ cài. Cài đặt cá nhân và lịch sử của VienByte lưu trong tài khoản Windows trên máy đang dùng, kể cả khi chạy Portable. Kho phần mềm vẫn dùng WinGet để cài ứng dụng khác qua mạng.

## Thông tin máy và thiết bị

Mở **Thiết bị và driver → Kiểm tra chức năng** rồi bấm **Kiểm tra tự động**. VienByte kiểm tra 9 nhóm ngay trên máy. Bạn có thể bấm **Dừng kiểm tra** để giữ kết quả của lần hoàn tất gần nhất. Lượt mặc định không bật camera, thu âm, phát tiếng hay ghi tệp đo tốc độ.

| Tab | Dùng khi bạn muốn |
| --- | --- |
| **Thông tin máy** | Xem cấu hình và phiên bản Windows. Bấm **Sao chép cấu hình** hoặc **Xuất cấu hình** để lưu thông tin dạng TXT. |
| **Kiểm tra chức năng** | Kiểm tra tự động, xem kết quả từng nhóm và thử trực tiếp thiết bị. |
| **Linh kiện** | Xem các chỉ số, cảnh báo, biểu đồ, cảm biến và thông tin sức khỏe ổ khi máy hỗ trợ. |

Kết quả được dùng chung trong phiên làm việc. Bấm **Chi tiết** để mở đúng linh kiện hoặc dùng nút thử tương ứng để chuyển sang bài kiểm tra. Dùng mũi tên ở góc trái hoặc Alt + ← để quay lại. Nhấn Ctrl+K và gõ “cau hinh may tinh”, “test ban phim”, “test SSD” hoặc “test USB” để mở nhanh.

### Đọc kết quả

| Nhóm | VienByte tự kiểm tra | Phần cần thử trực tiếp |
| --- | --- | --- |
| Màn hình và chuột | Thiết bị Windows nhận được và lỗi thiết bị nếu có | Soi điểm chết bằng 6 màu, nhấn Esc để thoát. Thử các nút chuột, bấm đúp và cuộn. |
| Bàn phím | Thiết bị bàn phím và trạng thái trình điều khiển | Chọn sơ đồ rồi nhấn từng phím hoặc tổ hợp. Nhấn Tab để rời sơ đồ. Tránh nhập mật khẩu khi thử phím. |
| Cảm ứng và touchpad | Khả năng chạm đa điểm và dấu hiệu nhận diện touchpad | Chạm, rê, kéo và thử các vùng trên lưới. |
| Mic, camera và loa | Đầu vào, đầu ra âm thanh đang hoạt động và camera được nhận diện | Đo mức mic, thu 5 giây để nghe lại, nghe thử loa trái và phải, bật xem trước camera. |
| Pin | Trạng thái sạc và độ chai khi có đủ thông số | Cắm và rút sạc để đối chiếu nếu cần. |
| CPU và GPU | Tính và đối chiếu mẫu nhanh trên CPU và GPU được hỗ trợ | Có thể chọn GPU và thời gian thử tải riêng. |
| Ổ đĩa | Thông tin ổ, SMART và NVMe tùy thiết bị | Chọn ổ khác nếu muốn đo tốc độ riêng trên ổ đó. |
| Cổng USB | Ổ USB đã kết nối | Cắm ổ lần lượt qua từng cổng rồi kiểm tra lại. |
| Wi-Fi và Bluetooth | Trạng thái kết nối Wi-Fi và bộ phát Bluetooth | Thử kết nối với mạng hoặc thiết bị cụ thể để đánh giá chất lượng. |

Windows có thể liệt kê nhiều thiết bị cho một bàn phím hay chuột. Việc Windows nhận thiết bị chưa xác nhận từng phím, hình ảnh hoặc âm thanh đều đạt. Thiếu dữ liệu có thể do máy không có thiết bị, trình điều khiển hoặc quyền đọc. Chỉ bật mic và camera khi muốn thử. Bản ghi mic được giữ trong bộ nhớ và xóa khi rời bài thử. VienByte không lưu hình ảnh camera.

### Chọn loa hoặc tai nghe

1. Mở **Thiết bị và driver → Kiểm tra chức năng → Mic, camera và loa**. Trong **Kiểm tra loa**, nếu có nhiều đầu ra, hãy chọn thiết bị bạn muốn nghe. Dòng **Mặc định** cho biết thiết bị Windows ưu tiên. Nếu chỉ có một đầu ra, VienByte chọn sẵn thiết bị đó.
2. Để âm lượng ở mức vừa phải. Bấm **Loa trái**, **Loa phải** hoặc **Hai loa** để nghe hai lần âm báo có sẵn của Windows. Nút **Nghe lại** của mic cũng dùng đầu ra bạn đã chọn. VienByte chỉ ghi nhớ lựa chọn trong phiên làm việc.
3. Nếu chưa có tiếng, xem thông báo về thiết bị và **Bộ trộn âm lượng**. Nếu loa cắm vào máy tính, hãy chọn đúng đầu ra âm thanh của máy. Đầu ra HDMI hoặc DisplayPort có thể dẫn tới màn hình không có loa. Sau khi kết nối thêm thiết bị, bấm **Tìm lại thiết bị**.

Ứng dụng không đổi âm lượng hay thiết bị mặc định của Windows. Tín hiệu của VienByte trong Windows chỉ xác nhận phần mềm đã chuyển âm thanh tới phiên phát. Bạn vẫn cần nghe trực tiếp để xác nhận loa bên nào có tiếng.

### Thử tải và đo tốc độ tùy chọn

Đánh dấu **Thử tải CPU và GPU** trước khi bấm kiểm tra, rồi xác nhận một lần. VienByte thử lần lượt CPU và GPU được hỗ trợ, mỗi loại 10 giây. Phép đo tốc độ tạo và xóa tệp 128 MiB trên ổ chứa thư mục tạm của Windows. VienByte bỏ qua phép đo nếu phát hiện cảnh báo ổ đĩa. Máy có thể nóng lên và quạt có thể quay nhanh. Có thể dừng giữa chừng. Kết quả khớp mẫu trong thời gian thử chỉ phản ánh lượt đo đó.

## Quét và sửa tệp hàng loạt

1. Chọn **Sửa lỗi → Sửa tệp hàng loạt**. Kéo thả hoặc chọn tối đa 50 tệp cục bộ. Chỉ những tệp bạn chọn mới được đọc. Không quét cả thư mục. Các tệp trùng đường dẫn được tính một lần.
2. Ứng dụng tự quét khi thêm tệp. Mặc định lưu cạnh tệp gốc bằng tên mới. Chọn **Đổi nơi lưu** để dùng một thư mục chung, chẳng hạn thư mục có đường dẫn ngắn. Giới hạn nén ban đầu là 1.024 KB. Nhập số mới rồi bấm **Quét lại** nếu cần.
3. Mở **Xem trước và chỉnh cách đọc** để đổi bảng mã, dấu phân cột và cách hiểu ngày hoặc số của từng cột. Sau khi chỉnh, bấm **Cập nhật kết quả**. Đối chiếu các cột chứa số điện thoại, CCCD và mã đơn hàng. Những giá trị chưa rõ nghĩa được giữ dạng chữ theo mặc định.
4. Bỏ chọn những việc không cần, bấm **Sửa tự động** và xác nhận một lần cho tất cả các tệp đã chọn. Từng việc có kết quả riêng trong lịch sử. Nếu tệp nguồn thay đổi hoặc tên đích đã tồn tại, kiểm tra lại thay vì ghi đè.

| Mã | Đầu vào và kết quả |
| --- | --- |
| TV09 | Nhận diện dấu hiệu văn bản TXT lỗi mã. Các phỏng đoán TCVN3, VNI hoặc Windows-1258 cần bạn kiểm tra trước khi chọn. Xuất TXT Unicode. |
| EX01–EX04 | Từ CSV, TSV hoặc TXT có cột, tạo một bảng XLSX mới. Tách cột, xử lý bảng mã và giữ chuỗi số gốc. Không tạo lại chữ số đã mất trong nguồn. |
| EX05, EX06, EX08 | Xét tiêu đề cột và giá trị. Áp dụng các quy ước ngày, tháng và số đã chọn vào cùng bảng XLSX. Dòng đầu là tiêu đề. Không sửa trực tiếp tệp XLSX hoặc công thức cũ. |
| DV02 | Nếu ảnh hoặc PDF vượt giới hạn, đề xuất tạo JPG hoặc PDF nén. PDF mới chỉ còn ảnh. |
| IN09 | OCR Việt và Anh trên máy, xuất TXT riêng. Việc nhận diện PDF dạng ảnh chỉ là gợi ý. Bạn có thể chọn hoặc bỏ chọn OCR. |
| FI07 | Tệp từ 4 GiB được đề xuất chia khi cần chép sang FAT32. Mỗi phần tối đa 2 GiB. Dùng Ghép tệp khi đã chép đủ các phần. |
| FI08 | Đường dẫn từ 260 ký tự cần thư mục đích ngắn hơn. VienByte sao chép và so sánh nội dung. |

## Quét và sửa lỗi trong một lượt

1. Ở **Tổng quan**, bấm **Quét và sửa lỗi** để bắt đầu ngay. Nếu đang ở thanh bên, vào **Sửa lỗi → Quét và sửa lỗi → Bắt đầu quét**. Bạn có thể bấm **Dừng kiểm tra** trước khi sửa. Trong lúc quét, VienByte chỉ đọc dữ liệu.
2. VienByte kiểm tra tình trạng máy, rà 33 tình huống và xem bốn nhóm bảo trì gồm tệp tạm, lối tắt, ứng dụng khởi động và đường dẫn trong lịch sử cá nhân. Kết quả gộp các việc trùng nhau, ẩn các mục bình thường và tách riêng cảnh báo hoặc mục chưa đọc được.
3. Xem những việc được chọn sẵn và bỏ chọn nếu thấy không phù hợp. Nếu cần, chọn thêm máy in mặc định, tệp đích hoặc trình điều khiển phù hợp trước khi duyệt. Có thể chuyển trang và quay lại bằng **Xem kết quả**. Kết quả tạm sẽ hết hiệu lực khi bắt đầu lượt mới hoặc đóng ứng dụng.
4. Bấm **Sửa tự động**, đọc danh sách rồi chọn **Xác nhận và sửa** một lần cho toàn bộ lượt. Nếu hủy, VienByte chưa thực hiện thay đổi nào. Windows có thể hỏi thêm quyền quản trị. Mở **Lịch sử và khôi phục** để xem kết quả từng việc và hoàn tác khi được hỗ trợ.
5. Nếu không phát hiện lỗi cần sửa, bạn có thể mở **Tất cả tình huống** để tìm theo triệu chứng. Trong 45 tình huống, 33 mục thuộc quét máy và 12 mục thuộc quét tệp.

**Dọn tệp là tùy chọn.** VienByte chỉ đề xuất tối đa 100 tệp thuộc các nguồn phù hợp. Mặc định, tệp được chọn sẽ chuyển vào vùng giữ trên cùng ổ nên dung lượng chưa được giải phóng. Nếu chọn **Xóa vĩnh viễn**, nút xác nhận sẽ đổi thành **Xác nhận sửa và xóa**. VienByte chỉ xóa sau khi đã chuyển và đối chiếu đúng tệp trong lượt này. Thao tác xóa hẳn không thể hoàn tác.

## Tải Windows 11

1. Mở **Sao lưu và cài Windows → Bộ cài Windows** và chọn thư mục lưu.
2. Chọn ngôn ngữ trong danh sách Microsoft cung cấp (mặc định **English**), rồi bấm **Tải tệp ISO Windows 11**.
3. VienByte lấy liên kết tải 64 bit trực tiếp từ Microsoft, tải tệp và đối chiếu với mã SHA-256 mà Microsoft công bố trên trang đó.

Danh sách ngôn ngữ lấy theo dữ liệu của Microsoft và không có tiếng Việt. Bạn có thể cài bản tiếng Anh rồi thêm tiếng Việt trong Cài đặt Windows. Nếu Microsoft tạm thời không cấp liên kết tải cho mạng hiện tại, hãy thử lại sau hoặc dùng **Media Creation Tool** trong cùng trang.

## Điểm khôi phục trước khi thay đổi

1. Chọn việc cần làm rồi mở **Xem lại thay đổi**.
2. Ở bước xác nhận, giữ hoặc bỏ lựa chọn tạo điểm khôi phục Windows. Lựa chọn bật sẵn khi có việc cần quyền quản trị.
3. Nếu Windows không tạo được điểm khôi phục, chọn tiếp tục hoặc dừng lại. VienByte không tự chạy tiếp.

Điểm khôi phục giúp đưa tệp hệ thống, driver và Registry về trạng thái trước đó. Nó không thay cho bản sao lưu tài liệu cá nhân. Để hoàn tác từng việc, dùng **Lịch sử và khôi phục**.

## Tìm công cụ

Nhấn **Ctrl+G** để mở danh sách màn hình.

Nhấn **Ctrl+K** để tìm ở bất kỳ trang nào. Có thể nhập có dấu hoặc không dấu, gõ tắt “ko”, “đc” và dùng mã lỗi. Nhấn **Enter** ở ô tìm công cụ để mở kết quả đầu tiên.

| Gõ thử | Kết quả ưu tiên |
| --- | --- |
| ko gõ đc tiếng việt | Kiểm tra bộ gõ tiếng Việt |
| mat tieng | Kiểm tra âm thanh |
| ổ C đầy | Kiểm tra dung lượng ổ hệ thống |
| wifi yếu | Chẩn đoán mạng |
| lỗi 0x00000709 | Mở công cụ máy in và điền mã lỗi |

## Các mục trên thanh bên

| Mục | Khi nào nên mở |
| --- | --- |
| **Tổng quan** | Xem cấu hình, tình trạng máy, việc cần xem và bắt đầu quét ngay |
| **Sửa lỗi** | Quét và sửa, tra theo triệu chứng hoặc mã lỗi, chẩn đoán, sửa tệp hệ thống và sửa tệp hàng loạt |
| **Dọn dẹp và riêng tư** | Dọn ổ đĩa, Registry, lối tắt, dữ liệu riêng tư, tệp trùng, phân tích dung lượng và các công cụ tệp |
| **Tối ưu Windows** | Tinh chỉnh Windows, ứng dụng khởi động, dịch vụ, File Explorer, menu chuột phải và Registry |
| **Ứng dụng** | Ứng dụng đã cài, kho phần mềm, cập nhật, gói Store, Office và tiện ích trình duyệt |
| **Thiết bị và driver** | Thông tin máy, kiểm tra chức năng, driver, kiểm tra và tối ưu ổ đĩa |
| **Mạng và máy in** | Kiểm tra mạng, DNS, máy in và chia sẻ trong mạng nội bộ |
| **Sao lưu và cài Windows** | Sao lưu hệ thống, điểm khôi phục, cứu tệp, tải Windows, tạo USB và tệp trả lời |
| **Lịch sử và khôi phục** | Xem kết quả và những việc có thể hoàn tác |

Mỗi mục mở trang làm việc với một hàng tab. Khi cửa sổ không đủ chỗ, bấm **Thêm** ở cuối hàng để mở các công cụ còn lại. Nếu không nhớ công cụ nằm ở đâu, nhấn **Ctrl+K**.

**Cài đặt** nằm cố định cuối thanh bên. Chọn **Giới thiệu** ở thanh tiêu đề để mở website và fanpage PremiumVNS.

## Các tình huống được hỗ trợ

### Phạm vi 33 mục tự kiểm tra

| Mã | Dấu hiệu được kiểm tra |
| --- | --- |
| TV01, TV02 | Bộ gõ ngoài có thể xung đột với bàn phím tiếng Việt của Windows, nhiều bộ gõ hoặc mục tự chạy trùng. |
| HT01, HT02, UP01 | Dịch vụ Search, Print Spooler hoặc Windows Update đặt khởi động tự động nhưng đang dừng. Bỏ qua dịch vụ khởi động thủ công khi nhàn rỗi. |
| AV01, AV02 | Đầu ra hoặc ứng dụng đang phát bị tắt tiếng hay mức âm lượng bằng 0. Người dùng chọn nếu cần bật lại. |
| IN02, IN04 | Lệnh in cục bộ của người dùng báo lỗi, đã gửi ít nhất 5 phút trước, hoặc đã có máy in nhưng thiếu máy mặc định. |
| NET05, NET06, NET09 | Nhiều lần tra cùng tên miền hết hạn, Wi-Fi dùng DHCP nhận địa chỉ 169.254.x.x, hoặc proxy cục bộ thiếu ứng dụng lắng nghe. |
| HS01, HS02 | Ứng dụng được ghi nhận làm chậm đăng nhập nhiều lần hoặc có lệnh tự chạy cá nhân bị lặp. Nhật ký hiệu suất có thể giới hạn quyền đọc. |
| HS06, UP02 | Ổ hệ thống sắp đầy hoặc cập nhật báo thiếu chỗ và có tệp đủ điều kiện dọn. Tệp trùng chỉ hiện một lần. |
| FI04, FI11, WIN04 | Lối tắt bị mất tệp đích, Explorer treo nhiều lần hoặc thiếu giao diện nền Windows. |
| UD01, UD04, UD05 | Store treo nhiều lần, dấu hiệu thiếu Visual C++ hoặc .NET Desktop Runtime phù hợp. Việc tra cứu gói cần quyền truy cập mạng tương ứng. |
| HT03, HT04, MH05 | Windows Update báo 0x80073712, tệp bộ đệm biểu tượng rỗng kéo dài, thiết bị báo mã 28 hoặc 31. |
| HT08, HT09, HS09, FI02, HT06 | Múi giờ, trợ năng, chế độ nguồn, đuôi tệp và ảnh thu nhỏ là lựa chọn cá nhân. VienByte đọc các thiết lập này nhưng chỉ đề xuất thay đổi khi bạn mở triệu chứng liên quan. |
| TV08 | Tìm cửa sổ dùng bàn phím UK khi đã có bàn phím US. Chỉ chọn chuyển nếu phím @ và dấu ngoặc kép bị sai. |
| FI03 | Đọc tùy chọn giấu tệp ẩn của Explorer. Chỉ hiện tệp ẩn khi bạn chọn. Không đổi thuộc tính hàng loạt. |
| GM01 | Nếu Windows cho phép ghi hình trò chơi, bạn có thể thử tắt khi đang gặp vấn đề. Thiết lập này không chứng minh nguyên nhân tụt FPS. |

Ba mục TV08, FI03 và GM01 luôn để trống khi quét lần đầu. Không coi thiết lập thông thường là lỗi.

## 24 tình huống dùng công cụ có sẵn

| Mã | Cách xử lý |
| --- | --- |
| IN02 | Đối chiếu lệnh in trước khi hủy hoặc khởi động dịch vụ hàng đợi đang dừng. |
| NET05, NET06 | Làm mới bộ đệm DNS. Nếu có nhập tên miền thì tra lại tên đó. Gia hạn DHCP khi Wi‑Fi nhận địa chỉ 169.254.x.x. |
| HS01, HS02 | Tắt mục tự chạy trong Run hoặc Startup của tài khoản hiện tại. |
| HS06, UP02 | Đưa tối đa 100 tệp tạm đủ điều kiện vào vùng giữ mỗi lượt. Muốn giải phóng dung lượng, chọn xóa hẳn trước khi xác nhận lượt sửa. |
| HS09 | Đổi từ Tiết kiệm điện sang Cân bằng khi có đúng gói. |
| FI02, FI03, FI11, HT06 | Hiện đuôi tệp, hiện mục ẩn hoặc bỏ ẩn đúng mục, mở Explorer tại This PC và bật hiển thị ảnh thu nhỏ. |
| FI04 | Chọn EXE cùng tên cho lối tắt Desktop bị hỏng. Giữ bản sao .bak. |
| FI07 | Chia tệp từ 4 GiB thành các phần tối đa 2 GiB. Dùng Ghép tệp trên ổ hỗ trợ tệp lớn. |
| UP01, HT01, HT02 | Khởi động dịch vụ Windows Update, Search hoặc Spooler nếu đang dừng và được phép. |
| UD01, HT04 | Gọi WSReset hoặc yêu cầu Windows cập nhật biểu tượng. Kiểm tra lại bằng mắt. |
| UD04, UD05 | Đối chiếu gói Visual C++ từ 2015 x86 hoặc x64, hay .NET Desktop Runtime 10 hoặc 11 x64 qua WinGet. Chọn đúng gói mà ứng dụng yêu cầu. |
| HT03 | Chọn kiểm tra hoặc sửa bằng DISM, SFC. DISM sửa bằng nguồn cục bộ. Sau lệnh sửa thành công, app gọi kiểm tra lại. Cần xem nhật ký để kết luận. |
| MH05 | Đối chiếu mã 28 hoặc 31 và gói INF x64 có chữ ký. Sao lưu gói OEM của thiết bị được chọn nếu xuất được. Windows quyết định driver sẽ sử dụng. |
| GM01 | Tắt ghi hình trò chơi của Windows nếu người dùng không cần. Đo lại FPS riêng. |

## 21 tình huống bổ sung

| Mã | Cách xử lý |
| --- | --- |
| TV01, TV02, TV08 | Nhận diện UniKey và EVKey, xử lý mục tự chạy dư, chuyển bố trí bàn phím có sẵn cho cửa sổ đã chọn. Thử gõ trong ô mẫu. Chế độ V/E và kiểu Telex, VNI trong bộ gõ cần tự kiểm tra. |
| TV09 | Xem trước văn bản TCVN3 hoặc VNI và lưu TXT Unicode mới. |
| EX01, EX02, EX03, EX04 | Đọc CSV, TXT, TSV gốc, chọn bảng mã và dấu phân cột. Xuất XLSX dạng chữ để giữ mã dài, số 0 ở đầu và công thức dưới dạng dữ liệu. Không thể khôi phục chữ số đã mất ở nguồn. |
| EX05, EX06, EX08 | Chuyển cột ngày hoặc tiền theo quy ước người dùng chọn. Xem trước giá trị trước và sau. Đối chiếu ô tô vàng, nhất là ngày có thể đảo tháng và số có dấu ngăn cách. |
| DV02 | Nén bản sao ảnh JPG, PNG hoặc PDF quét theo mức dung lượng. Ảnh đầu ra là JPG. PDF mới chỉ còn hình ảnh, mất lớp chữ và liên kết. |
| IN04, IN09 | Đặt máy in mặc định. Nhận dạng chữ Việt và Anh trên ảnh hoặc PDF, lưu TXT riêng. Soát lại họ tên, số và dấu. |
| NET09 | Tắt proxy thủ công của cá nhân khi đủ điều kiện. Bỏ qua cấu hình có tập lệnh hoặc dấu hiệu quản lý. |
| AV01, AV02 | Bỏ tắt tiếng hoặc tăng từ 0% lên 10% cho đầu ra mặc định hoặc phiên ứng dụng đã chọn. |
| FI08 | Tạo bản sao đường dẫn ngắn hơn, đối chiếu nội dung, giữ tệp gốc. |
| WIN04 | Mở lại Explorer nếu phiên hiện tại chưa có giao diện nền. |
| HT08, HT09 | Đổi múi giờ sang giờ Việt Nam hoặc tắt Phím dính, Phím lọc khi bật nhầm. |

## Giới hạn và dữ liệu

- Bảng tính đầu vào tối đa 12 MiB, 100.000 hàng, 300.000 ô. Hàng đầu được coi là tiêu đề, dòng trống có thể bị bỏ qua. Làm việc từ bản xuất gốc, không chỉnh trực tiếp tệp Excel đã lưu.
- Ảnh và PDF tối đa 64 MiB, tối đa 48 triệu điểm ảnh hoặc 30 trang. Chỉ dùng bản quét chưa ký. Ứng dụng từ chối PDF khi phát hiện dấu hiệu chữ ký, biểu mẫu hoặc mã hóa.
- Dữ liệu chuyển đổi được lưu thành tệp mới. Tên và đường dẫn có thể xuất hiện trong lịch sử. Nội dung dán, ô bảng tính và chữ nhận dạng không được ghi vào nhật ký tác vụ. Nếu tệp đã thay đổi, hãy chọn lại và kiểm tra lại.
- Kết quả xử lý phản ánh bước mà VienByte xác minh được. Không tự khởi động lại máy. Hủy lệnh in, xóa hẳn, sửa hệ thống và cài driver không có hoàn tác tự động.
- Bản thử nghiệm chưa ký số. Giữ các thư viện và thư mục đi kèm. Xem thêm thành phần và giấy phép trong tệp **Thu-vien.md** đi kèm ứng dụng.
