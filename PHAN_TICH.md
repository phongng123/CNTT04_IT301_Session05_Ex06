# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
|1 |_data[2] = _data[1] |["Đón khách", "Bến Thành", "Bến Thành", None] |
|2 |_data[3] = _data[2] |["Đón khách", "Bến Thành", "Bến Thành", "Bến Thành"] |

Vòng làm mất "Sân bay": Vòng đầu làm mất “Sân bay” vì _data[2] bị ghi đè trước khi điểm đó được dịch

## 2. Vòng dịch đúng chiều; chạy tay lại
Dịch từ cuối về đầu: for j in range(self._size, index, -1)
| Vòng (j) | Lệnh gán | _data sau vòng |
|3 |_data[3] = _data[2] |["Đón khách", "Bến Thành", "Sân bay", "Sân bay"] |
|2 |_data[2] = _data[1] |["Đón khách", "Bến Thành", "Bến Thành", "Sân bay"] |
- Sau khi đặt “Chợ Lớn” vào vị trí 1 lộ trình là ["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"], đã dịch 2 tham chiếu

## 3. Vì sao lần chèn thứ hai báo IndexError
Sau lần chèn đầu _size và _capacity đều bằng 4, code cũ không mở rộng vùng lưu trữ trước khi chèn nhưng nó cũng giữ nguyên index = -1, rồi vòng lặp cuối cùng ghi vào _data[4], vượt chỉ số hợp lệ

## 4. Chỉ số âm
Code cũ giữ nguyên -1 trong khi với 4 điểm -1 phải thành chỉ số 3, tức chèn trước điểm cuối
-99 phải được đưa về chỉ số 0 để chèn ở đầu
## 5. Số tham chiếu phải dịch; Big-O

| Chèn vào | Số tham chiếu dịch |
|---|---|
| 0 |6 |
| 2 |4 |
| len là 6 |0 |

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
|Lộ trình rỗng, chèn A vào 0 |["A"] |Đạt |
|Lộ trình đầy ["A", "B", "C", "D"], chèn X vào 2 |["A", "B", "X", "C", "D"] |Đạt |
|["A", "B", "C"], chèn X vào -1 |["A", "B", "X", "C"] |Đạt |
|["A", "B"], chèn X vào 99 |["A", "B", "X"] |Đạt |
