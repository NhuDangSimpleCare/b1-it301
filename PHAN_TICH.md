# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

- Với danh sách `today` có `len(orders) = 4`, điều kiện `while i < len(orders) - 1` trở thành `while i < 3`.
- Biến `i` chỉ chạy qua các giá trị: `0`, `1`, `2`.
- Đơn không bao giờ được xét là đơn cuối cùng ở vị trí `i = 3`: `{"code": "DH1004", "status": "Đang giao"}`.

## 2. Bảng chạy tay lần tra DH0903

Danh sách `week` có `len(orders) = 3` (điều kiện `i < 2`). Chạy tay với mã lỗi ban đầu khi tìm `"DH0903"`:

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 0 | 1 | `{"code": "DH0901", "status": "Đã giao"}` | Không phải `"Đã hủy"`, tăng `checked = 1`, khác `"DH0903"`, tăng `i = 1`. |
| 2 | 1 | 1 | `{"code": "DH0902", "status": "Đã hủy"}` | Trạng thái là `"Đã hủy"`, gặp `continue` nên bỏ qua `checked += 1` và `i += 1`; cuối lượt `i` vẫn là `1`. |
| 3 | 1 | 1 | `{"code": "DH0902", "status": "Đã hủy"}` | `i` vẫn là `1 < 2`, tiếp tục gặp `continue`, lặp lại giống hệt lượt 2. |

Từ lượt **2** trở đi, giá trị của `i` không còn thay đổi (luôn giữ nguyên `i = 1`).

Vì sao vòng lặp không dừng: Điều kiện dừng là `i >= len(orders) - 1` (`i >= 2`), nhưng khi gặp đơn `"Đã hủy"` tại `i = 1`, câu lệnh `continue` nhảy ngay lên đầu vòng lặp `while`, bỏ qua câu lệnh `i += 1`. Do `i` luôn bằng `1 < 2`, điều kiện vòng lặp mãi đúng và chương trình chạy vô hạn.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

- Dòng lệnh làm vòng lặp bỏ qua `i += 1` là lệnh `continue` (dòng 11) nằm trong nhánh `if orders[i]["status"] == "Đã hủy":`.
- Viết lại phần thân vòng lặp sao cho ở mọi lượt `i` và `checked` đều tăng (đồng thời sửa điều kiện thành `i < len(orders)` và giá trị trả về khi không thấy là `None`):

```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
return None, checked
```

## 4. Đơn đã hủy có được cộng vào checked không

- Trong mã hiện tại, đơn đã hủy **không** được cộng vào `checked`, vì câu lệnh `continue` nằm ở dòng 11, đứng **trước** câu lệnh `checked += 1` ở dòng 12.
- Theo quy ước nghiệp vụ ("mỗi đơn được đọc tính là 1, kể cả đơn bị bỏ qua"), phải tăng `checked += 1` trước khi kiểm tra trạng thái đơn.

## 5. Tra mã DH0902 phải trả về gì

- Tra mã `DH0902` trên danh sách `week` phải trả về `(None, 3)`.
- Không được trả về vị trí `1` vì theo quy tắc nghiệp vụ, đơn có trạng thái `"Đã hủy"` coi như không tồn tại; hàm phải bỏ qua đơn này, tiếp tục duyệt đến hết danh sách (xét cả 3 đơn) rồi trả về `(None, 3)`.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Với danh sách có `n` đơn (`n >= 1`):
- **Trường hợp tốt nhất**: xét `1` đơn (đơn cần tìm nằm ngay ở vị trí đầu tiên `i = 0` và không có trạng thái `"Đã hủy"`).
- **Trường hợp xấu nhất**: xét `n` đơn. Xảy ra khi một trong các tình huống sau xảy ra:
  1. Đơn cần tìm (không bị hủy) nằm ở vị trí cuối cùng (`i = n - 1`).
  2. Mã đơn cần tìm không có trong danh sách.
  3. Đơn có mã cần tìm nằm trong danh sách nhưng có trạng thái `"Đã hủy"`, nên hàm vẫn phải duyệt hết toàn bộ `n` đơn.
- (Nếu danh sách rỗng `n = 0`, số đơn đã xét là `0`.)

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `find_order(today, "DH1004")` | `(3, 4)` | `(3, 4)` |
| Mã không có | `find_order(today, "DH9999")` | `(None, 4)` | `(None, 4)` |
| Danh sách rỗng | `find_order([], "DH1001")` | `(None, 0)` | `(None, 0)` |
