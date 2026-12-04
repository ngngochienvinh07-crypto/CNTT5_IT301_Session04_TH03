# Phân tích và thiết kế: mã vận đơn J&T

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Kiểm tra mã | Mã vận đơn dạng chuỗi | Mã hợp lệ hoặc sai chữ số kiểm tra | Mã vận đơn phải gồm JT và 10 chữ số |
| Tính mã đầy đủ | 9 chữ số đầu dạng chuỗi | Mã đầy đủ gồm JT và 10 chữ số | Cần đúng 9 chữ số |
| Nhận đơn | Mã và tên người nhận dạng chuỗi | Thêm đơn vào danh sách và báo số đơn | Sai dạng, sai chữ số, mã đã nhận hoặc tên trống |
| Kiểm tra lô mã | Danh sách mã dạng chuỗi | Số mã hợp lệ và danh sách mã sai | Lô rỗng không có mã sai |
| Xem đơn | Danh sách đơn | In số thứ tự, mã và người nhận | Không có |
| Thoát | Lựa chọn menu dạng chuỗi | Báo đóng ca và kết thúc | Lựa chọn ngoài khoảng từ 1 đến 5 |

## 2. Luồng chương trình

Tạo danh sách đơn mẫu rồi lặp menu chính. Đọc lựa chọn và gọi chức năng tương ứng. Bắt lỗi dữ liệu, in thông báo và tiếp tục menu. Chọn thoát thì kết thúc.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| clean | Chuỗi rỗng trả về chuỗi rỗng | Xử lý ký tự đầu rồi gọi lại với phần còn lại | Mỗi lần bỏ đi một ký tự |
| luhn_sum | Chuỗi rỗng có tổng bằng không | Xử lý chữ số cuối rồi đổi trạng thái gấp đôi | Mỗi lần bỏ đi một chữ số |
| invalid_codes | Danh sách rỗng trả về danh sách rỗng | Kiểm tra mã đầu rồi ghép với kết quả phần còn lại | Mỗi lần bỏ đi một mã |

Chạy tay luhn_sum("8402193752", False):

| Tầng | Chữ số | Gấp đôi? | Giá trị cộng |
|---|---|---|---|
| 1 | 2 | Không | 2 |
| 2 | 5 | Có | 1 |
| 3 | 7 | Không | 7 |
| 4 | 3 | Có | 6 |
| 5 | 9 | Không | 9 |
| 6 | 1 | Có | 2 |
| 7 | 2 | Không | 2 |
| 8 | 0 | Có | 0 |
| 9 | 4 | Không | 4 |
| 10 | 8 | Có | 7 |
| Tổng | | | 40 |

## 4. Chi phí chép chuỗi khi cắt text[1:]

Với chuỗi dài n, các lần cắt chép lần lượt n trừ 1, n trừ 2 cho đến 1 ký tự. Tổng số ký tự được chép là n nhân n trừ 1 chia 2. Độ phức tạp là O của n bình phương.
