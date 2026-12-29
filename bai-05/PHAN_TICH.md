# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

Dữ liệu đầu vào: `amounts = [900, 350, 1250, 600, 350, 800]`, `transfer = 700`.
Khởi tạo: `seen = []`, `steps = 0`.

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | `[900]` | `700 - 900 = -200` | Không |
| 1 | 350 | `[900, 350]` | `700 - 350 = 350` | Có (tại vị trí `1`) → trả `((1, 1), 2)` |

*(Lưu ý: do mã cũ gọi `seen.append(amounts[j])` trước khi tra, nên ở `j = 1` phần tử `350` vừa thêm tự khớp với chính nó.)*

## 2. Lỗi ghép một đơn với chính nó

- **Dòng gây lỗi:** dòng 8 (`seen.append(amounts[j])`) nằm **trước** bước tính `need` (dòng 9) và kiểm tra `if need in seen:` (dòng 10).
- **Trái với bước của giải thuật:** **B4 và B5** (*B4 tra `need` trong `seen` trước; B5 chưa có mới ghi khoản đang xét vào `seen`*). Ghi trước khi tra làm phần tử hiện tại đã có mặt trong `seen`, nên khi `transfer == 2 * amounts[j]`, đơn đó bị ghép với chính nó (ví dụ `1800` trả đơn `0` và `0`; `700` trả đơn `1` và `1`).
- **Vì sao khoản 1500 và 1600 không lộ lỗi:**
  - Với `transfer = 1500`: `1500 / 2 = 750` không có trong sổ.
  - Với `transfer = 1600`: `1600 / 2 = 800` nằm ở cuối sổ (`j = 5`), nhưng hàm đã tìm ra cặp `(1, 2)` (`350 + 1250 = 1600`) và `return` ngay ở `j = 2` trước khi xét đến `j = 5`.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

- Với sổ `n = 60.000` đơn không có cặp khớp, `seen` là một `list`. Do `append` chạy trước khi tra, ở vòng lặp thứ `j` (`0 ≤ j ≤ 59.999`), `seen` có `j + 1` phần tử nên `need in seen` phải dò tuần tự toàn bộ `j + 1` phần tử.
- Tổng số phép so trong các lần `need in seen`:
  `1 + 2 + ... + 60.000 = 60.000 × 60.001 / 2 = 1.800.030.000` phép so (xấp xỉ **1,8 tỷ** phép so; ngay cả khi tra trước ghi sau trên `list` thì vẫn là `n(n - 1)/2 = 1.799.970.000` ≈ **1,8 tỷ** phép so).
- Tuy mã nguồn chỉ có **một** vòng `for` tường minh, nhưng bên trong vòng lặp, thao tác `need in seen` trên `list` (và `seen.index(need)` khi tìm thấy) đều là tìm kiếm tuyến tính `O(n)`. Vì vậy tổng độ phức tạp là `O(n) × O(n) = O(n²)`.

## 4. Ghi gì vào từ điển

Phải ghi `seen[amounts[j]] = j` (ánh xạ **số tiền → vị trí gốc trong sổ**) vì:
- Key là **số tiền** để có thể tra nhanh `need in seen` với chi phí trung bình `O(1)`.
- Value là **vị trí `j`** để khi tìm thấy `need`, hàm trả về đúng cặp chỉ số gốc `(seen[need], j)` giúp kế toán đánh dấu đúng hai đơn đã thu. Nếu chỉ lưu số tiền (ví dụ dùng `set`), sẽ biết là có cặp nhưng không biết vị trí của đơn trước đó.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

Dữ liệu đầu vào: `amounts = [900, 350, 1250, 600, 350, 800]`, `transfer = 700`.
Khởi tạo: `seen = {}`, `steps = 0`.

| j | amounts[j] | steps | need | seen lúc tra | Kết quả |
|---|---|---|---|---|---|
| 0 | 900 | 1 | -200 | `{}` | Chưa có → ghi `seen[900] = 0` |
| 1 | 350 | 2 | 350 | `{900: 0}` | Chưa có → ghi `seen[350] = 1` |
| 2 | 1250 | 3 | -550 | `{900: 0, 350: 1}` | Chưa có → ghi `seen[1250] = 2` |
| 3 | 600 | 4 | 100 | `{900: 0, 350: 1, 1250: 2}` | Chưa có → ghi `seen[600] = 3` |
| 4 | 350 | 5 | 350 | `{900: 0, 350: 1, 1250: 2, 600: 3}` | Có `seen[350] = 1` → trả `((1, 4), 5)` |

Hàm dừng ở **`j = 4`** và trả về **`((1, 4), 5)`** (dòng đối soát: `Chuyển khoản 700: đơn 1 và 4 (350 + 350), xét 5 khoản`).

## 6. Sổ có nhiều đơn cùng số tiền

- Với sổ có hai đơn cùng `350` ở vị trí `1` và `4`: khi `j = 4`, `seen[350]` đang là **`1`**.
- Nếu sổ có **ba** đơn cùng `350` (giả sử ở các vị trí `p1 < p2 < p3`) với khoản chuyển `700`: hàm sẽ trả về cặp **hai đơn đầu tiên `(p1, p2)`** và dừng ngay khi xét tới `p2`, vì khi đó `350` đã được ghi trong `seen` với giá trị `p1` (chưa bao giờ duyệt tới `p3`).

## 7. Độ phức tạp, so với hai con trỏ

- **Độ phức tạp thời gian (trung bình):** `O(n)` — duyệt qua tối đa `n` đơn, mỗi bước thực hiện tính `need`, tra `need in seen`, lấy `seen[need]` hoặc ghi `seen[amounts[j]] = j` trên từ điển đều trung bình `O(1)`.
- **Độ phức tạp bộ nhớ phụ:** `O(n)` — từ điển `seen` lưu tối đa `n` mục trong trường hợp không có cặp khớp.
- **Vì sao ở đây không xếp sổ rồi dùng hai con trỏ:**
  1. Sắp xếp `amounts` sẽ làm **xáo trộn vị trí gốc** trong sổ đặt cọc, trong khi kế toán cần đúng chỉ số gốc để đánh dấu hai đơn đã thu.
  2. Sắp xếp tốn `O(n log n)`, chậm hơn `O(n)` của cách dùng bảng băm (kể cả khi tạo bản sao kèm chỉ số gốc `(số tiền, vị trí)` thì vẫn tốn `O(n log n)` thời gian và `O(n)` bộ nhớ phụ).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Sổ rỗng: `amounts = []`, `transfer = 1500` | `(None, 0)` | `(None, 0)` |
| Một đơn: `amounts = [900]`, `transfer = 1800` | `(None, 1)` | `(None, 1)` |
| Hai đơn cùng số tiền: `amounts = [350, 350]`, `transfer = 700` | `((0, 1), 2)` | `((0, 1), 2)` |
| Khoản chuyển bằng hai lần một đơn duy nhất: `amounts = [900, 350, 1250, 600, 350, 800]`, `transfer = 1800` | `(None, 6)` | `(None, 6)` |
| Không có cặp: `amounts = [900, 350, 1250, 600, 350, 800]`, `transfer = 5000` | `(None, 6)` | `(None, 6)` |
