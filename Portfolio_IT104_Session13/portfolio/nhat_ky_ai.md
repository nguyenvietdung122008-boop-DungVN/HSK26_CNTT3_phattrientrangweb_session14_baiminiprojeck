# Nhật ký sử dụng AI

| # | Quyết định | Nội dung | Bằng chứng / cách kiểm |
|---|---|---|---|
| 1 | Giữ | Dùng cấu trúc HTML ngữ nghĩa gồm `header`, `nav`, `main`, `section`, `article`, `form` và `footer`; có bốn section bắt buộc cùng mục nâng cao Hành trình học. | Đối chiếu mã nguồn: có 4 `section` bắt buộc với đúng ID, 4 `article.project-card`, 6 `li.skill-item` và 3 `li.journey-item`. |
| 2 | Giữ | Dùng mobile-first với Flexbox; các truy vấn chỉ dùng hai mốc `min-width: 768px` và `min-width: 1024px`. | Rà soát `css/style.css`: có đúng hai khối `@media`, không dùng `display: grid`, `float`, JavaScript hoặc `max-width` trong truy vấn. |
| 3 | Sửa | Điều chỉnh thẻ dự án thành Flexbox dọc và đẩy liên kết xuống đáy bằng `margin-top: auto`, thay vì dùng khoảng trắng cố định trong mô tả. | Kiểm tra quy tắc `.project-card` và `.project-link`; cần xác nhận trực quan ở 768, 1024 và 1280px bằng trình duyệt. |
| 4 | Giữ | Biểu mẫu dùng nhãn riêng, `required`, `minlength`, `maxlength`, kiểu `email` và `pattern` cho điện thoại. | Đối chiếu từng trường với bảng yêu cầu; cần thử gửi biểu mẫu khi để trống và nhập số điện thoại sai định dạng trên trình duyệt. |
| 5 | Loại bỏ | Không dùng CSS Grid, JavaScript, framework, `position: absolute/fixed`, CSS nội tuyến hoặc `!important`. | Tìm các từ khóa bị cấm trong HTML và CSS; không có các khai báo đó trong bộ mã hiện tại. |

## Câu lệnh đã gửi AI

“Hãy hoàn thiện tất cả bỏ giới hạn phạm vi AI cho phép.”

## Việc cần xác nhận trước khi nộp

- Thay địa chỉ email và liên kết GitHub minh họa bằng thông tin thật.
- Thay các ảnh SVG minh họa dự án bằng ảnh chụp màn hình 16:10 của các trang do mình thực sự dựng; thay ảnh đại diện nếu muốn.
- Chạy `kiem_tra.py` của bộ phát, Nu Html Checker và CSS Validator. Các công cụ này chưa được chạy trong môi trường tạo tệp hiện tại.
- Đo lại các bề rộng, chiều cao vùng chạm và kiểm tra cuộn ngang trong trình duyệt từ 320px đến 1400px.
