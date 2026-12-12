# Phân tích lỗi `mau_tin.py`

## 1. Hàm `matches`

Mã cũ: `matches("{", "]")` trả **`True`** (sai). Hàm chỉ hỏi "ký tự đầu có phải dấu mở, ký tự sau có phải dấu đóng không", không hỏi hai dấu có cùng loại không. Vì vậy `Mã {ma_giam] giảm 10%` lọt qua.

Viết lại:

```python
def matches(open_ch, close_ch):
    return (open_ch, close_ch) in (("(", ")"), ("[", "]"), ("{", "}"))
```

## 2. Chạy tay `is_balanced("Đơn (dự kiến {ngay}")` với mã cũ

| Dấu gặp | Thao tác | Ngăn xếp sau đó (đáy → đỉnh) |
|---|---|---|
| `(` | push | `['(']` |
| `{` | push | `['(', '{']` |
| `}` | pop `{`, khớp | `['(']` |

Hết chuỗi, ngăn xếp còn `['(']` nhưng hàm vẫn trả **`True`**, vì cuối hàm là `return True` mà không kiểm tra ngăn xếp.

## 3. Chạy tay `is_balanced("Hoàn tiền) cho đơn {ma_don}")` với mã cũ

Dấu ngoặc đầu tiên là `)`, lúc này ngăn xếp đang rỗng `[]`. Dòng `top = stack.pop()` gây `IndexError: pop from empty list`. Lỗi không được bắt nên cả lô dừng, các mẫu phía sau không được kiểm.

Sửa: kiểm tra ngăn xếp trước khi `pop`.

```python
if not stack:
    return False
```

## 4. Ba kiểu sai và dòng xử lý

| Kiểu sai | Dòng trong hàm đã sửa |
|---|---|
| Đóng thừa | `if not stack: return False` |
| Lệch cặp | `if not matches(stack.pop(), ch): return False` |
| Mở thừa | `return not stack` |

## 5. Độ phức tạp

Với mẫu dài n ký tự:

- `push`: nhiều nhất **n** lần (chuỗi toàn dấu mở).
- `pop`: nhiều nhất **⌊n/2⌋** lần, vì mỗi lần `pop` cần một lần `push` trước đó.
- Tổng `push` + `pop` không quá n, vì mỗi ký tự gây tối đa một thao tác.
- Thời gian: **O(n)**.
- Bộ nhớ phụ: **O(n)** (ngăn xếp chứa cả n dấu mở trong trường hợp xấu nhất).

## 6. Năm bộ dữ liệu thử

| Trường hợp | Đầu vào | Kết quả mong đợi | Lý do |
|---|---|---|---|
| Chuỗi rỗng | `""` | `True` | Không có ngoặc |
| Đan chéo | `"([)]"` | `False` | Lệch cặp: gặp `)` khi đỉnh là `[` |
| Đóng trước mở | `")("` | `False` | Đóng thừa ngay ký tự đầu |
| Lồng ba tầng | `"{[()]}"` | `True` | Đúng cặp, đúng thứ tự |
| Chỉ có dấu mở | `"([{"` | `False` | Mở thừa |

## 7. Vì sao không thể chỉ đếm số dấu mở và đóng

Mẫu `Hoàn tiền) cho (đơn` có một dấu mở và một dấu đóng nên cách đếm báo hợp lệ, nhưng thực tế sai vì dấu đóng đứng trước dấu mở. Kể cả đếm riêng từng loại, `([)]` vẫn lọt. Phép đếm không giữ được **thứ tự**, còn ngăn xếp thì giữ được.
