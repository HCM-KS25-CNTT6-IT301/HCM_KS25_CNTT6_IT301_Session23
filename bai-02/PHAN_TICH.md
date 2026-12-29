# Phân tích lỗi: ghép hai phòng vừa đúng ngân sách

## 1. Chạy tay mã hiện tại (ngân sách 1040)

| Vòng | lo | hi | Tổng | steps sau khi xử lý | Quyết định |
|---:|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 1400 | 1 | Lớn hơn, giảm hi |
| 2 | 0 | 5 | 1340 | 2 | Lớn hơn, giảm hi |
| 3 | 0 | 4 | 1230 | 3 | Lớn hơn, giảm hi |
| 4 | 0 | 3 | 1150 | 4 | Lớn hơn, giảm hi |
| 5 | 0 | 2 | 1060 | 5 | Lớn hơn, giảm hi |
| 6 | 0 | 1 | 970 | 6 | Nhỏ hơn, tăng lo |
| 7 | 1 | 1 | 1040 | 6 | Trả nhầm (1, 1) trước khi tăng steps |

Vòng 7 đáng lẽ không được chạy: hai con trỏ đã gặp nhau, không còn hai phòng khác nhau.

## 2. Lỗi ghép một phòng với chính nó

Điều kiện `while lo <= hi` cho phép `lo == hi`; khi đó `prices[lo]` bị dùng hai lần. Sai bước B2, phải dừng khi hai con trỏ gặp nhau (`lo < hi`). Ngân sách 1310 không lộ lỗi vì tìm thấy cặp ở vị trí khác nhau trước khi hai con trỏ gặp.

## 3. Lỗi thiếu bước ở lần tìm thấy

`return` đang chạy trước `steps += 1`, trái yêu cầu đếm ngay sau mỗi lần tính tổng (B3). Đưa phép tăng lên trước điều kiện trả về để tính cả lần tìm thấy.

## 4. Vì sao trường hợp không có cặp lại thừa một bước

Với ngân sách 2000 hoặc 800, sáu lượt đầu dịch con trỏ cho đến `lo == hi`; điều kiện `<=` cho chạy thêm lượt ghép một phần tử với chính nó. Vì vậy ghi 7 thay vì tối đa 6 bước.

## 5. Chạy tay sau khi sửa (ngân sách 1310)

| Bước | lo | hi | Tổng | Quyết định |
|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 1400 | Lớn hơn, giảm hi |
| 2 | 0 | 5 | 1340 | Lớn hơn, giảm hi |
| 3 | 0 | 4 | 1230 | Nhỏ hơn, tăng lo |
| 4 | 1 | 4 | 1300 | Nhỏ hơn, tăng lo |
| 5 | 2 | 4 | 1390 | Lớn hơn, giảm hi |
| 6 | 2 | 3 | 1310 | Bằng ngân sách, trả `((2, 3), 6)` |

## 6. Số bước nhiều nhất với 5.000 phòng

Tối đa `n - 1 = 4.999` lần tính tổng. Vét cạn có thể xét `n(n - 1)/2 = 12.497.500` cặp.

## 7. Độ phức tạp, điều kiện đã xếp

Thời gian `O(n)`, bộ nhớ phụ `O(1)`. Cần list tăng dần; nếu chưa xếp có thể bỏ sót: `[2, 1, 4]`, ngân sách `5` có cặp `1 + 4`, nhưng thuật toán có thể dịch con trỏ qua cặp đó.

## 8. Bộ dữ liệu thử

“Kết quả chạy” là giá trị `find_rooms` sau sửa.

| Dữ liệu, ngân sách | Kết quả mong đợi | Kết quả chạy |
|---|---|---|
| `[]`, 1400 | `(None, 0)` | `(None, 0)` |
| `[700]`, 1400 | `(None, 0)` | `(None, 0)` |
| `[350, 350]`, 700 | `((0, 1), 1)` | `((0, 1), 1)` |
| `[450, 520, 700]`, 1040 (gấp đôi 520) | `(None, 2)` | `(None, 2)` |
| `[450, 520, 610]`, 800 (nhỏ hơn mọi tổng) | `(None, 2)` | `(None, 2)` |
