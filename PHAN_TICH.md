# PHÂN TÍCH BÀI TẬP SESSION 01 - EX01

## 1. Các giá trị của i với danh sách 4 đơn

Với 4 đơn, điều kiện `i < len(orders) - 1` chỉ cho i chạy từ 0 đến 2. Đơn DH1004 ở vị trí 3 không được kiểm tra.

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét |
|---|---|---|---|
| 1 | 0 | 1 | DH0901 |
| 2 | 1 | 1 | DH0902 |
| 3 | 1 | 1 | DH0902 |
| 4 | 1 | 1 | DH0902 |
| 5 | 1 | 1 | DH0902 |

Từ lượt 2 trở đi, i không thay đổi và luôn bằng 1.

Nguyên nhân là đơn DH0902 đã bị hủy nên chương trình chạy lệnh `continue`. Lệnh này bỏ qua phần còn lại của vòng lặp, trong đó có lệnh tăng i. Vì vậy vòng lặp cứ chạy mãi.

## 3. Dòng lệnh bỏ qua i += 1 và cách sửa

Dòng lệnh gây lỗi là `continue`.

Cách sửa:

```python
checked += 1
if orders[i]["status"] != "Đã hủy":
    if orders[i]["code"] == code:
        return i, checked
i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không?

Trong code cũ, đơn đã hủy không được cộng vào checked vì lệnh `continue` chạy trước lệnh `checked += 1`.

Điều này sai yêu cầu vì mỗi đơn được đọc đều phải tính là 1.

## 5. Tra mã DH0902 phải trả về gì?

Kết quả là `(None, 3)` vì DH0902 đã bị hủy nên được coi như không tồn tại, không được trả về vị trí 1.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

- Tốt nhất: 1 bước, khi tìm thấy mã ở đơn đầu tiên.
- Xấu nhất: n bước, khi phải kiểm tra hết danh sách.

## 7. Ba bộ dữ liệu thử

| Trường hợp | Dữ liệu đầu vào | Kết quả mong đợi |
|---|---|---|
| Mã có | DH1002 | (1, 2) |
| Mã không có | DH9999 | (None, 4) |
| Danh sách rỗng | [] và DH1001 | (None, 0) |

Kiểm tra thêm:
- DH1004: `(3, 4)`
- DH0903: `(2, 3)`
- DH0902: `(None, 3)`

Sau khi sửa, biến i luôn tăng nên vòng lặp sẽ không bị chạy mãi.
