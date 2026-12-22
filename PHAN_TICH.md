# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

Chạy mã hiện tại trên [75, 99, 99, 129, 149]:

| k | Cặp | Kết quả so sánh |
|---|---|---|
| 0 | (75, 99) | 75 >= 99 Sai, count = 0 |
| 1 | (99, 99) | 99 >= 99 Đúng, count = 1 |
| 2 | (99, 129) | 99 >= 129 Sai, count = 1 |
| 3 | (129, 149) | 129 >= 149 Sai, count = 1 |
| 4 | (149, prices[5]) | Lỗi IndexError: list index out of range |

Lỗi xảy ra ở k = 4 (chỉ số cuối của list).

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa phạm vi vòng lặp thành range(len(prices) - 1), list [75, 99, 99, 129, 149] đếm được 1 cặp lệch (tại cặp 99 và 99) và nhận gợi ý Gần xếp xong: Insertion sort.
Dòng gây lỗi là dòng 5: if prices[k] >= prices[k + 1]: (phải dùng > vì giá bằng nhau là đúng thứ tự).

## 3. Lỗi với list một phần tử

Với [120]: bad = 0 và len(prices) - 1 = 0.
choose_algorithm trả Xếp ngược: đảo list vì kiểm tra if bad == len(prices) - 1 trước if bad == 0, nên 0 == 0 đúng ngay nhánh đầu.
Cách sửa không thêm trường hợp riêng: đưa nhánh if bad == 0 lên kiểm tra đầu tiên trước if bad == len(prices) - 1.

## 4. Danh sách lỗi và dữ liệu làm lộ

Có 3 lỗi tất cả:

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| Vòng lặp chạy tới len(prices) gây IndexError khi truy cập k + 1 | 4 | [1] |
| Dùng >= thay vì > nên đếm nhầm hai phần tử bằng nhau | 5 | [1, 1] |
| Kiểm tra bad == len(prices) - 1 trước bad == 0 | 13 | [1] |

## 5. List xếp ngược

List xếp ngược (giảm dần chặt) gồm n phần tử có n - 1 cặp lệch.
Chỉ cần đảo list vì đảo tốn n/2 lần đổi chỗ và 0 phép so sánh (O(n)), trong khi Bubble sort tốn n(n - 1)/2 phép so sánh (O(n^2)).
Với n = 1.000, Bubble sort tốn 1000 x 999 / 2 = 499.500 phép so sánh (còn đảo list chỉ đổi chỗ 500 lần).

## 6. Chi phí đo trước

count_out_of_order tốn đúng n - 1 phép so sánh (O(n)).
Trên list gần xếp xong, Insertion sort cũng tốn cỡ O(n) phép so sánh nên việc đo trước chỉ thêm chi phí tuyến tính nhỏ, rất đáng vì tránh được xếp lại vô ích khi đã xếp hoặc chạy chậm khi dữ liệu xáo trộn, xếp ngược.

## 7. Một cặp lệch mà vẫn tốn nhiều

Ví dụ với n = 6: [2, 3, 4, 5, 6, 1] (phần tử nhỏ nhất đứng cuối, chỉ có đúng 1 cặp lệch là 6 và 1).
Insertion sort tốn tổng cộng 9 phép so sánh: 4 phần tử 3, 4, 5, 6 mỗi phần tử tốn 1 phép (4 phép), riêng phần tử 1 ở cuối phải so và dịch qua cả 5 phần tử đứng trước (5 phép).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| [] | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp (Đúng) |
| [120] | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp (Đúng) |
| [20, 20] | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp (Đúng) |
| [20, 10] | 1, Xếp ngược: đảo list | 1, Xếp ngược: đảo list (Đúng) |
| [75, 99, 99, 129, 149] | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp (Đúng) |
| [259, 99, 389, 149, 459, 129] | 3, Xáo trộn: sorted() | 3, Xáo trộn: sorted() (Đúng) |
