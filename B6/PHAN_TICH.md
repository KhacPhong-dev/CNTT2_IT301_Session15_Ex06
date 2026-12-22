# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

Với `prices = [259, 99, 149, 389, 129, 99, 459, 75, 199]`:

| Lượt | min_index | List sau lượt |
|---|---|---|
| `i = 0` | `7` (giá `75`) | `[75, 99, 149, 389, 129, 99, 459, 259, 199]` |
| `i = 1` | `1` (giá `99`) | `[75, 99, 149, 389, 129, 99, 459, 259, 199]` |
| `i = 2` | `5` (giá `99`) | `[75, 99, 99, 389, 129, 149, 459, 259, 199]` |

3 lượt đầu đã đưa đúng 3 giá nhỏ nhất về các vị trí `0, 1, 2` nên `prices[:3]` trả ra `[75, 99, 99]` đúng, nhưng các lệnh hoán đổi sửa trực tiếp trên chính list `prices` truyền vào làm thứ tự đăng bán trên trang shop bị đảo lộn.

## 2. Lỗi đổi list gốc

Dòng làm list gốc bị đổi là `prices[i], prices[min_index] = prices[min_index], prices[i]`. Để không đổi list gốc mà vẫn giữ đúng giải thuật, tạo bản sao `a = prices[:]` rồi tìm `min_index` và đổi chỗ trên `a`.

## 3. Lỗi với k âm

Với `k = -2`, `range(-2)` rỗng nên vòng `for` chạy 0 lượt; sau đó `prices[:-2]` cắt từ đầu list đến phần tử kế cuối thứ hai (bỏ 2 phần tử cuối) nên trả về 7 món đầu `[75, 99, 99, 389, 129, 149, 459]` thay vì `[]`. Với `k = 0`, vòng `for` cũng chạy 0 lượt nhưng `prices[:0]` lấy từ chỉ số `0` đến trước `0` nên tình cờ ra đúng `[]`.

## 4. Lỗi khi k lớn hơn số món

Với list 4 món (chỉ số hợp lệ `0..3`) và `k = 10`, các lượt `i = 0, 1, 2, 3` vẫn truy cập chỉ số hợp lệ. Tới lượt thứ 5 (`i = 4`), `min_index = 4`, vòng trong `range(5, 4)` không chạy và dòng `prices[i], prices[min_index] = prices[min_index], prices[i]` truy cập `prices[4]` vượt quá độ dài list nên báo `IndexError`.

## 5. Số phép so sánh của k lượt

Với `0 < k < n`, lượt `0` so `n - 1` lần, lượt `1` so `n - 2` lần, ..., lượt `k - 1` so `n - k` lần. Tổng số phép so sánh là:
`(n - 1) + (n - 2) + ... + (n - k) = k * n - k * (k + 1) / 2`.

Khi `n = 2000`, `k = 5`:
- Chạy 5 lượt: `1999 + 1998 + 1997 + 1996 + 1995 = 9.985` phép so sánh.
- Xếp cả list bằng Selection sort: `2000 * 1999 / 2 = 1.999.000` phép so sánh.

Chạy 5 lượt tốn ít hơn khoảng `200` lần so với xếp cả list.

## 6. Khi nào chạy k lượt

Nên chạy `k` lượt khi chỉ cần lấy `k` giá nhỏ nhất với `k` rất nhỏ so với `n` (`k << n`) và không cần xếp phần còn lại, vì chỉ tốn `O(n * k)` phép so sánh. Ngược lại, khi `k` lớn gần bằng `n` hoặc cần truy vấn nhiều mức `k` khác nhau trên cùng danh sách thì nên xếp cả list (bằng thuật toán `O(n log n)`).

Hai cách (chạy `k` lượt Selection sort và xếp cả list bằng Selection sort rồi cắt) tốn số phép so sánh như nhau khi `k >= n - 1` (đều chạy đủ `n - 1` lượt với `n(n - 1) / 2` phép so sánh) hoặc khi `n <= 1` (đều tốn `0` phép so sánh).

## 7. Bộ nhớ phụ

Sau khi sửa, hàm chép `a = prices[:]` dài `n` phần tử nên bộ nhớ phụ là `O(n)` (trường hợp `k <= 0` hoặc list rỗng thoát sớm tốn `O(1)`).

Muốn giữ list gốc mà không chép cả `n` phần tử, có thể chỉ giữ một list kết quả tối đa `k` phần tử luôn xếp tăng dần: duyệt `prices` một lần, gặp giá nhỏ hơn phần tử cuối của list kết quả thì chèn vào đúng chỗ và bỏ phần tử thừa. Hoặc quét `prices` `k` lượt kèm một `set` lưu các chỉ số đã chọn để bỏ qua ở lượt sau; cả hai cách chỉ tốn bộ nhớ phụ `O(k)`.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `cheapest_k([], 3)` | `[]` | `[]` |
| `k = 0`: `cheapest_k([259, 99, 149], 0)` | `[]` | `[]` |
| `k` âm: `cheapest_k([259, 99, 149], -2)` | `[]` | `[]` |
| `k` lớn hơn số món: `cheapest_k([120, 80, 95, 60], 10)` | `[60, 80, 95, 120]` | `[60, 80, 95, 120]` |
| Giá trùng nhau: `cheapest_k([150, 99, 75, 99, 75], 3)` | `[75, 75, 99]` (list gốc giữ nguyên) | `[75, 75, 99]` (list gốc giữ nguyên) |
