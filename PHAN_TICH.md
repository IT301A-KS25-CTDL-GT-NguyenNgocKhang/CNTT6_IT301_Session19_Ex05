# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay `find_route(routes, "TD-11")`, giới hạn 5 vòng

Với `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` (`lo = 0`, `hi = 5`):

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn |
| ----- | -- | -- | --- | ----------- | ------------- | ---------------- |
| 1 | 0 | 5 | 2 | `"Q1-07"` | `"Q1-07" < "TD-11"` -> `lo = 2` | 6 |
| 2 | 2 | 5 | 3 | `"Q3-02"` | `"Q3-02" < "TD-11"` -> `lo = 3` | 4 |
| 3 | 3 | 5 | 4 | `"TD-05"` | `"TD-05" < "TD-11"` -> `lo = 4` | 3 |
| 4 | 4 | 5 | 4 | `"TD-05"` | `"TD-05" < "TD-11"` -> `lo = 4` | 2 (đứng yên) |
| 5 | 4 | 5 | 4 | `"TD-05"` | `"TD-05" < "TD-11"` -> `lo = 4` | 2 (lặp vô hạn) |

## 2. Câu hỏi soát lỗi trả lời "không"

- **Câu hỏi soát lỗi:** Câu hỏi 3 ("Đoạn có **ngắn đi ít nhất một phần tử** sau mỗi vòng không?") trả lời **"không"** kể từ **vòng 4** (khi `lo = 4, hi = 5`, `mid = 4`, độ dài đoạn giữ nguyên là 2).
- **Dòng lệnh gây ra:** `lo = mid` (thay vì `lo = mid + 1`).

## 3. Lỗi thứ hai (tra `"AA-00"`)

Nếu chỉ sửa `lo = mid + 1` và giữ nguyên `hi = mid`, chạy tay `find_route(routes, "AA-00")`:

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn |
| ----- | -- | -- | --- | ----------- | ------------- | ---------------- |
| 1 | 0 | 5 | 2 | `"Q1-07"` | `"Q1-07" > "AA-00"` -> `hi = 2` | 6 |
| 2 | 0 | 2 | 1 | `"Q1-01"` | `"Q1-01" > "AA-00"` -> `hi = 1` | 3 |
| 3 | 0 | 1 | 0 | `"BT-02"` | `"BT-02" > "AA-00"` -> `hi = 0` | 2 |
| 4 | 0 | 0 | 0 | `"BT-02"` | `"BT-02" > "AA-00"` -> `hi = 0` | 1 (đứng yên) |
| 5 | 0 | 0 | 0 | `"BT-02"` | `"BT-02" > "AA-00"` -> `hi = 0` | 1 (lặp vô hạn) |

- **Kết luận:** Hàm **không dừng**.
- **Dòng lỗi thứ hai:** `hi = mid` (khi đoạn còn 1 phần tử `lo = hi = 0`, `mid = 0`, gán `hi = mid` giữ nguyên đoạn `[0, 0]`).

## 4. Vì sao `Q1-07`, `BT-02`, `Q1-01` không bị treo

- `Q1-07` ở vị trí `2`: ngay vòng 1 (`lo = 0, hi = 5`), `mid = 2` khớp luôn và `return 2`.
- `BT-02` ở vị trí `0`: vòng 1 `mid = 2` -> `hi = 2`; vòng 2 `mid = 1` -> `hi = 1`; vòng 3 `mid = 0` khớp và `return 0` trước khi rơi vào trạng thái `lo == hi == 0` với phần tử không khớp.
- `Q1-01` ở vị trí `1`: vòng 1 `mid = 2` -> `hi = 2`; vòng 2 `mid = 1` khớp và `return 1`.
Cả ba đều tìm thấy phần tử trước khi đoạn bị kẹt ở độ dài 2 (với `lo = mid`) hoặc độ dài 1 (với `hi = mid`).

## 5. Vì sao hàm sau khi sửa luôn dừng

Sau khi sửa thành `lo = mid + 1` và `hi = mid - 1`:
- Gọi độ dài đoạn hiện tại là $L = hi - lo + 1 \ge 1$. Vì $lo \le mid \le hi$:
  - Nếu rẽ phải (`lo = mid + 1`): đoạn mới có độ dài $hi - (mid + 1) + 1 = hi - mid \le hi - lo = L - 1$.
  - Nếu rẽ trái (`hi = mid - 1`): đoạn mới có độ dài $(mid - 1) - lo + 1 = mid - lo \le hi - lo = L - 1$.
- Như vậy, sau mỗi vòng chưa tìm thấy, độ dài đoạn giảm ít nhất 1 phần tử. Vì độ dài ban đầu hữu hạn ($n$) và vòng lặp dừng khi $lo > hi$ (độ dài $\le 0$), hàm chắc chắn luôn dừng.

## 6. Số vòng nhiều nhất với 500 tuyến

- Với $n = 500$, mỗi vòng giảm ít nhất một nửa số phần tử còn lại.
- Ta có $2^8 = 256 < 500 < 512 = 2^9$, nên $\lfloor \log_2(500) \rfloor + 1 = 8 + 1 = 9$ vòng.
- Vậy hàm cần **nhiều nhất 9 vòng**.

## 7. Độ phức tạp

- **Thời gian:** $O(\log n)$ (mỗi bước chia đôi không gian tìm kiếm).
- **Bộ nhớ phụ:** $O(1)$ (chỉ dùng các biến `lo`, `hi`, `mid`).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
| --------- | -------------------- | ---------------------- |
| `routes = []`, `route = "Q1-07"` (list rỗng) | `None` | `None` |
| `routes = ["Q1-07"]`, `route = "AA-00"` (1 tuyến, nhỏ hơn) | `None` | `None` |
| `routes = ["Q1-07"]`, `route = "TD-11"` (1 tuyến, lớn hơn) | `None` | `None` |
| `routes = ["BT-02", "TD-11"]`, tìm `"BT-02"` và `"TD-11"` (2 tuyến) | `0` và `1` | `0` và `1` |
| `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]`, `route = "BT-02"` (tuyến đầu) | `0` | `0` |
| `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]`, `route = "TD-11"` (tuyến cuối) | `5` | `5` |
| `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]`, `route = "Q2-04"` (không có) | `None` | `None` |
