# Phân tích và thiết kế: sổ tài xế

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `is_valid_code` | `code: str` (đã chuẩn hóa) | `True` nếu bắt đầu bằng `"TX"` theo sau là 4 hoặc 5 chữ số ASCII | `False` với chuỗi rỗng, `"TX"`, `"TX123"`, `"TX123456"`, `"TX12A4"`, `"AB1234"` |
| `register` | `code: str`, `name: str` | `"Đã đăng ký <MÃ>: <tên>"` (trạng thái mặc định `"Nghỉ"`) | Bẫy 1: chuẩn hóa mã trước khi lưu/in (`" tx1002 "` → `"TX1002"`). Bẫy 2: `"Mã đã tồn tại: <MÃ>"` (giữ tên cũ). Bẫy 3: `"Mã không hợp lệ: <MÃ>"` |
| `set_status` | `code: str`, `status: str` | `"<MÃ>: <trạng thái>"` | Bẫy 1: chuẩn hóa mã trước khi tra. Bẫy 4: đặt `"Sẵn sàng"` liên tiếp không tăng đếm lại; đổi từ `"Sẵn sàng"` sang trạng thái khác giảm đếm; lệnh sai không đổi đếm. Trạng thái sai: `"Trạng thái không hợp lệ: <status>"` (kiểm tra trước). Không có mã: `"Không có tài xế <MÃ>"` |
| `lookup` | `code: str` | `"<MÃ> \| <tên> \| <trạng thái>"` | Bẫy 1: chuẩn hóa mã trước khi tra (`"tx1002"` → `"TX1002"`). Không có mã: `"Không có tài xế <MÃ>"` |
| `count_available` | Không có | `int` — số tài xế đang `"Sẵn sàng"` | Bẫy 4 & 5: luôn trả về đúng giá trị bộ đếm trong O(1), không duyệt bảng |

## 2. Chạy tay set_status của kịch bản

Ban đầu sau khi đăng ký `TX1001` và `TX1002`: cả hai ở trạng thái `"Nghỉ"`, bộ đếm `= 0`.

| Lệnh | Trạng thái TX1001 | Trạng thái TX1002 | Bộ đếm |
|---|---|---|---|
| `set_status("TX1001", "Sẵn sàng")` | Sẵn sàng | Nghỉ | 1 |
| `set_status("tx1002", "Sẵn sàng")` | Sẵn sàng | Sẵn sàng | 2 |
| `set_status("TX1002", "Đang chở khách")` | Sẵn sàng | Đang chở khách | 1 |
| `set_status("TX1001", "Sẵn sàng")` | Sẵn sàng | Đang chở khách | 1 |
| `set_status("TX9999", "Nghỉ")` | Sẵn sàng | Đang chở khách | 1 |
| `set_status("TX1001", "Bay")` | Sẵn sàng | Đang chở khách | 1 |

## 3. Giá trị lưu trong HashTable

Mỗi khóa là mã tài xế đã chuẩn hóa (ví dụ `"TX1001"`), giá trị lưu trong `HashTable` là một **list gồm 2 phần tử**: `[name, status]`, ví dụ `["Nguyễn Văn An", "Nghỉ"]`.

Vì `list` trong Python là kiểu khả biến (mutable), khi `set_status` gọi `record = self._table.get(norm)`, ta có thể sửa trực tiếp `record[1] = status` tại chỗ mà không cần gọi lại `self._table.put(...)`.

Minh họa một ô (bucket) trong `HashTable` (dung lượng mặc định 8) sau khi đăng ký `TX1001` và `TX1002`:

```text
bucket[i]: [ ["TX1001", ["Nguyễn Văn An", "Nghỉ"]] ]
bucket[j]: [ ["TX1002", ["Trần Thị Bình", "Nghỉ"]] ]
```

(Nếu `TX1001` và `TX1002` cùng chỉ số băm, cả hai cặp `[key, [name, status]]` nằm chung trong danh sách liên kết/list của ô đó.)

## 4. Vì sao count_available là O(1)

