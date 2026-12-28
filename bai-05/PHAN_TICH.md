# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay find_route(routes, "TD-11"), giới hạn 5 vòng

Với `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` (chỉ số `0..5`) trên mã hiện tại:

| Vòng | `lo` | `hi` | `mid` | `routes[mid]` | Quyết định | Độ dài đoạn (`hi - lo + 1`) sau vòng |
|---|---|---|---|---|---|---|
| 1 | `0` | `5` | `2` | `"Q1-07"` | `"Q1-07" < "TD-11"` → `lo = mid = 2` | `5 - 2 + 1 = 4` *(từ 6 → 4)* |
| 2 | `2` | `5` | `3` | `"Q3-02"` | `"Q3-02" < "TD-11"` → `lo = mid = 3` | `5 - 3 + 1 = 3` *(từ 4 → 3)* |
| 3 | `3` | `5` | `4` | `"TD-05"` | `"TD-05" < "TD-11"` → `lo = mid = 4` | `5 - 4 + 1 = 2` *(từ 3 → 2)* |
| 4 | `4` | `5` | `4` | `"TD-05"` | `"TD-05" < "TD-11"` → `lo = mid = 4` *(không đổi!)* | **`2`** *(đứng yên!)* |
| 5 | `4` | `5` | `4` | `"TD-05"` | `"TD-05" < "TD-11"` → `lo = mid = 4` *(lặp vô hạn!)* | **`2`** *(đứng yên!)* |

## 2. Câu hỏi soát lỗi trả lời "không"

- **Câu hỏi soát lỗi (Câu hỏi 3, Lesson 03):** *"Đoạn tìm kiếm `[lo..hi]` có ngắn đi ít nhất một phần tử sau mỗi vòng chưa tìm thấy không?"* → trả lời **"Không"**.
- **Bắt đầu từ vòng nào:** từ **vòng 4**, khi đoạn còn 2 phần tử (`lo = 4, hi = 5`), vì chia lấy phần nguyên làm tròn xuống nên `mid = (4 + 5) // 2 = 4 == lo`.
- **Dòng lệnh gây ra:** dòng 10 (`lo = mid`) không loại bỏ `mid`, nên `lo` vẫn bằng `4`, độ dài đoạn giữ nguyên là `2` mãi mãi.

## 3. Lỗi thứ hai (tra AA-00)

Giả sử **chỉ sửa** dòng 10 thành `lo = mid + 1` và **giữ nguyên** dòng 12 (`hi = mid`), chạy tay `find_route(routes, "AA-00")`:

| Vòng | `lo` | `hi` | `mid` | `routes[mid]` | Quyết định | Độ dài đoạn sau vòng |
|---|---|---|---|---|---|---|
| 1 | `0` | `5` | `2` | `"Q1-07"` | `"Q1-07" > "AA-00"` → `hi = mid = 2` | `3` |
| 2 | `0` | `2` | `1` | `"Q1-01"` | `"Q1-01" > "AA-00"` → `hi = mid = 1` | `2` |
| 3 | `0` | `1` | `0` | `"BT-02"` | `"BT-02" > "AA-00"` → `hi = mid = 0` | `1` |
| 4 | `0` | `0` | `0` | `"BT-02"` | `"BT-02" > "AA-00"` → `hi = mid = 0` *(không đổi!)* | **`1`** *(đứng yên!)* |
| 5 | `0` | `0` | `0` | `"BT-02"` | `"BT-02" > "AA-00"` → `hi = mid = 0` *(lặp vô hạn!)* | **`1`** *(đứng yên!)* |

- **Kết luận:** Hàm **vẫn không dừng** (lặp vô hạn từ vòng 4 khi `lo == hi == mid == 0`).
- **Dòng lỗi thứ hai:** dòng 12 (`hi = mid`), phải sửa thành `hi = mid - 1` để loại bỏ phần tử `mid` đã kiểm tra.

## 4. Vì sao Q1-07, BT-02, Q1-01 không bị treo

