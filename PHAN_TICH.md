# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần `enqueue` của mã cũ

Mỗi nút có liên kết `next`; `head` là đầu hàng (đơn được lấy ra trước), còn `tail` là cuối hàng (nơi thêm đơn mới).

Trong mã cũ, nhánh thêm vào hàng không rỗng chỉ gán `tail.next = node` mà quên cập nhật `tail = node`:

| Sau thao tác | `head` | `tail` | Chuỗi đi từ `head` |
|---|---|---|---|
| `enqueue("TK101")` | TK101 | TK101 | TK101 → None |
| `enqueue("TK102")` | TK101 | TK101 | TK101 → TK102 → None |
| `enqueue("TK103")` | TK101 | TK101 | TK101 → TK103 → None |

Sau lần thêm thứ hai, `tail` vẫn là TK101. Lần thêm thứ ba vì thế ghi đè `TK101.next` từ TK102 thành TK103. Nút TK102 không còn đường đi từ `head`, nên bị mất khỏi hàng; `tail` cũng không còn trỏ đến nút cuối thật sự.

## 2. Sửa `enqueue`; lỗi của `peek`

Sau khi nối nút mới vào cuối, phải cập nhật `tail` để nó luôn trỏ đến nút vừa thêm:

```python
else:
    self.tail.next = node
    self.tail = node
```

Khi đó ba lần thêm tạo chuỗi `TK101 → TK102 → TK103 → None`, `head` trỏ TK101 và `tail` trỏ TK103. Nhưng `peek()` cũ lại trả `self.tail.value`, tức TK103. Đơn kế tiếp cần đóng gói nằm ở đầu hàng, vì vậy `peek()` phải trả `self.head.value` (TK101 trong ví dụ).

## 3. Hàng rỗng rồi thêm hai đơn

Với `enqueue` đã sửa, sau ba lần lấy TK101, TK102, TK103 thì hàng trở nên rỗng. `dequeue()` phải đưa cả `head` và `tail` về `None`. Sau đó TK104 được đặt làm cả đầu lẫn cuối hàng; TK105 nối sau TK104 và trở thành cuối hàng.

| Bước | `head` | `tail` | Chuỗi nút |
|---|---|---|---|
| Trước khi lấy TK103 (sau khi đã lấy TK101, TK102) | TK103 | TK103 | TK103 → None |
| Lấy TK103 xong | None | None | rỗng |
| Thêm TK104 | TK104 | TK104 | TK104 → None |
| Thêm TK105 | TK104 | TK105 | TK104 → TK105 → None |

## 4. Sửa `dequeue`; ý nghĩa của `tail is None`

Sau khi chuyển `head` sang nút kế tiếp, nếu `head is None` thì nút vừa lấy là nút cuối cùng. Khi ấy phải gán `tail = None` để hai đầu cùng biểu diễn hàng rỗng:

```python
self.head = self.head.next
if self.head is None:
    self.tail = None
```

`enqueue` dựa vào `tail is None` để nhận biết hàng rỗng và gán nút mới cho cả `head` lẫn `tail`. Nếu quên xóa `tail` khi lấy hết, lần thêm kế tiếp sẽ đi vào nhánh hàng không rỗng, nối nút sau một nút cũ đã bị lấy ra và không đặt lại `head`; đơn mới không thể lấy đúng được.

## 5. Độ phức tạp

| Thao tác | Big-O | Lý do |
|---|---|---|
| `enqueue` | O(1) | Nối trực tiếp sau `tail`, không duyệt chuỗi. |
| `dequeue` | O(1) | Đọc `head` rồi chuyển sang nút kế tiếp. |
| `peek` | O(1) | Đọc trực tiếp giá trị ở `head`. |
| `size` | O(1) | Đọc bộ đếm `_size`. |

Nếu không lưu `tail`, muốn thêm vào cuối phải đi từ `head` qua từng nút để tìm nút cuối, nên `enqueue` mất O(n) với n là số đơn trong hàng (riêng hàng rỗng vẫn O(1)).

## 6. Các bộ dữ liệu kiểm tra

| Bộ dữ liệu | Kết quả mong đợi sau khi sửa |
|---|---|
| Hàng có một đơn: thêm A, kiểm tra `peek`/`size`, lấy A | `peek()` là A, `size()` là 1; `dequeue()` trả A; sau đó hàng rỗng, `size()` là 0 và `tail is None`. |
| Lấy hết rồi thêm lại: thêm A, lấy A, thêm X rồi Y | Lần lượt lấy được A, X, Y; sau khi lấy A, `head is None` và `tail is None`; khi thêm lại, `head` là X và `tail` là Y. |
| Gọi `peek` khi hàng rỗng | Phát sinh `IndexError("hàng đợi rỗng")`. |
| Thêm xen kẽ lấy: thêm A, thêm B, lấy, thêm C, lấy, lấy | Lần lượt lấy A, B, C; cuối cùng `size()` là 0 và cả `head`, `tail` đều là `None`. |

`tail is None` được kiểm tra sau khi lấy hết vì giá trị trả về của `dequeue()` chỉ xác nhận đơn vừa lấy đúng. Nó không chứng minh trạng thái cấu trúc bên trong đã đúng: `head` có thể đã là `None` trong khi `tail` vẫn trỏ đến nút cũ. Bất biến `head` và `tail` cùng `None` khi hàng rỗng cần được kiểm tra riêng để bảo đảm lần `enqueue` tiếp theo hoạt động chính xác.
