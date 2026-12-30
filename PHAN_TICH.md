# Phân tích và thiết kế: gợi ý combo dùng hết voucher

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `find_combo_brute` | `prices: list[int]`, `voucher: int` | Tuple `(i, j)` đầu tiên với `i < j`, `prices[i] > 0`, `prices[j] > 0`, tổng bằng `voucher`; không có trả `None` | Không tự ghép với chính nó (Bẫy 1); bỏ qua giá `<= 0` (Bẫy 2); rỗng/1 phần tử trả `None` (Bẫy 3) |
| `find_combo_hash` | `prices: list[int]`, `voucher: int` | Tuple `(i, j)` với `i < j` tìm được khi duyệt 1 lượt; không có trả `None` | Cùng kết luận có/không với bản vét cạn (Bẫy 4); chạy nhanh `O(n)` cho `100.000` dịch vụ (Bẫy 5) |
| `suggest` | `services: list[tuple[str, int]]`, `voucher: int` | `"Voucher <v>: <tên i> + <tên j> (<giá i> + <giá j>)"` | Không tìm thấy hoặc `services` rỗng → `"Voucher <v>: chưa có combo phù hợp"` |
| `suggest_all` | `services: list[tuple[str, int]]`, `vouchers: list[int]` | List dòng gợi ý + dòng cuối `"Có combo: <a>/<b> voucher"` | Không có voucher → `["Có combo: 0/0 voucher"]` (Bẫy 3); `100.000` dịch vụ × `30` voucher `< 2s` (Bẫy 5) |

## 2. Quy trình bốn bước

1. **Lời giải vét cạn (`find_combo_brute`):** Duyệt mọi cặp `(i, j)` với `i < j`, bỏ qua giá `<= 0`, kiểm `prices[i] + prices[j] == voucher`. Độ phức tạp `O(n²)`.
2. **Phần việc lặp thừa:** Với mỗi `j`, bản vét cạn quét lại từ `0` đến `j - 1` chỉ để trả lời một câu hỏi duy nhất: *"phần bù `voucher - prices[j]` đã từng xuất hiện trước `j` chưa?"*.
3. **Kỹ thuật được chọn (Bảng băm duyệt một lượt):** Dùng `dict` `seen` ánh xạ `giá -> vị trí đầu tiên` để tra phần bù trong `O(1)` trung bình. **Lý do không chọn hai con trỏ:** danh sách dịch vụ bắt buộc giữ nguyên thứ tự hiển thị của khách sạn (không được xếp lại), và nếu xếp lại thì phải lưu thêm chỉ số gốc, tốn `O(n log n)` — chậm hơn bảng băm `O(n)`.
4. **Cách đối chiếu:** Chạy kiểm thử tự động so sánh `(brute is None) == (hash is None)` trên 400 bộ ngẫu nhiên và kiểm tra mọi cặp `(i, j)` trả về đều thoả `0 <= i < j < n`, `prices[i] > 0`, `prices[j] > 0`, tổng bằng `voucher`.

## 3. Giải thuật find_combo_hash và lưu đồ

- **B1:** Khởi tạo từ điển rỗng `seen = {}`.
- **B2:** Duyệt từng `(j, price)` trong `enumerate(prices)`:
  - Nếu `price <= 0`: bỏ qua (`continue`).
  - Tính phần bù `need = voucher - price`.
  - **Tra trước:** nếu `need in seen`, trả ngay `(seen[need], j)`.
  - **Ghi sau:** nếu `price not in seen`, gán `seen[price] = j` (giữ vị trí đầu tiên nếu nhiều dịch vụ cùng giá).
- **B3:** Hết vòng lặp không thấy cặp → trả `None`.

```mermaid
flowchart TD
    S["Bắt đầu find_combo_hash"] --> D["seen = {}"]
    D --> L{"Còn (j, price)?"}
    L -- "Không" --> N["Trả None"]
    L -- "Có" --> P{"price <= 0?"}
    P -- "Có" --> L
    P -- "Không" --> K["need = voucher - price"]
    K --> F{"need in seen?"}
    F -- "Có" --> R["Trả (seen[need], j)"]
    F -- "Không" --> A["Nếu price chưa có trong seen: seen[price] = j"]
    A --> L
```

