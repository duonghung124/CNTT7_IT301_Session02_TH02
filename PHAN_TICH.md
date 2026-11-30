# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

Kho là list gồm n list con, mỗi list con có cấu trúc `[ma_sach, ten_sach, so_ton, gia_ban]`. Mã và tên là chuỗi, số tồn là số nguyên không âm, giá là số nguyên dương. Mã được chuẩn hóa bằng strip() và upper().

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |

| 1. Xem kho | Không cần nhập thêm | Danh sách theo thứ tự kho, có STT; Tổng: a đầu sách, b cuốn, trị giá c | Kho sách đang trống. (nếu rỗng); tổng bằng 0 |
| 2. Nhập sách | Mã (str); mã cũ: số lượng (str); mã mới: tên, giá, số lượng (str) | Mã cũ: hiện tên, tồn, sau đó Đã cộng thêm sách. Tồn mới: n. Mã mới: Đã thêm sách mới MÃ. Kho có n đầu sách. | Lỗi: Mã sách không được để trống; Lỗi: Tên sách không được để trống; Lỗi: Giá bán phải là số nguyên dương; Lỗi: Số lượng phải là số nguyên dương. Gọi trực tiếp add_book với mã trùng: ValueError("Mã sách MÃ đã có trong kho"). |
| 3. Bán sách | Mã và số lượng bán (str) | Đã bán. TÊN còn n cuốn. Bán hết thì tồn 0, không xóa đầu sách | Lỗi: Mã sách MÃ không có trong kho; Lỗi: Số lượng phải là số nguyên dương; Lỗi: Không đủ sách: còn n cuốn |
| 4. Top 3 | Không cần nhập thêm | Top 3 sách tồn nhiều nhất: danh sách giảm dần theo tồn, giữ thứ tự kho khi bằng nhau | Kho sách đang trống. Nếu kho có ít hơn 3 đầu sách thì hiện toàn bộ số đầu sách |
| 5. Thoát | Lựa chọn "5" | Đã đóng sổ kho. Hẹn gặp lại! | Không có |
| Menu | Chuỗi lựa chọn từ 1 đến 5 | Gọi chức năng tương ứng | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

Số lượng và giá sai gồm 0, -2, 2.5, abc và chuỗi rỗng. Hàm parse_positive chuyển chuỗi hợp lệ thành số nguyên dương; dữ liệu sai phát sinh ValueError. Chỉ thay đổi kho sau khi kiểm tra tất cả điều kiện, nên lỗi không làm thay đổi kho.

## 2. Luồng chương trình

1. Khởi tạo kho bằng make_books() để không thay đổi mẫu ban đầu.
2. In menu, đọc lựa chọn.
3. Nếu chọn 1: duyệt kho, in từng sách; gọi stock_summary để tính tổng số đầu sách, tổng số cuốn và tổng giá trị (cộng số tồn nhân giá của từng sách).
4. Nếu chọn 2: tìm mã bằng find_book. Nếu tìm thấy, hiện tên, tồn, đọc số nhập và gọi add_stock; nếu không, đọc tên, giá, số lượng, gọi add_book để thêm vào cuối kho.
5. Nếu chọn 3: đọc mã và số lượng, gọi sell_book; kiểm tra tồn trước khi trừ.
6. Nếu chọn 4: gọi top_stock(books, 3) và in kết quả.
7. Nếu chọn 5: in lời chào và kết thúc. Nếu chọn sai, in thông báo và quay lại menu.
8. Khi thao tác nhập hoặc bán phát sinh ValueError, main.py bắt lỗi, in tiền tố "Lỗi: " kèm thông báo và tiếp tục vòng lặp.

Các hàm nghiệp vụ trong kho_sach.py nhận tham số và trả kết quả hoặc phát sinh ValueError; không trực tiếp nhập/xuất. main.py chỉ xử lý giao tiếp và điều phối.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Không dùng books.sort() vì hàm này sắp xếp trực tiếp kho, làm thay đổi thứ tự nhập sách và kết quả hiển thị sau đó. Dùng sorted(books, key=lambda book: book[2], reverse=True)[:k]. sorted tạo danh sách mới, sắp xếp ổn định (hai sách có tồn bằng nhau giữ thứ tự ban đầu). Cắt lấy k phần tử đầu, không sửa các list con.

Danh sách sắp xếp chứa n tham chiếu, không phải n bản sao sâu. Bộ nhớ phụ là O(n) (kể cả vùng nhớ phục vụ sắp xếp và danh sách kết quả với k=3). Đổi lại, giữ nguyên kho gốc.

Ví dụ kho mẫu: FB002 và FB004 cùng tồn 25, FB002 đứng trước FB004; FB001 tồn 12 đứng thứ ba.

## 4. Big-O

Gọi n là số đầu sách trong kho; xét trường hợp xấu nhất và coi xử lý một mã, tên hoặc số là O(1).

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| Xem kho | O(n) | Duyệt n sách để in và duyệt n sách để tính tổng; O(n) + O(n) = O(n) |
| Nhập sách | O(n) | Tìm mã tuyến tính; cộng tồn O(1), thêm cuối list O(1) trung bình khấu hao; kiểm tra mã trùng khi thêm mới vẫn O(n) |
| Bán sách | O(n) | Tìm mã tuyến tính, kiểm tra số lượng và trừ tồn O(1) |
| Top 3 | O(n log n) | sorted có thời gian xấu nhất O(n log n), lấy 3 phần tử O(1) |

## 5. Kiểm thử

Chạy python kiem_tra.py để kiểm tra 7 mục. Kho mẫu có 5 đầu sách, 74 cuốn, trị giá 6.867.000đ. Sau chuỗi thao tác mẫu (nhập thêm 6 cuốn Mắt Biếc, thêm 20 cuốn Hai Số Phận, bán 3 cuốn Nhà Giả Kim), kho có 6 đầu sách, 97 cuốn, trị giá 9.990.000đ. Các thao tác lỗi không thay đổi kết quả này.
