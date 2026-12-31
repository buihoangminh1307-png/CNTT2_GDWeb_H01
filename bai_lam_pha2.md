# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:**Bùi Hoàng Minh
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://claude.ai/share/aada2fbf-359f-4ee1-9428-523fa446e051

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tranggiay/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 2 / 3 / 5 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | @media (min-width: 768) {| Thiếu px ở dòng 12: máy không hiểu, nên màn hình to mà header vẫn xếp dọc như điện thoại, thẻ cũng không chia 3 cột.| thêm đơn vị px vào 768|
| 2 | img {  width: 100%;  height: 300px;}| Cố định height: 300px ở dòng 4: ảnh bị méo.| chỉnh height thành auto|
| 3 | .card { flex-basis: 20%; }| Từ 1024px trở lên, thẻ bị hẹp, hàng 4 thẻ còn thừa khoảng trống.| Sửa 20% thành 23%|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 7|204.06| KHÔNG|
| 768px | 7| 204.06| KHÔNG|
| 1280px | 7| 204.06| KHÔNG|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
