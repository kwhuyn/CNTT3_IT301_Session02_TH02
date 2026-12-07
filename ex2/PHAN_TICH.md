# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | ko có| | |
| 2 | mã sách (str), số lượng (str), tên sách (str), giá bán(str),  |Mã đã có: `Mã đã có: <tên> (tồn <n>).` và `Đã cộng thêm sách. Tồn mới: <m>.`<br>Mã mới: `Đã thêm sách mới <MÃ>. Kho có <k> đầu sách.` | `Lỗi: Mã sách không được để trống`<br>`Lỗi: Tên sách không được để trống`<br>`Lỗi: Giá bán phải là số nguyên dương`<br>`Lỗi: Số lượng phải là số nguyên dương`
| 3 | mã sách (str), sô lượng bán(str, số nguyen duong)| Đã bán. <tên> còn <n> cuốn | `Lỗi: Mã sách <MÃ> không có trong kho`. Bán quá tồn: `Lỗi: Không đủ sách: còn <n> cuốn`, tồn giữ nguyên. Bán đúng bằng số tồn thì còn 0 cuốn. |
| 4 | ko có | Top 3 sách tồn nhiều nhất. Nhiều trước; tồn bằng nhau thì giữ thứ tự trong kho. Thứ tự của kho không được thay đổi sau khi xem top | Kho rỗng: `Kho sách đang trống.` |
| Menu |Lựa chọn chức năng (`str`, từ `"1"` đến `"5"`) | Chạy chức năng 1–4 tương ứng; chọn `5` in `Đã đóng sổ kho. Hẹn gặp lại!` và thoát | Nhập ngoài 1–5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình
- khởi tạo danh sách
- vòng lắp while true
    hiển thị cnang 1-5
    đọc chuỗi cnang 1-5
    phân nhánh bảng bằng match choice
        case 1: xem kho sách
        case 2: nhập sách
        case 3: bán sách
        case 4: top 3 sách tồn nhiều nhất
        case 5: thoát
        case _: lựa chọn k hợp lệ

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ
- Cách thực hiện: Dùng hàm `sorted(books, key=lambda book: -book[2])[:k]`.
- Không làm đổi thứ tự của kho: `sorted()` tạo ra một danh sách mới đã sắp xếp thay vì sắp xếp trực tiếp trên `books` (khác với `books.sort()`), nên thứ tự ban đầu của `books` được giữ nguyên hoàn toàn.
- Giữ thứ tự kho khi tồn bằng nhau: Thuật toán sắp xếp Timsort của Python có tính ổn định (stable). Khi dùng khóa `-book[2]` (sắp xếp tăng dần theo giá trị âm của số tồn, tương đương giảm dần theo số tồn), các đầu sách có cùng số lượng tồn sẽ giữ nguyên thứ tự xuất hiện trước sau trong `books` (ví dụ `FB002` đứng trước `FB004` vì đều tồn 25).
- Bộ nhớ phụ: $O(n)$ (với $n$ là số đầu sách trong kho) do `sorted()` tạo một danh sách mới chứa $n$ tham chiếu đến các đầu sách, sau đó cắt lát lấy tối đa $k$ phần tử.

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
|1 | o(n)| Duyệt qua toàn bộ n đầu sách để in và tính tổng số cuốn, tổng giá trị tồn|
| 2 | O(n) | phải duyệt tuần tự tối đa n đầu sách để ktra mã sách tồn tại hay ch, thao tác cộng dôn|
|3|O(n)|tìm đầu sách theo mã mất o(n), kiểm tra số lg và trừ tồn kho là o(1)|
|4|o(n log n)|sxep toàn bộ n đầu sách sau đó cắt lấy 3 pt đầu|