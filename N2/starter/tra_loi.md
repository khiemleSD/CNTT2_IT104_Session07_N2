# Trả lời bài N2

Đo ở chế độ thiết bị 390 px, Cỡ chữ Trung bình, ngăn Computed (hình hộp).

| Đo trên thẻ "Cơm cá kho tộ" | Số đo |
|---|---|
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px (320 − 6 − 1 − 20 − 20) |
| Lề trái, lề phải | 27 px, 27 px ((390 − 8 − 8 − 320) / 2) |
| Chiều cao tính đến viền | 176 px (1 + 16 + 30 + 16 + 48 + 16 + 24 + 24 + 1) |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang) | 400 px |

**Nếu bỏ quy tắc box-sizing**, thẻ rộng 367 px tính đến viền: khi đó mặc định là `content-box`, `width: 20rem` (320 px) chỉ áp cho vùng nội dung, trình duyệt cộng thêm đệm trái phải 20 + 20 px và viền 6 + 1 px, nên 320 + 40 + 7 = 367 px. Thẻ rộng hơn bản vẽ 47 px, lề hai bên chỉ còn (374 − 367) / 2 = 3,5 px.

**Ở Cỡ chữ Lớn**, Chrome đổi cỡ chữ gốc từ 16 px lên 20 px, nên 1rem = 20 px và `width: 20rem` = 400 px (đệm cũng tăng theo rem). 400 px lớn hơn khung 390 px của điện thoại nên thẻ rộng hơn khung; bài không dùng max-width để giới hạn nên điều này được chấp nhận.
