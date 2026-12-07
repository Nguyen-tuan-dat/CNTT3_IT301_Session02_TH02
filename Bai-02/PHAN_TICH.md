# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem kho | Không có, ta dùng danh sách `books` trong bộ nhớ | In từng sách theo thứ tự kho, có số thứ tự; cuối cùng in tổng số đầu sách, tổng số cuốn và tổng giá trị tồn | Kho rỗng in `Kho sách đang trống.` và tổng bằng 0 |
| 2. Nhập sách | Mã sách; nếu mã đã có thì nhập số lượng. Nếu mã mới thì nhập tên, giá bán, số lượng | Mã đã có: cộng số lượng vào tồn. Mã mới: thêm một dòng vào cuối danh sách | Mã trống: `Mã sách không được để trống`; mã trùng: `Mã sách <MÃ> đã có trong kho`; tên trống: `Tên sách không được để trống`; giá/số lượng không phải số nguyên dương: thông báo tương ứng. Dữ liệu kho không đổi khi có lỗi |
| 3. Bán sách | Mã sách và số lượng bán | Trừ số lượng tồn, in số cuốn còn lại; bán đúng bằng tồn thì còn 0 | Mã không tồn tại: `Mã sách <MÃ> không có trong kho`; số lượng sai: `Số lượng phải là số nguyên dương`; bán quá tồn: `Không đủ sách: còn <n> cuốn`. Tồn không đổi khi lỗi |
| 4. Top 3 | Không có; dùng danh sách `books` | In tối đa 3 sách có tồn cao nhất. Nếu bằng tồn, giữ thứ tự ban đầu | Kho rỗng in `Kho sách đang trống.`; kho có ít hơn 3 sách thì in tất cả |
| Menu | Chuỗi lựa chọn 1–5 | Gọi chức năng tương ứng; lựa chọn 5 in lời chào và kết thúc | Lựa chọn khác: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại |

Các giá trị số được đọc dưới dạng chuỗi và kiểm tra bằng `parse_positive`. Hàm chỉ chấp nhận các chuỗi biểu diễn số nguyên dương; các giá trị `0`, số âm, số thập phân, chữ và chuỗi rỗng đều bị từ chối hết.

## 2. Luồng chương trình

1. Gọi `make_books()` để tạo danh sách kho độc lập từ dữ liệu mẫu.
2. Lặp: in menu, đọc lựa chọn.
3. Nếu chọn 1, gọi `show_books` để in danh sách và tổng kho.
4. Nếu chọn 2, đọc mã. Nếu mã đã tồn tại thì chỉ đọc số lượng và gọi `add_stock`; nếu chưa có thì đọc tên, giá, số lượng và gọi `add_book`.
5. Nếu chọn 3, đọc mã và số lượng, gọi `sell_book`. Chỉ trừ tồn sau khi đã kiểm tra mã, số lượng và tồn kho.
6. Nếu chọn 4, gọi `top_stock(books, 3)` rồi in kết quả.
7. Nếu chọn 5, in `Đã đóng sổ kho. Hẹn gặp lại!` và thoát vòng lặp. Lựa chọn khác in thông báo không hợp lệ và tiếp tục lặp.

Các hàm nghiệp vụ trong `kho_sach.py` không gọi `input()` hoặc `print()`. Chúng trả dữ liệu hoặc phát sinh `ValueError`; phần giao tiếp và hiển thị được thực hiện trong `main.py` rồi.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Không được sắp xếp trực tiếp `books` vì thao tác đó sẽ thay đổi thứ tự lưu trữ ban đầu. Thứ tự kho có ý nghĩa riêng (ví dụ thứ tự nhập sách) và các chức năng xem kho cần giữ nguyên thứ tự đó.

`top_stock` dùng `sorted`, tạo một danh sách mới được sắp xếp theo số lượng tồn giảm dần. Trong Python dùng thuật toán sắp xếp là ổn định, vì vậy các sách có số lượng tồn bằng nhau vẫn giữ thứ tự tương đối ban đầu. Sau đó lấy tối đa `k` phần tử đầu tiên ra.

Với `n` là số đầu sách, danh sách kết quả sắp xếp cần tối đa **O(n) bộ nhớ phụ**. Danh sách kho gốc không bị thay đổi.

## 4. Big-O

| Chức năng / thao tác | Big-O thời gian | Lý do |
|---|---:|---|
| 1. Xem kho và tính tổng | O(n) | Duyệt danh sách để in từng sách và tính tổng số cuốn, tổng giá trị |
| 2. Nhập sách | O(n) | Tìm mã sách bằng duyệt tuyến tính O(n); cộng tồn hoặc thêm cuối danh sách là O(1) |
| 3. Bán sách | O(n) | Tìm mã sách O(n); kiểm tra và cập nhật số lượng là O(1) |
| 4. Top 3 | O(n log n) | Sắp xếp danh sách n sách bằng `sorted`; lấy 3 phần tử đầu là O(1) khi k = 3 |
