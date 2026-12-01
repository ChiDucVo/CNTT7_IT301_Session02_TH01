# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không có (dùng danh sách `orders` hiện tại) | Từng đơn dạng `<stt>. <mã> \| <người nhận> \| <quận> \| <tiền>đ` và dòng `Tổng: <n> đơn, thu hộ <tổng>đ` | Danh sách rỗng: `Danh sách đơn đang trống.` |
| 2 | `code` (`str`), `name` (`str`), `district` (`str`), `cod_text` (`str`) | Chuẩn hóa `code` viết hoa, bỏ khoảng trắng; thêm vào cuối và in `Đã thêm đơn <MÃ>. Hiện có <n> đơn.` | Mã trống: `Lỗi: Mã đơn không được để trống`; Trùng mã (kể cả chữ thường): `Lỗi: Mã đơn <MÃ> đã tồn tại`; Người nhận trống: `Lỗi: Người nhận không được để trống`; Quận trống: `Lỗi: Quận không được để trống`; Tiền sai (`-5000`, `12.5`, `abc`): `Lỗi: Tiền thu hộ phải là số nguyên không âm` |
| 3 | `code` (`str`) | Chuẩn hóa `code` (bỏ khoảng trắng, viết hoa) rồi tìm: `Tìm thấy: <đơn> (đã so sánh <k> mã).` | Mã không có (hoặc danh sách rỗng): `Không tìm thấy đơn <MÃ> (đã so sánh <k> mã).` |
| 4 | `district` (`str`) | Đếm không phân biệt hoa thường, bỏ khoảng trắng hai đầu: `Quận <tên> có <k> đơn.` | Quận trống: `Lỗi: Quận không được để trống` |
| Menu | Lựa chọn menu `choice` (`str`) | `"1"`..`"4"` gọi chức năng tương ứng; `"5"` in `Đã lưu ca làm việc. Tạm biệt!` và dừng | Nhập sai (`abc`, `7`, `2.5`, Enter trống): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo `orders = make_orders()` từ dữ liệu mẫu.
2. Lặp vô hạn `while True`:
   - Gọi `show_menu()` in menu 1–5.
   - Đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"` → gọi `show_orders(orders)`.
   - Nếu `choice == "2"` → gọi `add_menu(orders)` (nhập 4 trường, gọi `add_order` trong khối `try...except ValueError`).
   - Nếu `choice == "3"` → gọi `find_menu(orders)` (nhập mã, gọi `find_order`).
   - Nếu `choice == "4"` → gọi `district_menu(orders)` (nhập quận, kiểm tra rỗng, gọi `count_by_district`).
   - Nếu `choice == "5"` → in `Đã lưu ca làm việc. Tạm biệt!` và `break` để kết thúc.
   - Các trường hợp còn lại → in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại đầu vòng lặp.

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | `1` lần (`GH1001`) | `1` lần (trường hợp tốt nhất) |
| Mã ở cuối | `5` lần (`GH1005`) | `n` lần (trường hợp xấu nhất) |
| Mã không có | `5` lần (`GH9999`) | `n` lần (trường hợp xấu nhất; `0` nếu `n = 0`) |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách & tổng tiền thu hộ | `O(n)` | Duyệt qua toàn bộ `n` đơn một lần để in và cộng dồn `total_cod`. |
| 2. Thêm đơn mới | `O(n)` | Phải duyệt qua tối đa `n` đơn để kiểm tra trùng mã; thao tác `append` vào cuối list tốn `O(1)`. |
| 3. Tra cứu đơn theo mã | `O(n)` | Tìm kiếm tuần tự từ đầu đến cuối; tốt nhất `O(1)` (ở đầu), xấu nhất `O(n)` (ở cuối hoặc không có). |
| 4. Đếm đơn theo quận | `O(n)` | Phải duyệt toàn bộ `n` đơn để so sánh tên quận của từng đơn. |
