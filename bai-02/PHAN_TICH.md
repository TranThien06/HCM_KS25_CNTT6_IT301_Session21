# Phân tích lỗi: ghép hai phòng vừa đúng ngân sách

## 1. Chạy tay mã hiện tại (ngân sách 1040)

Dữ liệu đầu vào: `prices = [450, 520, 610, 700, 780, 890, 950]`, `budget = 1040`.
Khởi tạo: `lo = 0`, `hi = 6`, `steps = 0`.

| Vòng | lo | hi | Tổng | steps | Quyết định |
|---|---|---|---|---|---|
| 1 | 0 (450) | 6 (950) | 1400 | 1 | `1400 > 1040` → giảm `hi` xuống `5` |
| 2 | 0 (450) | 5 (890) | 1340 | 2 | `1340 > 1040` → giảm `hi` xuống `4` |
| 3 | 0 (450) | 4 (780) | 1230 | 3 | `1230 > 1040` → giảm `hi` xuống `3` |
| 4 | 0 (450) | 3 (700) | 1150 | 4 | `1150 > 1040` → giảm `hi` xuống `2` |
| 5 | 0 (450) | 2 (610) | 1060 | 5 | `1060 > 1040` → giảm `hi` xuống `1` |
| 6 | 0 (450) | 1 (520) | 970 | 6 | `970 < 1040` → tăng `lo` lên `1` |
| 7 | 1 (520) | 1 (520) | 1040 | 6 | `1040 == 1040` → trả `((1, 1), 6)` (không chạy `steps += 1`) |

Vòng đáng lẽ không được chạy: **Vòng 7** (`lo = 1`, `hi = 1`), vì lúc này hai con trỏ đã gặp nhau (`lo == hi`), không còn hai phòng khác nhau để ghép. Hàm phải dừng ngay ở điều kiện lặp và trả `(None, 6)`.

## 2. Lỗi ghép một phòng với chính nó

- **Dòng gây lỗi:** dòng 7 trong `ghep_phong.py`: `while lo <= hi:` (đúng phải là `while lo < hi:`).
- **Trái với bước của giải thuật:** **B2** (*"hai con trỏ đã gặp nhau thì báo không có"*). Dùng dấu `<=` khiến vòng lặp vẫn chạy thêm khi `lo == hi`, dẫn đến tính `prices[lo] + prices[hi]` là cộng giá một phòng với chính nó (ví dụ `520 + 520 = 1040` ở phòng 1, hoặc `700 + 700 = 1400` khi chỉ còn phòng 0).
- **Vì sao ngân sách 1310 không lộ lỗi này:** với ngân sách `1310`, hai con trỏ gặp đúng cặp `(2, 3)` (`610 + 700 = 1310`) khi vẫn còn `lo < hi` (`2 < 3`) và lệnh `return` thoát sớm, nên hàm không bao giờ đi tới trạng thái `lo == hi`.

## 3. Lỗi thiếu bước ở lần tìm thấy

- **Dòng gây lỗi:** dòng 11 (`steps += 1`) bị đặt **sau** khối `if total == budget: return (lo, hi), steps` (dòng 9–10).
- **Trái với bước của giải thuật:** **B3** (*"tính tổng hai giá, tăng số bước; bằng ngân sách thì trả cặp vị trí"*). Khi `total == budget`, hàm `return` ngay nên bỏ qua `steps += 1`; lần tính tổng tìm thấy cặp hợp lệ không được đếm (ví dụ ngân sách `1400` báo `0 bước` thay vì `1 bước`, ngân sách `1310` báo `5 bước` thay vì `6 bước`).

## 4. Vì sao trường hợp không có cặp lại thừa một bước

Cùng một lỗi `while lo <= hi:` (dòng 7) khiến vòng lặp chạy thêm đúng **1 vòng cuối** khi `lo == hi`.

Ở trường hợp không có cặp (như ngân sách `2000` hoặc `800` với list 7 phòng):
- Sau 6 bước hợp lệ, hai con trỏ đã gặp nhau (`lo == hi`), đáng lẽ phải dừng với `steps = 6`.
- Do điều kiện `lo <= hi`, vòng 7 vẫn chạy, tính `prices[lo] + prices[lo]`, không bằng `budget` nên **không** `return`, đi xuống `steps += 1` làm `steps` tăng từ `6` lên `7`, rồi mới dịch con trỏ khiến `lo > hi` và thoát.

