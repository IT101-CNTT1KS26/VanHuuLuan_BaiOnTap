# BÀI LÀM PHA 2 – HACKATHON 01 (ĐỀ ÔN TẬP)

- **Mã đề:** Ôn tập
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file cinesao/css/style.css.

- [x] Ảnh co giãn
- [x] Thẻ phim 1 / 2 / 3 mỗi hàng
- [x] Header, hero, chân trang xếp dọc dưới 768px
- [x] Sidebar dưới nội dung dưới 1024px, bên phải từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 17–19 (`.hero-inner { flex-direction: column; }` thiếu quy tắc `.hero-img { width: 100%; }` trước `@media (min-width: 768px)`) | Ở bề rộng dưới 768px (ví dụ 390px), do Mục 4.6 đã đặt `.hero-img { width: 45%; }`, ảnh hero nằm dưới chữ nhưng chỉ rộng 45% khung thay vì rộng hết 100% khung chứa như thiết kế. | Thêm `.hero-img { width: 100%; }` (và `.hero-inner { align-items: stretch; }`) ở phần quy tắc gốc mobile trước `@media (min-width: 768px)`. |
| 2 | Dòng 25–27 (`.layout { flex-direction: column; }` thiếu `align-items: stretch;` và chưa đặt lại thuộc tính của `.sidebar` dưới 1024px) | Ở bề rộng dưới 1024px (390px, 768px), do Mục 4.6 đã đặt `.layout { align-items: flex-start; }` và `.sidebar { flex: 0 0 300px; }`, cột `.sidebar` nằm dưới nội dung nhưng bị co gọn về bên trái theo nội dung (không rộng hết 100% khung), đồng thời `flex-basis: 300px` áp vào chiều cao dọc. | Thêm `align-items: stretch;` vào `.layout` ở phần quy tắc gốc và đặt `.sidebar { flex: auto; width: 100%; position: static; }` dưới 1024px; khôi phục `.sidebar { flex: 0 0 300px; width: auto; position: sticky; }` trong `@media (min-width: 1024px)`. |
| 3 | Dòng 56–58 (`.movie-card { flex-basis: 33.33%; }` trong `@media (min-width: 1024px)`) | Ở bề rộng từ 1024px trở lên (1024px, 1280px), vì `.movie-list` có `gap: 1.5rem`, tổng chiều rộng 3 thẻ kèm 2 khoảng hở (`3 × 33.33% + 3rem`) vượt quá 100% khung chứa khiến thẻ thứ 3 bị rớt dòng — mỗi hàng chỉ còn 2 thẻ phim thay vì 3 thẻ. | Đổi `flex-basis: 33.33%;` thành `flex-basis: 30%;` để 3 thẻ phim và 2 khoảng `gap: 1.5rem` vừa đủ trên 1 hàng ở cả 1024px và 1280px. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ phim trên hàng đầu | Chiều rộng thẻ phim đầu tiên (px) | Sidebar nằm bên phải hay bên dưới | Trang có cuộn ngang không |
|---|---|---|---|---|
| 390px | 1 | 351px | Bên dưới | Không |
| 768px | 2 | 331.78px | Bên dưới | Không |
| 1280px | 3 | 246px | Bên phải | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Các số đo ở cả 3 bề rộng (390px, 768px, 1280px) đều khớp đúng yêu cầu ở Mục 4.7: số thẻ phim mỗi hàng lần lượt là 1 / 2 / 3, sidebar nằm bên dưới ở 390px và 768px, nằm bên phải ở 1280px, và trang không bị cuộn ngang.
