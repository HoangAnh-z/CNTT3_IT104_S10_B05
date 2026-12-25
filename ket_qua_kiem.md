# Phiếu kết quả kiểm

Họ tên: Bùi Hoàng Anh
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chrome://version 159.0.8154.113 (Official Build) (arm64)

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ mỗi dòng; 2 cột chân trang mỗi dòng; không cuộn ngang. |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Tiêu đề cột có màu #ffffff; vì `.footer-col h2` có độ ưu tiên cao hơn `h1, h2, h3`. |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | tiêu đề cột màu #1f5f8b; vì 2 quy tắc có cùng độ ưu tiên nhưng `h1, h2, h3` viết sau. |
