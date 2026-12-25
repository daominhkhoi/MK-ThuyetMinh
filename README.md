# MK Thuyết Minh

App Windows thêm giọng đọc tiếng Việt vào video đã có sẵn sub tiếng Việt cháy trong hình. App tự đọc sub, tạo giọng nam đọc khớp từng câu, rồi xuất video mới. Phim gốc không bị sửa.

Mọi thứ chạy trên máy của bạn, không gửi phim hay lời thoại đi đâu. App chỉ dùng mạng để hỏi xem có bản mới không.

## Tải và cài

Tải **MK-ThuyetMinh-Setup.exe** ở [bản mới nhất](https://github.com/daominhkhoi/MK-ThuyetMinh/releases/latest) rồi mở. Không cần cài thêm gì khác. Cần Windows 10 hoặc 11 bản 64-bit và khoảng 2 GB trống.

Bộ cài chưa có chữ ký số nên Windows có thể hiện "Windows protected your PC". Bấm **More info**, rồi **Run anyway**.

Khi có bản mới, app sẽ hỏi lúc mở lên. Đồng ý thì app tự tải, cài và mở lại.

## Cách dùng

1. Kéo video vào cửa sổ. Kiểm tra khung đỏ có trùm hết sub, rồi bấm **Quét**.
2. Soát các câu có dấu `!`. **F3** nhảy tới câu `!` kế tiếp. **Enter** xác nhận câu đúng và xuống dòng. Bỏ chọn cột **Đọc** nếu không muốn đọc câu đó.
3. Chỉnh mức tiếng gốc rồi bấm **Xuất video**. File mới tên `<phim> - thuyet minh.mp4`, nằm cạnh phim gốc.

Phim dài 1 giờ 46 phút mất khoảng nửa tiếng trên laptop Ryzen 5 5625U, không cần card đồ họa rời.

Việc đang làm nằm trong thư mục `<phim>.thuyetminh` cạnh phim. Tắt app lúc nào cũng được, mở lại phim đó là làm tiếp. Xong hẳn thì xóa thư mục này.

## Khi có trục trặc

| Hiện tượng | Cách xử lý |
|---|---|
| Báo thiếu thành phần | Tải và cài lại `MK-ThuyetMinh-Setup.exe` |
| Không tìm thấy sub | Bật **Chỉnh vùng quét**, xem hình ở giây có sub, kéo khung đỏ cho trùm hết |
| Câu có dấu `⏱` | Giọng đọc dài hơn chỗ trống. Rút gọn chữ, hoặc vẫn xuất: câu sau sẽ lùi lại một chút |
| Mở video thì báo chuẩn hình không chép nguyên vào MP4 được | App không nén lại hình. Đổi video sang H.264 hoặc H.265 trước |

## Giới hạn

- Sub phải là chữ sáng viền tối, nằm giữa phần dưới của hình. Không đọc được sub chữ tối.
- Máy vẫn đọc sai khoảng 6 câu trong 100 câu. Phần lớn câu sai có dấu `!`, nhưng không phải tất cả.
- Mọi nhân vật dùng chung một giọng.

## Ghi công

Giọng đọc Hải Đăng của [VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS), Copyright 2025-2026 Pham Nguyen Ngoc Bao, Apache License 2.0. App còn dùng FFmpeg, Tesseract và thống kê từ OPUS OpenSubtitles. Danh sách đầy đủ nằm trong file `GIAY-PHEP.txt` ở thư mục cài.
