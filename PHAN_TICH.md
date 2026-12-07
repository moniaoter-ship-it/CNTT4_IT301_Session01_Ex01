# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
Với 4 đơn điều kiện i < len(orders) - 1 chỉ cho i chạy từ 0 đến 2 vaf Đơn DH1004 ở vị trí 3 không được kiểm tra.

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
# PHÂN TÍCH BÀI TẬP SESSION 01 - EX01
| Lượt | i | checked | Đơn đang xét |
|---|---|---|---|---|
| 1 | 0 | 1 | DH0901 |
| 2 | 1 | 1 | DH0902 |
| 3 | 1 | 1 | DH0902 |
| 4 | 1 | 1 | DH0902 |
| 5 | 1 | 1 | DH0902 |
Từ lượt 2 trowr đi biến i ko thay đổi và luôn bằng 1.
giải thích là đơn DH0902 có trạng thái Đã hủy nên chương trình chạy lệnh continue Lệnh này làm bỏ qua phần còn lại của vòng lặp trong đó có lệnh tăng i.
vì vậy cứ tra mãi mà ko 

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
Dòng lệnh làm vòng lặp bỏ qua lệnh i += 1 là:
continue
Cách sửa là không sử dụng continue trước khi tăng biến i

if orders[i]["status"] != "Đã hủy":
    checked += 1
    if orders[i]["code"] == code:
        return i, checked
i += 1

nhưng cần tăng checked cho cả đơn đã hủy nên phần thân đúng 

checked += 1
if orders[i]["status"] != "Đã hủy":
    if orders[i]["code"] == code:
        return i, checked
i += 1

## 4. Đơn đã hủy có được cộng vào checked không
trong code hiện tại đơn đã hủy không được cộng vào checked.
Vì lệnh continue được chạy trước lệnh checked += 1.
làm ko đúng với yêu cầu vì mỗi đơn được đọc đều phải tính là 1, cả đơn đã hủy.

## 5. Tra mã DH0902 phải trả về gì
Khi tra mã DH0902 kết quả
(None, 3)
Vì DH0902 đã bị hủy nên được coi như ko tồn tại làm hệ thống phải trả về None chứ không được trả về vị trí 1.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Với danh sách có n đơn:
Tốt nhất: 1 bước, khi tìm thấy mã ở đơn đầu tiên.
Xấu nhất: n bước, khi phải kiểm tra hết danh sách mới tìm thấy hoặc  tìm thấy mã.

## 7. Ba bộ dữ liệu thử
| Trường hợp | Dữ liệu đầu vào | Kết quả mong đợi |
|---|---|---|---|---|
| Mã có trong danh sách | DH1002 trong danh sách today | (1, 2) |
| Mã không có trong danh sách | DH9999 trong danh sách today | (None, 4) |
| Danh sách rỗng | [] và mã DH1001 | (None, 0) |
Kiểm tra thêm:
- DH1004: (3, 4)
- DH0903: (2, 3)
- DH0902: (None, 3)
Sau khi sửa, biến i luôn tăng nên vòng lặp sẽ không bị chạy mãi.
