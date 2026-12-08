# Phân tích và thiết kế: sơ đồ ghế CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập | Sơ đồ phòng chiếu và `Còn trống <a>/<n> ghế` | Không có (các hàng độc lập nhau) |
| 2 | `tên ghế` (str) | `Đã đặt ghế <GHẾ>.` | `Lỗi: Ghế không hợp lệ`, `Lỗi: Ghế ngoài phòng chiếu`, `Lỗi: Ghế <GHẾ> đã có người đặt` |
| 3 | `tên ghế` (str) | `Đã hủy ghế <GHẾ>.` | `Lỗi: Ghế không hợp lệ`, `Lỗi: Ghế ngoài phòng chiếu`, `Lỗi: Ghế <GHẾ> chưa được đặt` |
| 4 | `số người k` (str -> int 1..10) | `Gợi ý: <đầu> đến <cuối>` hoặc `Không còn đủ ghế liền nhau.` | `Lỗi: Số người phải là số nguyên từ 1 đến 10` |
| Menu | Lựa chọn `1`..`5` (str) | Chạy chức năng tương ứng; chọn `5` in `Chúc quý khách xem phim vui vẻ!` và dừng | Nhập sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo `hall = make_sample_hall()`.
2. Lặp vô hạn:
   - In menu và đọc `choice`.
   - Chọn `"1"`: gọi `render(hall)` và `free_count(hall)` để in sơ đồ cùng số ghế trống.
   - Chọn `"2"` / `"3"`: nhập tên ghế, gọi `book` hoặc `cancel`; bắt `ValueError` in `Lỗi: ...`.
   - Chọn `"4"`: nhập số người `k`, kiểm tra nguyên trong khoảng `1..10`, gọi `find_block(hall, k)` để tìm dãy trống đầu tiên.
   - Chọn `"5"`: in lời chào và `break`.
   - Khác `"1"`..`"5"`: báo lựa chọn không hợp lệ và lặp lại.

## 3. Sơ đồ tham chiếu; kiểm chứng bằng is

Với `bad = [["."] * 3] * 2`, phép `* 2` chỉ sao chép tham chiếu đến **cùng một list hàng**:

```
bad ──► [ ref0, ref1 ]
            │     │
            └──┬──┘
               ▼
         ['.', '.', '.']
```

Kiểm chứng: `bad[0] is bad[1]` ra `True` (đặt ghế hàng A sẽ đổi luôn hàng B).

Với `good = [["."] * 3 for _ in range(2)]`, mỗi vòng tạo một list hàng mới:

```
good ──► [ ref0, ref1 ]
             │     │
             ▼     ▼
    ['.', '.', '.']  ['.', '.', '.']
```

Kiểm chứng: `good[0] is good[1]` ra `False`.

## 4. Công thức chỉ số và Big-O

- Công thức đổi tên ghế (ví dụ `C5`):
  - `row = ord(ten_ghe[0]) - ord('A')` → `ord('C') - ord('A') = 2`
  - `col = int(ten_ghe[1:]) - 1` → `5 - 1 = 4` (tức `hall[2][4]`).

| Thao tác | Big-O theo R, C | Lý do |
|---|---|---|
| Đặt ghế (`book`) | O(1) | Quy đổi trực tiếp ra `(row, col)` và truy cập/gán `hall[row][col]` theo chỉ số |
| Đếm ghế trống (`free_count`) | O(R × C) | Phải duyệt qua toàn bộ `R` hàng, mỗi hàng `C` ghế |
| Tìm khối ghế (`find_block`) | O(R × C) | Mỗi hàng duyệt đúng một lượt `C` ghế từ trái sang phải, tối đa `R` hàng |
