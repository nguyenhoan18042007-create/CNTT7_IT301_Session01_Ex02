# Phân tích lỗi: đếm số bước trong báo cáo doanh thu

## 1. Các dòng lệnh của total_revenue và số lần chạy

Gọi n là số đơn. Theo đề, không tính dòng `for` và các lệnh cập nhật `steps`.

| Dòng lệnh | Số lần chạy với n đơn |
|---|---:|
| `total = 0` | 1 |
| `total += order["amount"]` | n |
| `return total, steps` | 1 |

Tổng: **f(n) = n + 2**. Với danh sách rỗng vẫn có 2 bước.

Mã cũ khởi tạo `steps = 0`, rồi chỉ tăng một lần ngoài vòng lặp. Vì vậy nó ghi 1 ở mọi n; có thể xem lần tăng cuối là đếm `return`, nhưng còn thiếu khởi tạo `total` và n phép cộng.

## 2. Vị trí đúng của steps += 1

Lệnh đặt ngoài vòng lặp chỉ chạy một lần, dù n là 10 hay 1.000. Khởi tạo `steps = 1` để ghi nhận `total = 0`; đặt một lần tăng trong vòng lặp, ngay sau phép cộng doanh thu; tăng thêm một lần trước `return`.

## 3. Số bước của count_big_orders

Gọi k là số đơn có `amount >= threshold`, với 0 <= k <= n.

| Dòng lệnh | Số lần chạy |
|---|---:|
| `count = 0` | 1 |
| `if order["amount"] >= threshold` | n |
| `count += 1` | k |
| `return count, steps` | 1 |

**f(n, k) = n + k + 2**. Dòng `if` phải được đếm ở mọi lượt, kể cả khi sai; lệnh tăng `count` chỉ được đếm khi đúng. Mã cũ bỏ sót n lần kiểm tra điều kiện.

Với 5 đơn mẫu, k = 3 nên f(5, 3) = 10; tổng doanh thu là 2.519.000 đồng và cần 7 bước.

## 4. Số bước nhỏ nhất và lớn nhất với 1.000 đơn

| Trường hợp | Khi nào | Số bước |
|---|---|---:|
| Nhỏ nhất | k = 0, mọi đơn nhỏ hơn ngưỡng | 1.002 |
| Lớn nhất | k = 1.000, mọi đơn bằng hoặc lớn hơn ngưỡng | 2.002 |

## 5. Dòng điều kiện sai

Đơn đúng 500.000 đồng cũng là đơn lớn vì yêu cầu là “từ 500.000 đồng trở lên”. Mã cũ dùng `>` nên bỏ sót đơn ở biên. Sửa thành `>= threshold`.

## 6. Rút gọn Big-O

- `O(n + 2)` rút gọn thành **O(n)**.
- Trường hợp xấu nhất của hàm đếm là `2n + 2`, cũng rút gọn thành **O(n)**.

Big-O mô tả tốc độ tăng khi n lớn, bỏ hệ số hằng và số hạng bậc thấp. Hai hàm có số bước cụ thể khác nhau nhưng đều tăng tuyến tính theo số đơn. Cả hai chỉ dùng số lượng biến cố định nên bộ nhớ phụ O(1).

## 7. Số bước khi tăng từ 1.000 lên 10.000 đơn

`total_revenue` tăng từ 1.002 lên 10.002 bước. Tỉ lệ là 10.002 / 1.002 ≈ **9,982 lần**, tức khoảng 10 lần. Đây là tỉ lệ số bước theo quy ước, không phải lời khẳng định thời gian thực tế luôn tăng đúng tỉ lệ đó.
