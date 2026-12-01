# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour` | Chuỗi | Số nguyên chỉ giờ | ... |
| `count_by_hour` | List chuỗi | List 24 ô đếm và số dòng lỗi | ... |
| `peak_hour_message` | List chuỗi | Thông báo giờ cao điểm | ... |
## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Một ngày có 24 giờ, mỗi ô dùng để đếm số đơn của một giờ

| Giờ | Số đơn |
|---|---|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong parse_hour
- Xóa khoảng trắng hai đầu
- Kiểm tra độ dài chuỗi bằng 5
- Kiểm tra dấu hai chấm ở vị trí 2
- Kiểm tra phần giờ và phút là chữ số
- Chuyển giờ và phút sang số nguyên
- Kiểm tra giờ từ 0 đến 23, phút từ 0 đến 59
- Hợp lệ thì trả về giờ, sai thì trả về None
Cần kiểm tra độ dài và định dạng trước để tránh 
lỗi truy cập vị trí và lỗi khi dùng int()

## 4. Mã giả của peak_hour_message
- Gọi hàm count_by_hour
- Khởi tạo peak = 0
- Duyệt 24 ô đếm
- Cập nhật peak khi tìm thấy số đơn lớn hơn
- Kiểm tra trường hợp không có đơn hợp lệ
- Trả về thông báo
Dùng dấu > thay vì >= để giữ lại giờ sớm hơn
khi hai khung giờ có số đơn bằng nhau

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| parse_hour | O(1) | O(1) |
| count_by_hour | O(n) | O(1) |
| peak_hour_message | O(n) | O(1) |

Giả sử độ dài mỗi chuỗi đầu vào được giới hạn.
So với cách lưu tất cả các giờ rồi sắp xếp:
- Thời gian: O(n log n)
- Bộ nhớ phụ: O(n)
- Cách dùng 24 ô đếm tiết kiệm thời gian và bộ nhớ hơn

## 6. Thêm khung giờ vắng nhất
Duyệt 24 ô đếm để tìm giờ có số đơn nhỏ nhất
nhưng lớn hơn 0
Độ phức tạp không thay đổi vì chỉ duyệt thêm 24 ô.
- Thời gian: O(n)
- Bộ nhớ phụ: O(1)