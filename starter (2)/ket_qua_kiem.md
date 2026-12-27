# Phiếu kết quả kiểm
Họ tên: Lê Đức Anh
Lớp: CNTT3
Trình duyệt và phiên bản: Google Chrome 159.0.8154.113

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Chưa kiểm trực tuyến được (`validator.w3.org/nu/` trả về lỗi `HTTP 403` với yêu cầu tự động); cần tải tệp lên thủ công bằng trình duyệt để điền số lỗi, số cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Chưa kiểm trực tuyến được (`jigsaw.w3.org/css-validator/` chuyển hướng tới trang sự cố `https://status.w3.org/incidents/rldclvrkyfxb`); cần kiểm lại thủ công khi dịch vụ hoạt động trở lại |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | Theo tính toán bố cục CSS ở đúng 390 px (vùng nội dung `390 - 24 - 24 = 342 px`): 1 thẻ sản phẩm mỗi dòng (8 dòng, rộng `342 px`); 2 cột chân trang mỗi dòng (2 dòng, vì `150 + 24 + 150 = 324 px <= 342 px`, còn 3 cột cần `498 px > 342 px`); không cuộn ngang. *(Lưu ý: cửa sổ Chrome 159 không thu hẹp dưới `512 px`; ở `512 px` đo thực tế được 1 thẻ/dòng, 2 cột/dòng, không cuộn ngang — bạn nên mở F12 > chế độ thiết bị `390 px` để xác nhận trực tiếp trước khi nộp.)* |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | Theo tính toán CSS ở 390 px: `159 px` (`(342 - 24) / 2 = 159 px`, vì `.footer-col` có `flex: 1 1 150px` và `gap: 24px`). *(Ở `512 px` đo thực tế ngăn Computed là `220 px`; bạn nên kiểm lại đúng `390 px` trong F12 chế độ thiết bị.)* |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu trắng (`#ffffff` / `rgb(255, 255, 255)`). Vì độ ưu tiên của `.footer-col h2` là 1 lớp, 1 thẻ `(0, 1, 1)`, cao hơn `h2` trong quy tắc `h1, h2, h3` là 0 lớp, 1 thẻ `(0, 0, 1)` nên `.footer-col h2` vẫn thắng dù đứng trước trong tệp CSS. |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu xanh mưa (`#1f5f8b` / `rgb(31, 95, 139)`). Vì bộ chọn `h2` viết ở đầu tệp và `h2` trong `h1, h2, h3` có cùng độ ưu tiên là 0 lớp, 1 thẻ `(0, 0, 1)`; khi bằng độ ưu tiên, quy tắc viết sau (`h1, h2, h3`) sẽ thắng và ghi đè quy tắc viết trước. |
