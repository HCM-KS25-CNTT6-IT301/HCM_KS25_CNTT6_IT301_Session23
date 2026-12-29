# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---:|---:|---|---:|---|
| 0 | 900 | `[900]` | -200 | Không |
| 1 | 350 | `[900, 350]` | 350 | Có, trả `(1, 1)` |

Mã thêm khoản hiện tại vào `seen` trước khi tra nên tự ghép đơn với chính nó. Sai B4/B5: phải tra các khoản trước đó rồi mới ghi khoản hiện tại. Các khoản 1500 và 1600 tìm thấy phần bù ở vị trí sau, nên tình cờ không ghép chính nó.

## 2. Vì sao một vòng lặp mà vẫn O(n²)

`need in seen` khi `seen` là list phải quét tuyến tính. Với 60.000 khoản không khớp, số phép so sánh tối đa xấp xỉ `0 + 1 + ... + 59.999 = 1.799.970.000`, nên tổng thời gian là `O(n²)` dù chỉ có một vòng `for`.

## 3. Ghi gì vào từ điển

Lưu `seen[số_tiền] = vị_trí` để trả đúng vị trí sổ cần đánh dấu, không chỉ biết số tiền đã xuất hiện. Tra trước, ghi sau để không dùng cùng một đơn hai lần.

## 4. Chạy tay sau khi sửa (khoản chuyển 700)

| j | Số tiền | need | seen trước khi tra | Kết quả |
|---:|---:|---:|---|---|
| 0 | 900 | -200 | `{}` | Không; lưu `900: 0` |
| 1 | 350 | 350 | `{900: 0}` | Không; lưu `350: 1` |
| 2 | 1250 | -550 | `{900: 0, 350: 1}` | Không; lưu `1250: 2` |
| 3 | 600 | 100 | `{900: 0, 350: 1, 1250: 2}` | Không; lưu `600: 3` |
| 4 | 350 | 350 | `{900: 0, 350: 1, 1250: 2, 600: 3}` | Có; trả `((1, 4), 5)` |

Tại `j = 4`, `seen[350] == 1`. Với `[350, 350, 350]` và chuyển 700, hàm dừng ở `j = 1`, trả `((0, 1), 2)`.

## 5. Độ phức tạp, so với hai con trỏ

Từ điển cho thời gian trung bình `O(n)` và bộ nhớ phụ `O(n)`. Không dùng hai con trỏ vì sổ chưa xếp và cần giữ nguyên vị trí gốc; xếp lại vừa mất vị trí, vừa tốn thời gian.

## 6. Bộ dữ liệu thử

“Kết quả chạy” là giá trị `find_two_deposits` sau sửa.

| Dữ liệu, khoản chuyển | Kết quả mong đợi | Kết quả chạy |
|---|---|---|
| `[]`, 1500 | `(None, 0)` | `(None, 0)` |
| `[900]`, 1800 | `(None, 1)` | `(None, 1)` |
| `[350, 350]`, 700 | `((0, 1), 2)` | `((0, 1), 2)` |
| `[900, 350]`, 1800 (gấp đôi khoản duy nhất 900) | `(None, 2)` | `(None, 2)` |
| `[900, 350, 1250, 600, 350, 800]`, 1800 (không có cặp) | `(None, 6)` | `(None, 6)` |
