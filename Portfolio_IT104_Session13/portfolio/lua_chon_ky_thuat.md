# Lựa chọn kỹ thuật

> Ghi chú: Bản khởi tạo này chưa có `thiet_ke.md` của bộ phát. Màu sắc, phông và khoảng cách đang được ước lượng từ ảnh mẫu; cần đối chiếu lại với tài liệu gốc trước khi nộp.

## 1. Chia cột kỹ năng và dự án bằng Flexbox

**Lựa chọn:** Mình dùng `display: flex`, `flex-wrap: wrap`, `gap` và `flex-basis` theo ba mức. Kỹ năng lần lượt dùng 48%, 31% và 15%; dự án dùng 100%, 48% và 23%. **Cách khác:** đặt chiều rộng cố định bằng px, nhưng cách đó khó co giãn giữa các màn hình. Với container rộng tối đa 1088px, ở 1280px dự án có cơ sở 23% mỗi thẻ, đủ bốn thẻ cùng hàng; khoảng trống còn lại được `flex-grow` chia đều. Các số này là tính toán từ CSS, chưa phải số đo DevTools trên máy thật.

## 2. Chọn điểm ngắt và cách tổ chức mobile-first

**Lựa chọn:** Quy tắc gốc dành cho điện thoại; chỉ mở rộng tại `@media (min-width: 768px)` và `@media (min-width: 1024px)`, theo thứ tự nhỏ trước, lớn sau. **Cách khác:** dùng desktop-first với `max-width`, nhưng đề yêu cầu một hướng nhất quán và hai điểm ngắt cố định. Ở 390px kỹ năng là hai cột, dự án một cột; ở 768px lần lượt là ba và hai cột; từ 1024px là sáu và bốn cột. Mình sẽ kiểm lại tại 390, 768, 1024 và 1280px bằng Device Toolbar.

## 3. Căn giữa nội dung và tránh cuộn ngang

**Lựa chọn:** `.container` dùng `width: 92%`, `max-width: 1088px` và `margin: 0 auto`. **Cách khác:** đặt chiều rộng cố định, nhưng nó có thể tràn ở điện thoại. Với màn hình 1280px, container dừng ở 1088px nên hai lề là 96px; tại 390px, chiều rộng tính theo 92% là khoảng 358.8px. Ảnh dùng `max-width: 100%` và `height: auto`, còn các ô biểu mẫu dùng `width: 100%` để nằm trong khung. Cần kéo khung từ 320 đến 1400px để xác nhận không có thanh cuộn ngang.

## 4. Giữ nút dự án thẳng hàng

**Lựa chọn:** Mỗi `.project-card` là Flexbox theo chiều dọc và `.project-link` có `margin-top: auto`, nhờ đó liên kết được đẩy xuống cuối thẻ. **Cách khác:** thêm khoảng trắng hoặc chiều cao cố định cho từng mô tả, nhưng nội dung dài ngắn sẽ làm bố cục lệch và khó bảo trì. Mình chọn cách để nội dung tự nhiên, sau đó kiểm tra các thẻ trong cùng một hàng tại 768, 1024 và 1280px.