Dù mã chứa cả hai lỗi `lo = mid` và `hi = mid`, ba tuyến này vẫn thoát bằng `return mid` **trước khi** chạm trạng thái kẹt:
- **`"Q1-07"` (vị trí `2`):** ngay vòng 1, `mid = (0 + 5) // 2 = 2`, `routes[2] == "Q1-07"` → trả về `2` ngay lập tức, không chạy vào `elif`/`else`.
- **`"Q1-01"` (vị trí `1`):** vòng 1 đi trái (`hi = 2`), vòng 2 tính `mid = (0 + 2) // 2 = 1`, khớp `"Q1-01"` → trả về `1` trước khi đoạn bị thu về 1 phần tử.
- **`"BT-02"` (vị trí `0`):** vòng 1 `hi = 2`, vòng 2 `hi = 1`, vòng 3 `mid = (0 + 1) // 2 = 0`, khớp `"BT-02"` → trả về `0` ngay khi chạm `mid = 0` (chưa chạy vào nhánh `else: hi = mid` ở trạng thái `lo = hi = 0`).

## 5. Vì sao hàm sau khi sửa luôn dừng

Sau khi sửa thành `lo = mid + 1` và `hi = mid - 1`, ở mọi vòng mà `lo <= hi` và chưa tìm thấy `route`, ta luôn có `lo <= mid <= hi`:
- **Nhánh `routes[mid] < route`:** `lo` mới là `mid + 1 >= lo + 1`, còn `hi` giữ nguyên → độ dài đoạn mới `hi - (mid + 1) + 1 <= hi - (lo + 1) + 1 = (hi - lo + 1) - 1`, tức **giảm ít nhất 1 phần tử** (thực tế giảm ít nhất một nửa).
- **Nhánh `routes[mid] > route`:** `hi` mới là `mid - 1 <= hi - 1`, còn `lo` giữ nguyên → độ dài đoạn mới `(mid - 1) - lo + 1 <= (hi - 1) - lo + 1 = (hi - lo + 1) - 1`, tức cũng **giảm ít nhất 1 phần tử**.

Vì độ dài đoạn `hi - lo + 1` là số nguyên hữu hạn và **giảm nghiêm ngặt** sau mỗi vòng lặp, nếu không tìm thấy `route` thì chắc chắn đến lúc độ dài đạt `<= 0` (tức `lo > hi`), điều kiện `while lo <= hi` thành `False` và hàm luôn dừng.

## 6. Số vòng nhiều nhất với 500 tuyến

Với list có $n = 500$ tuyến, sau mỗi vòng chưa tìm thấy, loại bỏ `mid` và một nửa đoạn nên số phần tử còn lại tối đa là $\lfloor \text{độ dài} / 2 \rfloor$:

$$500 \xrightarrow{1} 250 \xrightarrow{2} 125 \xrightarrow{3} 62 \xrightarrow{4} 31 \xrightarrow{5} 15 \xrightarrow{6} 7 \xrightarrow{7} 3 \xrightarrow{8} 1 \xrightarrow{9} 0$$

Hàm cần nhiều nhất **9 vòng** (bằng $\lfloor \log_2 500 \rfloor + 1 = 8 + 1 = 9$, vì $2^8 = 256 < 500 < 512 = 2^9$).

## 7. Độ phức tạp

Gọi $n = \text{len}(routes)$ là số mã tuyến:
- **Thời gian:** **$O(\log n)$** trong trường hợp trung bình và xấu nhất (mỗi vòng giảm kích thước đoạn đi ít nhất một nửa); trường hợp tốt nhất (nằm ngay giữa) là **$O(1)$**.
- **Bộ nhớ phụ:** **$O(1)$** (chỉ dùng ba biến số nguyên `lo`, `hi`, `mid`, không tạo list con và không dùng đệ quy).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| **List rỗng:** `find_route([], "Q1-01")` | `None` (0 vòng lặp) | Đạt (`None`) |
| **Một tuyến (nhỏ hơn, lớn hơn):** `find_route(["Q1-01"], "AA-00")` và `find_route(["Q1-01"], "ZZ-99")` | `None` và `None` | Đạt (`None`, `None`) |
| **Hai tuyến (tìm từng tuyến):** `find_route(["Q1-01", "Q1-07"], "Q1-01")` và `"Q1-07"` | `0` và `1` (không treo ở phần tử thứ 2) | Đạt (`0`, `1`) |
| **Tuyến đầu:** `find_route(ROUTES, "BT-02")` | `0` | Đạt (`0`) |
| **Tuyến cuối:** `find_route(ROUTES, "TD-11")` | `5` (không treo) | Đạt (`5`) |
| **Mã không có:** `find_route(ROUTES, "Q2-04")` và `find_route(ROUTES, "AA-00")` | `None` và `None` (không treo) | Đạt (`None`, `None`) |
