
# Phân tích lỗi: thứ tự gọi khách lên xe

## 1. Chạy tay mã hiện tại

Dữ liệu: app = [("07:05", "V512"), ("07:20", "V430"), ("08:00", "V601")], counter = [("07:05", "V108"), ("07:40", "V220"), ("09:10", "V305")]

| Vòng | app còn lại                                             | counter còn lại                      | Cặp so sánh                                   | result                                   |
| ----- | --------------------------------------------------------- | -------------------------------------- | ----------------------------------------------- | ---------------------------------------- |
| 1     | [("07:05", "V512"), ("07:20", "V430"), ("08:00", "V601")] | [("07:40", "V220"), ("09:10", "V305")] | ("07:05", "V512") <= ("07:05", "V108") -> False | ["V108"]                                 |
| 2     | [("07:20", "V430"), ("08:00", "V601")]                    | [("07:40", "V220"), ("09:10", "V305")] | ("07:05", "V512") <= ("07:40", "V220") -> True  | ["V108", "V512"]                         |
| 3     | [("08:00", "V601")]                                       | [("07:40", "V220"), ("09:10", "V305")] | ("07:20", "V430") <= ("07:40", "V220") -> True  | ["V108", "V512", "V430"]                 |
| 4     | [("08:00", "V601")]                                       | [("09:10", "V305")]                    | ("08:00", "V601") <= ("07:40", "V220") -> False | ["V108", "V512", "V430", "V220"]         |
| 5     | []                                                        | [("09:10", "V305")]                    | ("08:00", "V601") <= ("09:10", "V305") -> True  | ["V108", "V512", "V430", "V220", "V601"] |

Hai vòng for cuối đều duyệt biến app (đã rỗng) nên không thêm gì vào result, kết quả thiếu V305.

## 2. Lỗi cùng giờ đặt

Điều kiện if app[0] <= counter[0] so cả tuple. Khi giờ bằng nhau ("07:05"), Python so tiếp mã vé; vì "V512" > "V108" nên trả về False và chọn V108 trước.
Cách sửa: chỉ so giờ đặt bằng app[i][0] <= counter[j][0].

## 3. Lỗi bỏ sót khách

Vòng for thứ hai viết nhầm thành for time, code in app: (phải là counter) nên V305 bị bỏ lại.
Khi quầy hết vé trước ứng dụng, vé thừa chỉ nằm ở app nên vòng for đầu vẫn lấy đủ, lỗi này không lộ ra.

## 4. Lỗi sửa list vào và cách dùng chỉ số

Dùng pop(0) xóa trực tiếp phần tử gốc nên sau 5 vòng, app còn 0 và counter còn 1 (chính là V305).
Mỗi lần pop(0) trên list dài n phải dịch chuyển n - 1 phần tử còn lại, tốn O(n) bước nên rất chậm.

Cách viết lại bằng hai chỉ số i, j:

i = 0
j = 0
while i < len(app) and j < len(counter):
    if app[i][0] <= counter[j][0]:
        result.append(app[i][1])
        i += 1
    else:
        result.append(counter[j][1])
        j += 1
while i < len(app):
    result.append(app[i][1])
    i += 1
while j < len(counter):
    result.append(counter[j][1])
    j += 1

## 5. Lỗi ứng với bước nào

- B1 (Khởi tạo): thiếu chỉ số i = 0, j = 0.
- B2 (Điều kiện lặp): dùng while app and counter thay vì so chỉ số với len.
- B3 (So sánh): so cả tuple thay vì chỉ so giờ đặt.
- B4 (Dời chỉ số): dùng pop(0) làm hỏng list gốc thay vì tăng i += 1, j += 1.
- B5 (Nối phần còn lại): vòng for thứ hai duyệt nhầm app thay vì counter.

## 6. Số phép so sánh và độ phức tạp

Trên kịch bản mẫu, hàm thực hiện 5 phép so sánh giờ đặt.
Độ phức tạp thời gian: O(n + m) với n = len(app), m = len(counter).

## 7. Nếu đổi quy định cùng giờ

Đổi <= thành < (bỏ dấu =): if app[i][0] < counter[j][0]:

## 8. Bộ dữ liệu thử

| Dữ liệu                                                                                                                  | Kết quả mong đợi                          | Kết quả sau khi sửa                        |
| -------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| Một nguồn rỗng: app = [], counter = [("08:00", "V101"), ("08:30", "V102")]                                              | ["V101", "V102"], len 0 và 2                 | ["V101", "V102"], len 0 và 2                 |
| Cùng giờ ở đầu: app = [("07:00", "V900"), ("07:30", "V901")], counter = [("07:00", "V100"), ("07:15", "V101")]        | ["V900", "V100", "V101", "V901"], len 2 và 2 | ["V900", "V100", "V101", "V901"], len 2 và 2 |
| Quầy còn nhiều vé: app = [("06:30", "V501")], counter = [("07:00", "V201"), ("07:30", "V202"), ("08:00", "V203")]      | ["V501", "V201", "V202", "V203"], len 1 và 3 | ["V501", "V201", "V202", "V203"], len 1 và 3 |
| Ứng dụng còn nhiều vé: app = [("07:00", "V601"), ("07:30", "V602"), ("08:00", "V603")], counter = [("06:45", "V301")] | ["V301", "V601", "V602", "V603"], len 3 và 1 | ["V301", "V601", "V602", "V603"], len 3 và 1 |
