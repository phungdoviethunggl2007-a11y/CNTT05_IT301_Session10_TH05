# Phân tích và thiết kế: hàng đợi thanh toán MoMo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem hàng đợi | Không nhập | Hiển thị mã yêu cầu, số điện thoại, số tiền và số yêu cầu đang chờ | Không có yêu cầu đang chờ |
| Gửi yêu cầu | Số điện thoại (str), số tiền (str) | Tạo mã YC00005, thêm yêu cầu vào cuối hàng đợi | Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0 |
| Kiểm tra số tiền | Số tiền (str) | Chấp nhận số tiền từ 1.000 đến 50.000.000 | Số tiền phải là số nguyên từ 1.000 đến 50.000.000 |
| Xử lý yêu cầu | Số lượng cần xử lý (str) | Lấy yêu cầu đầu hàng và hiển thị kết quả xử lý | Số yêu cầu phải là số nguyên dương |
| Xử lý hàng rỗng | Số lượng cần xử lý (str) | Không xử lý được yêu cầu nào | Không có yêu cầu đang chờ |
| Đo hiệu năng | Kích thước hàng đợi (tuple) | Hiển thị thời gian lấy hết phần tử của 3 cách cài đặt | Không có |

## 2. Luồng chương trình

1. Khởi tạo hàng đợi `PaymentQueue` bằng `deque`.
2. Tạo sẵn 4 yêu cầu thanh toán mẫu.
3. Hiển thị menu gồm 5 chức năng.
4. Người dùng nhập lựa chọn:
   - Chọn 1: Hiển thị các yêu cầu đang chờ.
   - Chọn 2: Nhập số điện thoại và số tiền, kiểm tra dữ liệu, tạo mã yêu cầu rồi thêm vào cuối hàng bằng `append()`.
   - Chọn 3: Nhập số lượng cần xử lý, lấy yêu cầu đầu hàng bằng `popleft()`.
   - Chọn 4: Đo thời gian và bộ nhớ của `list`, `LinkedQueue`, `deque`.
   - Chọn 5: Thoát chương trình.
5. Nếu dữ liệu sai, bắt lỗi `ValueError` và hiển thị thông báo.
6. Quay lại menu cho đến khi người dùng chọn thoát.

## 3. Thời gian

| Cách | Lấy một phần tử (Big-O) | Lấy hết n phần tử (Big-O) |
|---|---|---|
| `list.pop(0)` | O(n) | O(n²) |
| `LinkedQueue` | O(1) | O(n) |
| `deque.popleft()` | O(1) | O(n) |
| n | list.pop(0) (ms) | LinkedQueue (ms) | deque (ms) |
|---|---:|---:|---:|
| 20.000 | 30 | 1,8 | 0,7 |
| 40.000 | 125 | 3,6 | 1,4 |
| 80.000 | 510 | 7,2 | 2,8 |

## 4. Bộ nhớ
Ví dụ với `n = 80.000` (số liệu tham khảo):
| Cấu trúc | Bộ nhớ |
|---|---:|
| list | 640.056 byte |
| deque | 663.496 byte |
- Sử dụng `sys.getsizeof()` để đo bộ nhớ của `list` và `deque`.
- `list`: Lưu các phần tử liên tiếp, có thể cấp phát dư bộ nhớ.
- `deque`: Lưu phần tử theo từng khối, thuận tiện khi thêm và xóa ở hai đầu.
- Kết quả đo không tính bộ nhớ của từng số nguyên bên trong.
## 5. Kết luận
- `list.pop(0)` có độ phức tạp O(n) vì phải dịch chuyển các phần tử còn lại.
- `LinkedQueue.dequeue()` và `deque.popleft()` có độ phức tạp O(1).
- Khi lấy hết n phần tử, `list.pop(0)` có độ phức tạp O(n²), còn `LinkedQueue` và `deque` có độ phức tạp O(n).
- `deque` có tốc độ xử lý tốt và thao tác đơn giản.
- Vì vậy, `collections.deque` là lựa chọn phù hợp để xây dựng hàng đợi thanh toán MoMo theo nguyên tắc FIFO (vào trước, ra trước).