# MK Thuyết Minh

App Windows thêm giọng đọc tiếng Việt vào video có sẵn sub tiếng Việt cháy trong hình. App tự quét sub, phân tích sắc thái theo lời thoại và âm thanh cảnh gốc (bình thường, căng thẳng, trầm nhẹ, hỏi), tạo giọng nam đọc khớp từng câu rồi xuất video mới. Người trong phim nói nhanh thì giọng đọc nhanh theo, nói chậm thì chậm vừa phải để không bị kéo lê. Phim gốc không bị sửa.

Đọc sub, tạo giọng và xuất video đều chạy trên máy của bạn, không gửi phim hay lời thoại đi đâu. App dùng mạng để hỏi xem có bản mới không. Nếu bạn dán key Groq thì app còn gửi danh sách tên riêng trong phim cho Groq.

## Tải và cài

Tải **MK-ThuyetMinh-Setup.exe** ở [bản mới nhất](https://github.com/daominhkhoi/MK-ThuyetMinh/releases/latest) rồi mở. Không cần cài thêm gì khác. Cần Windows 10 hoặc 11 bản 64-bit và khoảng 2 GB trống.

Bộ cài chưa có chữ ký số nên Windows có thể hiện "Windows protected your PC". Bấm **More info**, rồi **Run anyway**.

Khi có bản mới, app sẽ hỏi lúc mở lên. Đồng ý thì app tự tải, cài và mở lại.

## Cách dùng

Trên cùng cửa sổ có bốn giai đoạn: **Chọn phim**, **Chuẩn bị**, **Đang làm**, **Xong**. Tới giai đoạn nào thì app chỉ hiện nút của giai đoạn đó.

1. Kéo video vào cửa sổ, hoặc bấm **Chọn video**.
2. Bấm **Tạo video thuyết minh** rồi chờ. File mới tên `<phim> - thuyet minh.mp4`, nằm cạnh phim gốc. Muốn để chỗ khác thì bấm **Đổi nơi lưu** ở giai đoạn Chuẩn bị, app nhớ cho những lần sau.

Phim dài 1 giờ 46 phút mất khoảng nửa tiếng trên laptop Ryzen 5 5625U, không cần card đồ họa rời.

Trong lúc làm, máy không tự ngủ. Bấm **Hủy** để dừng, bấm nút lại là làm tiếp.

Việc đang làm nằm trong thư mục `<phim>.thuyetminh` cạnh phim. Tắt app là thư mục này bị xóa. Nếu phim chưa làm xong hoặc có chỗ sửa chưa ghép vào video, app hỏi lại trước khi tắt, vì lần sau phải quét lại từ đầu. Máy mất điện giữa chừng thì thư mục còn nguyên, mở lại phim đó là làm tiếp.

### Muốn sửa câu đọc sai

Không bắt buộc. Khi phim đã Xong, bấm **Sửa câu** trước khi đóng app. Sửa rồi thì nút **Tạo video thuyết minh** hiện lại, bấm để có thêm một file mới. Bấm **Sửa câu** lần nữa để đóng bảng.

- Câu có dấu `!` là câu máy không chắc về chữ quét từ hình; câu có dấu `🔊` là câu máy nghi giọng đọc chưa tròn chữ, nên bấm **▶** nghe thử lại. **F3** nhảy tới câu có dấu kế tiếp. **Enter** xác nhận câu đúng và xuống dòng.
- Bấm **▶** để nghe thử, nhanh hay chậm đúng như trong video.
- Bỏ chọn cột **Đọc** nếu không muốn đọc câu đó.
- Chữ trong ngoặc vuông như `[tiếng nước chảy]` không được đọc. Muốn đọc thì xóa dấu ngoặc.
- Bấm **Chỉnh vùng quét** khi phim có thêm chữ khác gần sub, như sub tiếng nước ngoài. Nếu phim chưa quét, khung đỏ tự chỉnh theo câu chữ đầu tiên. Dòng nào lọt một phần ba vào khung là được đọc trọn. Kéo cạnh hay góc khung cho chỉ còn trùm sub tiếng Việt, app sẽ quét theo khung đó.
- Kéo thanh **Tiếng gốc khi có giọng đọc** để chỉnh tiếng phim to hay nhỏ.

### Đọc tên riêng nước ngoài cho đúng âm

Bình thường tên nước ngoài được đọc theo mặt chữ. Muốn đọc Lucifer thành "lu xi phơ", Eun Seo thành "ưn xơ" thì làm một lần:

1. Tạo key miễn phí ở [console.groq.com/keys](https://console.groq.com/keys).
2. Mở một video, bấm **Dán key Groq** rồi dán key vào.

Từ đó app tự nhờ Groq cho biết mỗi tên thuộc tiếng nào, rồi tự viết cách đọc. App chỉ gửi danh sách tên, không gửi lời thoại, hình hay tiếng. Key được mã hóa và chỉ lưu trên máy bạn. Mất mạng hay hết lượt miễn phí thì video vẫn làm xong, tên mới được đọc theo mặt chữ.

Tên nào nghe chưa ưng thì bấm **Tên riêng** khi phim đã Xong, sửa cột **Đọc là** rồi bấm **Tạo video thuyết minh** lần nữa. App chỉ đọc lại câu có tên đó và nhớ cách đọc cho các phim sau. Phần này dùng được cả khi không có key.

## Khi có trục trặc

| Hiện tượng | Cách xử lý |
|---|---|
| Báo thiếu thành phần | Tải và cài lại `MK-ThuyetMinh-Setup.exe` |
| Không tìm thấy sub | App tự mở khung đỏ ở chỗ có chữ đầu tiên. Kéo cạnh hay góc khung cho trùm hết sub rồi bấm lại |
| Câu có dấu `⏱` | Giọng đọc dài hơn chỗ trống nên câu sau lùi lại một chút. Rút gọn chữ nếu muốn khớp hơn |
| Mở video thì báo chuẩn hình không chép nguyên vào MP4 được | App không nén lại hình. Đổi video sang H.264 hoặc H.265 trước |
| Mở video thì báo không ghi thời gian của từng hình | File hình thô, thiếu mốc giờ. Đổi nó sang MP4 rồi mở lại |

## Giới hạn

- Sub phải là chữ sáng viền tối, nằm giữa phần dưới của hình. Không đọc được sub chữ tối.
- Máy vẫn đọc sai khoảng 2 tới 6 câu trong 100 câu, tùy phim. Phần lớn câu sai có dấu `!`, nhưng không phải tất cả.
- Mọi nhân vật dùng chung một giọng.
- Cách đọc tên riêng chỉ gần với âm gốc, vì ghép từ âm tiết tiếng Việt.

## Ghi công

Giọng đọc Hải Đăng của [VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS), Copyright 2025-2026 Pham Nguyen Ngoc Bao, Apache License 2.0. App còn dùng FFmpeg, Tesseract và thống kê từ OPUS OpenSubtitles. Danh sách đầy đủ nằm trong file `GIAY-PHEP.txt` ở thư mục cài.
