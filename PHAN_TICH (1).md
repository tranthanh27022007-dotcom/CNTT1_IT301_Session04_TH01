# Phân tích và thiết kế: thẻ thành viên Highlands Coffee

## 1. Input / Output

| Chức năng | Input | Output khi hợp lệ | Trường hợp biên / dữ liệu sai |
|---|---|---|---|
| 1. Xem lịch sử và điểm | Lịch sử `list[int]` trong chương trình | In từng hóa đơn theo thứ tự `n. <tiền>`, sau đó `Điểm: <p> - Hạng: <hạng>` | Lịch sử rỗng: in `Chưa có hóa đơn nào.`, rồi điểm `0` và hạng `Thành viên`. Hóa đơn dưới 10.000đ được 0 điểm; đúng 10.000đ được 1 điểm. |
| 2. Thêm hóa đơn | Chuỗi số tiền từ bàn phím | Hợp lệ nếu là số nguyên từ 1.000 đến 5.000.000; thêm vào cuối lịch sử, in `Đã thêm hóa đơn <tiền>. Điểm mới: <p>.` | Ngoài khoảng hoặc không phải số nguyên: in `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000`; không đổi lịch sử và tiếp tục menu. |
| 3. Đếm hóa đơn lớn | Chuỗi ngưỡng từ bàn phím | Với ngưỡng nguyên dương, đếm hóa đơn `>=` ngưỡng rồi in `Có <k> hóa đơn từ <ngưỡng> trở lên.` | Ngưỡng không phải số nguyên dương: in `Lỗi: Ngưỡng phải là số nguyên dương`; tiếp tục menu. Hóa đơn bằng ngưỡng vẫn được tính. |
| 4. Hóa đơn lớn nhất | Lịch sử `list[int]` | In `Hóa đơn lớn nhất: <tiền>` | Lịch sử rỗng (kết quả hàm là `None`): in `Chưa có hóa đơn nào.` |
| 5. Thoát | Lựa chọn `5` | In `Cảm ơn quý khách. Hẹn gặp lại!` rồi kết thúc | Không áp dụng. |
| Menu sai | Chuỗi lựa chọn | Chấp nhận các lựa chọn `1` đến `5` | Mọi lựa chọn khác, kể cả chữ và chuỗi rỗng: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại. |

Quy tắc điểm: mỗi hóa đơn nhận `số_tiền // 10.000` điểm; tổng điểm là tổng điểm từng hóa đơn. Hạng: dưới 50 là `Thành viên`, từ 50 là `Bạc`, từ 100 là `Vàng`, từ 200 là `Kim cương`.

## 2. Luồng chương trình

1. Tạo lịch sử mẫu bằng `make_bills()`.
2. In menu và đọc lựa chọn.
3. Với lựa chọn 1, in lịch sử, tổng điểm và hạng.
4. Với lựa chọn 2, đọc số tiền, kiểm tra trước khi thêm. Nếu sai, báo lỗi và giữ nguyên lịch sử; nếu đúng, thêm vào cuối và in điểm mới.
5. Với lựa chọn 3, đọc ngưỡng. Chỉ đếm khi ngưỡng là số nguyên dương.
6. Với lựa chọn 4, tìm và in hóa đơn lớn nhất; nếu lịch sử rỗng thì in thông báo rỗng.
7. Với lựa chọn 5, in lời chào tạm biệt và kết thúc. Lựa chọn sai được báo lỗi rồi quay lại bước 2.

Các hàm nghiệp vụ chỉ tính toán hoặc cập nhật danh sách khi dữ liệu hợp lệ; không gọi `input()` hay `print()`. Ba hàm `total_points`, `count_big`, `largest` dùng đệ quy và không làm thay đổi lịch sử.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao chắc chắn dừng |
|---|---|---|---|
| `total_points(bills)` | Danh sách rỗng trả `0`. | Cộng điểm hóa đơn đầu (`bills[0] // 10000`) với kết quả tính trên phần còn lại `bills[1:]`. | Mỗi lời gọi bỏ đi một hóa đơn; danh sách hữu hạn cuối cùng thành rỗng. |
| `count_big(bills, threshold)` | Danh sách rỗng trả `0`. | Cộng `1` nếu hóa đơn đầu `>= threshold` (ngược lại cộng `0`) với số lượng trong phần còn lại. | Mỗi lời gọi bỏ đi một hóa đơn; danh sách hữu hạn cuối cùng thành rỗng. |
| `largest(bills)` | Danh sách rỗng trả `None`. | Tìm kết quả lớn nhất trong phần còn lại, rồi so sánh với hóa đơn đầu và trả số lớn hơn. | Mỗi lời gọi bỏ đi một hóa đơn; danh sách hữu hạn cuối cùng thành rỗng. |

Chuỗi lời gọi và kết quả của `total_points([45000, 120000, 59000])`:

```text
total_points([45000, 120000, 59000])
= 4 + total_points([120000, 59000])
= 4 + 12 + total_points([59000])
= 4 + 12 + 5 + total_points([])
= 4 + 12 + 5 + 0
= 21
```

Khi trả kết quả, các lời gọi quay ngược từ trường hợp cơ sở: `0`, `5`, `17`, rồi `21`.

## 4. Hội viên có 5.000 hóa đơn

Các hàm đệ quy hiện tại sẽ tạo khoảng 5.001 tầng lời gọi cho danh sách 5.000 hóa đơn, vượt quá giới hạn đệ quy mặc định thường vào khoảng 1.000 tầng của Python. Vì vậy, hàm có thể phát sinh `RecursionError` trước khi tính xong. Ngoài ra, mỗi lời gọi dùng lát cắt để lấy phần danh sách còn lại, gây thêm sao chép và tốn thời gian/bộ nhớ. Với lịch sử lớn như vậy, nên dùng cách lặp hoặc một chiến lược xử lý theo khối, nhưng yêu cầu bài tập buộc ba hàm này dùng đệ quy.
