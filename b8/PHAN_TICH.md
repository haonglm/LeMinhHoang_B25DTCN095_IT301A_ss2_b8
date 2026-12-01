# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên: `(n_orders + size - 1) // size` (khi `n_orders > 0` và `size > 0`; nếu `n_orders <= 0` thì kết quả là `0`).

## 2. start của trang 1 và công thức đúng
- Với `page = 1` và `size = 3`, code cũ tính `start = 1 * 3 = 3`, bị lệch sang trang 2 nên mất 3 đơn mới nhất.
- Đơn mới nhất nằm ở chỉ số `0` trong `newest_first`.
- Công thức đúng phải dùng `page - 1`: `start = (page - 1) * size` (với trang 1 thì `(1 - 1) * 3 = 0`).

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
- Khi truyền `page = 0`, `start = 0 * 3 = 0` và lát cắt `newest_first[0:3]` vẫn hợp lệ nên trả về 3 đơn mới nhất dù số trang bắt đầu từ `1`.
- Trước khi lấy đơn cần kiểm tra `page < 1` hoặc `page > total_pages(len(orders), size)` (cùng `size <= 0`) để trả về `[]`.

## 4. Bộ nhớ phụ của orders[::-1]
- Với khách có `50.000` đơn, `orders[::-1]` tạo một list mới gồm `50.000` phần tử đảo ngược toàn bộ danh sách.
- Bộ nhớ phụ của `get_page` hiện tại là `O(n)` (vì tạo bản sao `newest_first` độ dài `n`, ngoài list kết quả tối đa `size`).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2
- Với danh sách `orders` độ dài `n` xếp từ cũ đến mới: đơn mới nhất nằm ở index `n - 1`. Trang `page` bỏ qua `(page - 1) * size` đơn mới nhất, nên đơn mới nhất của trang `page` nằm ở index `n - 1 - (page - 1) * size` (rồi duyệt lùi `idx -= 1` tối đa `size` phần tử).
- Chạy tay với `7` đơn (`index 0..6`, đơn mới nhất cuối mảng là `DH8007`), `size = 3`, `page = 2`: `start_newest_idx = 7 - 1 - (2 - 1) * 3 = 3` (`DH8004`), sau đó duyệt lùi qua index `2` (`DH8003`) và index `1` (`DH8002`).

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |