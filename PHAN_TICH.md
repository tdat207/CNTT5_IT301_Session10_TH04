# Phân tích và thiết kế: Quay lại, Tiến tới VnExpress

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (xem bài đang đọc) | không nhập | Đang đọc: MÃ | ban đầu in A100 |
| 2 (mở bài) | mã bài (str) | Đang đọc: MÃ | sai dạng báo Lỗi: Mã bài phải có dạng A và 3 chữ số, mở lại bài đang đọc báo Lỗi: Bạn đang đọc bài MÃ |
| 3 (quay lại) | không nhập | Đang đọc: MÃ | hết bài quay lại báo Lỗi: Không có bài để quay lại |
| 4 (tiến tới) | không nhập | Đang đọc: MÃ | hết bài tiến tới báo Lỗi: Không có bài để tiến tới |
| 5 (xem lịch sử) | chọn 1 hoặc 2 (str) | các mã cách nhau dấu phẩy, bài tới trước đứng trước | rỗng in (trống), chọn sai báo Lựa chọn không hợp lệ. |
| Menu | số 1 đến 6 (str) | chạy đúng chức năng, bấm 6 để thoát | nhập sai báo Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6. |

## 2. Luồng chương trình

Vào chương trình thì tạo sẵn `Reader` đang ở trang chủ `A100`. Sau đó lặp menu 1 đến 6. Chọn chức năng nào thì gọi hàm tương ứng, nhập sai hay hết bài thì bắt `ValueError` in dòng Lỗi rồi quay lại menu chứ không tắt chương trình. Bấm 6 thì in lời cảm ơn rồi thoát.

## 3. Trạng thái sau từng thao tác

| Thao tác | current | back (cũ -> mới) | forward (đáy -> đỉnh) |
|---|---|---|---|
| Ban đầu | A100 | [] | [] |
| go_back() | A100 | [] | [] (báo lỗi) |
| visit("a201") | A201 | [A100] | [] |
| visit("A202") | A202 | [A100, A201] | [] |
| visit("A202") | A202 | [A100, A201] | [] (báo lỗi) |
| go_back() | A201 | [A100] | [A202] |
| go_back() | A100 | [] | [A202, A201] |
| go_forward() | A201 | [A100] | [A202] |
| visit("A305") | A305 | [A100, A201] | [] (xóa sạch forward) |

## 4. deque(maxlen) và Big-O

- Nếu dùng `list` thường và xóa phần tử đầu khi đầy (`pop(0)`), mỗi lần xóa phải dời toàn bộ các phần tử phía sau sang trái tốn O(n), ngoài ra rất dễ cắt nhầm đầu làm mất bài mới đọc thay vì bài cũ nhất.
- Với `deque(maxlen=5)`: khi đã đủ 5 bài mà gọi `append` thêm bài mới vào bên phải, `deque` tự động đẩy bỏ phần tử cũ nhất ở bên trái trong O(1), giữ nguyên bài vừa đọc ở bên phải.
- Big-O các thao tác: `visit`, `go_back`, `go_forward` đều mất O(1); `history` duyệt tối đa số phần tử đang có (với `back` tối đa 5 bài là O(1), với `forward` có k bài là O(k)).
