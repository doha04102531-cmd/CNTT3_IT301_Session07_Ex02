# Phân tích lỗi: danh sách phát Zing MP3

## 1. Danh sách sau từng lệnh add_last (mã hiện tại)

| Sau lệnh | Các node từ head | tail đang trỏ tới |
|---|---|---|
| `add_last("ZM001")` | `ZM001 -> None` | `ZM001` |
| `add_last("ZM002")` | `ZM001 -> ZM002 -> None` | `ZM001` |
| `add_last("ZM003")` | `ZM001 -> ZM003 -> None` | `ZM001` |

## 2. Vì sao ZM002 biến mất?

Ở lệnh `add_last("ZM002")`, `self.tail` không được cập nhật sang `ZM002` mà vẫn trỏ tới `ZM001`. Khi gọi `add_last("ZM003")`, lệnh `self.tail.next = node` gán `ZM001.next` thành `ZM003`, ghi đè liên kết tới `ZM002`. Node `ZM002` không còn được node nào trỏ tới nên biến mất khỏi danh sách phát khi duyệt từ `head`.

## 3. Dòng lệnh cần thêm trong add_last, và thêm ở nhánh nào

Thêm dòng lệnh sau vào nhánh `else:` (ngay sau `self.tail.next = node`):

```python
self.tail = node
```

## 4. head và tail của morning sau add_first("ZM010")

- `head`: trỏ tới node `ZM010`.
- `tail`: vẫn là `None` (vì `add_first` chưa cập nhật `self.tail` khi danh sách rỗng).

## 5. Vì sao self.tail.next = node báo AttributeError?

Sau `morning.add_first("ZM010")`, `morning.head` đã là `ZM010` nhưng `morning.tail` vẫn là `None`. Khi gọi `morning.add_last("ZM011")`, nhánh `if self.head is None:` sai nên chạy vào `else:` và thực hiện `self.tail.next = node` trên `None` (`NoneType`), gây ra `AttributeError: 'NoneType' object has no attribute 'next'`.

## 6. add_first cần làm thêm gì khi danh sách đang rỗng?

Khi danh sách đang rỗng (`self.head is None` trước khi thêm), node mới vừa là đầu danh sách vừa là cuối danh sách nên cần gán thêm:

```python
self.tail = node
```

## 7. Vì sao số bài là 3? Phương thức nào quên tăng size?

Người nghe đã thêm tổng cộng 4 bài (`ZM001`, `ZM002`, `ZM003` bằng `add_last` và `ZM000` bằng `add_first`), nhưng kết quả chỉ ra `3`. Phương thức **`add_first`** đã quên tăng `self.size += 1`.

## 8. Sau khi sửa, hai thao tác còn là O(1) không? Vì sao?

Có, cả `add_first` và `add_last` vẫn chạy trong thời gian $O(1)$. Cả hai chỉ tạo một node mới và gán trực tiếp các con trỏ (`head`, `tail`, `.next`) cùng biến `size`, không cần duyệt qua các node khác trong danh sách.