## 4. Chạy tay voucher 730 và 500

Dữ liệu: `prices = [150, 320, 480, 0, 250, 600, 410, 250]`.

**Voucher 730:**

| j | Giá | need | seen trước khi tra | Kết quả |
|---|---|---|---|---|
| 0 | 150 | 580 | `{}` | Ghi `150: 0` |
| 1 | 320 | 410 | `{150: 0}` | Ghi `320: 1` |
| 2 | 480 | 250 | `{150: 0, 320: 1}` | Ghi `480: 2` |
| 3 | 0 | — | `{150: 0, 320: 1, 480: 2}` | Bỏ qua (`<= 0`) |
| 4 | 250 | 480 | `{150: 0, 320: 1, 480: 2}` | **Tìm thấy `480` tại 2 → trả `(2, 4)`** |

**Voucher 500:**

| j | Giá | need | seen trước khi tra | Kết quả |
|---|---|---|---|---|
| 0 | 150 | 350 | `{}` | Ghi `150: 0` |
| 1 | 320 | 180 | `{150: 0}` | Ghi `320: 1` |
| 2 | 480 | 20 | `{150: 0, 320: 1}` | Ghi `480: 2` |
| 3 | 0 | — | `{150: 0, 320: 1, 480: 2}` | Bỏ qua (`<= 0`) |
| 4 | 250 | 250 | `{150: 0, 320: 1, 480: 2}` | Không tự ghép; ghi `250: 4` |
| 5 | 600 | -100 | `{150: 0, 320: 1, 480: 2, 250: 4}` | Ghi `600: 5` |
| 6 | 410 | 90 | `{150: 0, 320: 1, 480: 2, 250: 4, 600: 5}` | Ghi `410: 6` |
| 7 | 250 | 250 | `{150: 0, 320: 1, 480: 2, 250: 4, 600: 5, 410: 6}` | **Tìm thấy `250` tại 4 → trả `(4, 7)`** |

## 5. Bộ dữ liệu thử

| Đầu vào | Mong đợi | find_combo_brute | find_combo_hash |
|---|---|---|---|
| `([150, 320, 480, 0, 250, 600, 410, 250], 730)` | Hợp lệ (tổng 730) | `(1, 6)` (320+410) | `(2, 4)` (480+250) |
| `([480], 960)` (Bẫy 1) | `None` | `None` | `None` |
| `([250, 100, 250, 250], 500)` (Bẫy 1) | `(0, 2)` | `(0, 2)` | `(0, 2)` |
| `([150, 320, 480, 0, 250, 600, 410, 250], 150)` (Bẫy 2) | `None` | `None` | `None` |
| `([-50, 300, 250], 250)` (Bẫy 2) | `None` | `None` | `None` |
| `([], 500)` (Bẫy 3) | `None` | `None` | `None` |
| `100.000` dịch vụ × `30` voucher (Bẫy 5) | `< 2s`, `1/30` | Quá chậm | Đạt (**`0,809s`** trên Python 3.13.12) |

## 6. Độ phức tạp

- **`find_combo_brute`:** thời gian **`O(n²)`**, bộ nhớ phụ **`O(1)`**.
- **`find_combo_hash`:** thời gian **`O(n)`** trung bình, bộ nhớ phụ **`O(n)`**.
- **Ước lượng số cặp vét cạn phải xét với `n = 100.000`:** $\frac{n(n-1)}{2} \approx$ **`5 × 10⁹` cặp** cho **mỗi voucher** (với 30 voucher là **`1,5 × 10¹¹` cặp** — bất khả thi trên thực tế). Trong khi `find_combo_hash` chỉ duyệt đúng `100.000` bước cho mỗi voucher (`3 × 10⁶` bước tổng cộng, xong trong **`0,809 giây`**).
