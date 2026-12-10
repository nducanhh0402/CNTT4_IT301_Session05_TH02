# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Tiền gửi (`int`, `1.000.000`–`10.000.000.000`); Lãi suất (`float` 0–20%/năm, tối đa 2 chữ số thập phân -> `rate_bp`) | `Đã lưu: gửi <tiền>, lãi <r>%/năm.` | Tiền sai: `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000`; Lãi suất sai: `Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân` |
| 2 | Số tháng (`int`, `1`–`600`) | `Sau <n> tháng: <tiền>` | Chưa nhập chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`; Số tháng sai: `Lỗi: Số tháng phải là số nguyên từ 1 đến 600` |
| 3 | Số tiền mục tiêu (`int`, `1.000.000`–`10.000.000.000`) | `Cần <k> tháng để đạt <tiền>.` | Chưa nhập chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`; Mục tiêu `<=` tiền gửi: `0` tháng; Lãi tháng = `0`: `Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu`; Cần `> 600` tháng: `Lỗi: Cần hơn 600 tháng để đạt mục tiêu`; Tiền sai: `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000` |
| 4 | Số năm (`int`, `1`–`50`) | Từng dòng `Năm <i>: <tiền>` (`i` từ 1 đến `years`) | Chưa nhập chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`; Số năm sai: `Lỗi: Số năm phải là số nguyên từ 1 đến 50` |
| 5 | Không | `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` rồi thoát | Nhập ngoài `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi quay lại menu |

## 2. Luồng chương trình

1. Khởi tạo `principal = None`, `rate_bp = None`.
2. Lặp: gọi `show_menu()` và đọc lựa chọn `1`–`5`.
3. `1`: nhập tiền gửi và lãi suất, gọi `parse_money` và `parse_rate`; hợp lệ thì lưu `principal`, `rate_bp` và in xác nhận, sai thì bắt `ValueError` và in `Lỗi: ...`.
4. `2`, `3`, `4`: kiểm tra nếu `principal is None` hoặc `rate_bp is None` thì in `Chưa nhập tiền gửi và lãi suất (chức năng 1).` và quay lại menu.
   - `2`: đọc số tháng (`1`–`600`) bằng `read_count`, gọi `balance_after` và in kết quả.
   - `3`: đọc mục tiêu bằng `parse_money`, gọi `months_to_reach` và in kết quả; bắt `ValueError` (gồm lỗi nhập, lãi bằng 0, quá 600 tháng) để in `Lỗi: ...`.
   - `4`: đọc số năm (`1`–`50`) bằng `read_count`, gọi `yearly_table` và in số dư cuối từng năm.
5. `5`: in lời cảm ơn và thoát vòng lặp; lựa chọn khác thì báo không hợp lệ và hỏi lại.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `balance_after` | `months <= 0` -> trả `principal` | Tính `monthly_interest = principal * rate_bp // 120000`, gọi `balance_after(principal + monthly_interest, rate_bp, months - 1)` | `months` giảm 1 sau mỗi lần gọi nên chắc chắn về `0` |
| `months_to_reach` | `principal >= target` -> trả `months`; `months >= 600` -> báo `ValueError`; `monthly_interest == 0` -> báo `ValueError` | Gọi `months_to_reach(principal + monthly_interest, rate_bp, target, months + 1)` | Nếu `monthly_interest == 0` thì dừng ngay ở bước hiện tại; ngược lại `months` tăng dần tới `600` hoặc `principal` tăng dần tới `>= target` |
| `yearly_table` | `years <= 0` -> trả `[]` | Tính `year_end_balance = balance_after(principal, rate_bp, 12)`, nối `[year_end_balance] + yearly_table(year_end_balance, rate_bp, years - 1)` | `years` giảm 1 sau mỗi lần gọi nên chắc chắn về `0` |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

- Hàm `months_to_reach` bắt đầu từ `months = 0` và dừng chậm nhất khi `months == 600`, nên cần tối đa **601 tầng gọi** (ứng với `months` từ `0` đến `600`).
- Giới hạn mặc định của Python là khoảng **1.000 tầng đệ quy**. Chặn ở `600` tháng giúp độ sâu ngăn xếp tối đa là 601, luôn thấp hơn giới hạn 1.000 (vẫn chừa chỗ cho `main()` và các lời gọi xung quanh) nên tránh được lỗi `RecursionError`.