## 5. Chạy tay sau khi sửa (ngân sách 1310)

Dữ liệu đầu vào: `prices = [450, 520, 610, 700, 780, 890, 950]`, `budget = 1310`.
Khởi tạo: `lo = 0`, `hi = 6`, `steps = 0`.

| Vòng | lo | hi | Tổng | steps | Quyết định |
|---|---|---|---|---|---|
| 1 | 0 (450) | 6 (950) | 1400 | 1 | `1400 > 1310` → giảm `hi` xuống `5` |
| 2 | 0 (450) | 5 (890) | 1340 | 2 | `1340 > 1310` → giảm `hi` xuống `4` |
| 3 | 0 (450) | 4 (780) | 1230 | 3 | `1230 < 1310` → tăng `lo` lên `1` |
| 4 | 1 (520) | 4 (780) | 1300 | 4 | `1300 < 1310` → tăng `lo` lên `2` |
| 5 | 2 (610) | 4 (780) | 1390 | 5 | `1390 > 1310` → giảm `hi` xuống `3` |
| 6 | 2 (610) | 3 (700) | 1310 | 6 | `1310 == 1310` → trả `((2, 3), 6)` |

Kết quả: `Ngân sách 1310: phòng 2 và 3 (610 + 700), 6 bước`.

## 6. Số bước nhiều nhất với 5.000 phòng

- **Hàm hai con trỏ (`find_rooms`):** tối đa `n - 1 = 5.000 - 1 = 4.999` bước (vì mỗi bước dịch `lo` hoặc `hi` loại bỏ đúng 1 phần tử).
- **Hàm vét cạn (kiểm tra mọi cặp `(i, j)` với `i < j`):** tối đa `n × (n - 1) / 2 = 5.000 × 4.999 / 2 = 12.497.500` cặp.

## 7. Độ phức tạp, điều kiện đã xếp

- **Độ phức tạp thời gian:** `O(n)` — khoảng cách `hi - lo` ban đầu là `n - 1`, mỗi vòng lặp giảm đúng `1` với các thao tác `O(1)`.
- **Độ phức tạp bộ nhớ phụ:** `O(1)` — chỉ dùng các biến đơn `lo`, `hi`, `steps`, `total`.
- **Nếu list giá chưa xếp tăng dần:** hàm **không còn đúng**, vì việc loại bỏ `lo` hay `hi` dựa vào giả thiết phần tử tăng dần từ trái sang phải; list chưa xếp có thể khiến hàm bỏ sót cặp hợp lệ.
- **Ví dụ ba phòng chưa xếp:** `prices = [950, 700, 450]`, `budget = 1150`.
  - Cặp đúng tồn tại là `(1, 2)` (`700 + 450 = 1150`).
  - Vòng 1: `lo = 0` (`950`), `hi = 2` (`450`), `total = 1400 > 1150` → `hi = 1`.
  - Vòng 2: `lo = 0` (`950`), `hi = 1` (`700`), `total = 1650 > 1150` → `hi = 0`.
  - Dừng vì `lo == hi == 0`, trả `(None, 2)` — kết quả sai.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `prices = []`, `budget = 1400` | `(None, 0)` | `(None, 0)` |
| Một phòng: `prices = [700]`, `budget = 1400` | `(None, 0)` | `(None, 0)` |
| Hai phòng cùng giá: `prices = [700, 700]`, `budget = 1400` | `((0, 1), 1)` | `((0, 1), 1)` |
| Ngân sách bằng hai lần một giá (chỉ 1 phòng 520): `prices = [450, 520, 610, 700, 780, 890, 950]`, `budget = 1040` | `(None, 6)` | `(None, 6)` |
| Ngân sách nhỏ hơn mọi tổng: `prices = [450, 520, 610, 700, 780, 890, 950]`, `budget = 800` | `(None, 6)` | `(None, 6)` |
