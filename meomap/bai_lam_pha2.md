# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:** Nguyễn Trần Đan Linh
- **Lớp:** CNTT1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Chat GPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
https://chatgpt.com/share/6b35c3b7-4c7c-83ec-b95c-93231c641034
https://chatgpt.com/share/6b35c3aa-f4b0-83ec-8389-ec63d979b7d9

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [ ] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)


| Lỗi | Dòng mã gây lỗi                                                 | Hậu quả (ở bề rộng nào, thấy gì)                                                                                                | Cách sửa                                            |
| --- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| 1   | `img { width: 100%; height: 300px; }`                           | Ở mọi bề rộng, ảnh bị kéo giãn hoặc bóp méo do chiều cao cố định 300px, không giữ đúng tỉ lệ ảnh gốc.                           | Đổi thành `height: auto;` và giữ `max-width: 100%;` |
| 2   | `@media (min-width: 768)`                                       | Media query không hoạt động vì thiếu đơn vị `px`. Tại 768px trở lên, `.hero` và `.card` vẫn xếp theo chiều dọc.                 | Sửa thành `@media (min-width: 768px)`               |
| 3   | `.card { flex-basis: 50%; }` trong `@media (min-width: 1024px)` | Tại màn hình từ 1024px, mỗi card chiếm 50% chiều rộng, khiến chỉ có thể bố trí 2 card trên một hàng thay vì 3 card như yêu cầu. | Đổi thành `flex-basis: 33.333%;`                    |



## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)


| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
| ------- | -------------------- | ---------------------------- | ------------------------- |
| 390px   | 1                    | 351px                        | Không                     |
| 768px   | 1                    | 691px                        | Không                     |
| 1280px  | 2                    | 535px                        | Không                     |


Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