`DriverRegistry` duy trì một thuộc tính bộ đếm `self._available_count` (khởi tạo `0`), chỉ cập nhật tăng/giảm `1` trong `set_status` khi trạng thái thực sự chuyển từ/sang `"Sẵn sàng"`. Nhờ vậy `count_available()` chỉ cần `return self._available_count`, tốn O(1).

Nếu không có bộ đếm mà phải duyệt toàn bộ bảng `HashTable` (giả sử có $N = 100.000$ tài xế), mỗi lần gọi `count_available()` cần ít nhất $100.000$ phép so sánh trạng thái. Với $100.000$ lần gọi liên tiếp (như trong bài kiểm tra Bẫy 5), tổng số phép so sánh sẽ là:

$$100.000 \times 100.000 = 10^{10} \text{ phép so sánh}$$

Trong Python, $10^{10}$ phép so sánh mất hàng trăm giây, chắc chắn vượt quá giới hạn 3 giây.

## 5. Kiểm tra mã đã tồn tại

Trong `register`, ta chuẩn hóa mã bằng `norm = normalize(code)`, kiểm tra hợp lệ bằng `is_valid_code(norm)`, rồi gọi `self._table.get(norm)`. Nếu kết quả khác `None` thì từ chối với `"Mã đã tồn tại: " + norm`.

Nhờ `HashTable` tự mở rộng khi hệ số tải vượt `0.75`, độ dài trung bình mỗi bucket là $O(1)$, nên `self._table.get(norm)` có chi phí trung bình **O(1)**.

Phải chuẩn hóa **trước** khi kiểm tra vì `" tx1001 "`, `"Tx1001"` và `"TX1001"` đại diện cho cùng một mã tài xế. Nếu không chuẩn hóa trước, hàm băm `_index` sẽ băm ra các vị trí khác nhau và so sánh chuỗi khác nhau, dẫn đến cho phép đăng ký trùng cùng một tài xế.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `register(" tx1002 ", "Trần Thị Bình")` | `"Đã đăng ký TX1002: Trần Thị Bình"` | `"Đã đăng ký TX1002: Trần Thị Bình"` |
| `register("TX1001", "Lê Văn Cường")` (đã có `TX1001`) | `"Mã đã tồn tại: TX1001"` | `"Mã đã tồn tại: TX1001"` |
| `register("TX12a4", "Phạm Dũng")` | `"Mã không hợp lệ: TX12A4"` | `"Mã không hợp lệ: TX12A4"` |
| `set_status("TX1001", "Sẵn sàng")` (2 lần liên tiếp) | `"TX1001: Sẵn sàng"`, `count_available() == 1` | `"TX1001: Sẵn sàng"`, `count_available() == 1` |
| `set_status("TX1001", "Bay")` | `"Trạng thái không hợp lệ: Bay"`, bộ đếm giữ nguyên | `"Trạng thái không hợp lệ: Bay"`, bộ đếm giữ nguyên |
| `100.000` `register` + `50.000` `set_status` + `100.000` `count_available` | Xong trong $\le 3$ giây, `count_available() == 50000` | Xong trong `1.23` giây (`pytest -q`: 6 passed) |

## 7. Độ phức tạp

Gọi $N$ là số tài xế đã đăng ký trong sổ (độ dài mã $L \le 7$ là hằng số).

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `is_valid_code` | $O(1)$ — kiểm tra độ dài và tối đa 7 ký tự | $O(1)$ |
| `register` | $O(1)$ trung bình (amortized) — `get` và `put` trên `HashTable` có resize khi load factor $> 0.75$ | $O(1)$ mỗi lần gọi ($O(N)$ tổng cho bảng) |
| `set_status` | $O(1)$ trung bình — `get` trên `HashTable` và sửa `record[1]` tại chỗ | $O(1)$ |
| `lookup` | $O(1)$ trung bình — `get` trên `HashTable` | $O(1)$ |
| `count_available` | $O(1)$ — trả về trực tiếp `self._available_count` | $O(1)$ |
