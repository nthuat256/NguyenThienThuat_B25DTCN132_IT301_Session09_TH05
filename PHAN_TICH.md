# PHÂN TÍCH – TIKI ORDER NOTICES CLI

## 1. Input / Output

| Chức năng | Input | Output |
|---|---|---|
| Xem k thông báo mới nhất | Số nguyên dương k | Danh sách tối đa k thông báo, bắt đầu từ head. Nếu k lớn hơn size thì trả tất cả; bảng rỗng trả danh sách rỗng. k sai báo `Số thông báo phải là số nguyên dương`. |
| Thêm thông báo | Nội dung được bỏ khoảng trắng hai đầu | Thêm vào head và trả nội dung đã thêm. Nội dung rỗng hoặc dài hơn 60 ký tự báo `Thông báo phải có từ 1 đến 60 ký tự`. |
| Xem thông báo thứ i | Số thứ tự từ 1 đến size | Trả nội dung ở vị trí i. Sai định dạng hoặc ngoài phạm vi báo `Thứ tự phải từ 1 đến <size>`. |
| Đo thêm đầu | n = 10.000, 20.000, 40.000 | Thời gian thêm n phần tử vào đầu list và NoticeFeed, đơn vị ms. |
| Đo đọc vị trí | n = 2.000, 4.000, 8.000 | Thời gian đọc 200 vị trí rải đều; dữ liệu được dựng trước khi tính giờ. |
| Thoát | Chọn 5 | In lời cảm ơn và kết thúc. |

## 2. Thiết kế và luồng chương trình

- `Node` lưu `value` và con trỏ `next`.
- `NoticeFeed` quản lý `head` và `size`. Không dùng list Python để lưu thông báo.
- `add_first(value)`: tạo node mới trỏ đến head cũ, cập nhật head, tăng size.
- `get(index)`: kiểm tra chỉ số, đi từ head qua đúng index node rồi trả value.
- `push`: loại khoảng trắng đầu/cuối, kiểm tra độ dài 1–60 rồi gọi add_first.
- `latest`: kiểm tra k, duyệt từ head tối đa k node và tạo list kết quả.
- `notice_at`: kiểm tra thứ tự 1..size, sau đó gọi get(i - 1).
- Menu đọc lựa chọn, gọi hàm nghiệp vụ và bắt ValueError để chương trình tiếp tục khi nhập sai.
- Menu đo thời gian có hai lựa chọn: đo thêm đầu hoặc đo đọc vị trí.

## 3. Độ phức tạp Big-O

| Thao tác | Python list | Danh sách liên kết đơn |
|---|---:|---:|
| Thêm vào đầu | O(n) | O(1) |
| Đọc vị trí i | O(1) | O(n) |

**Lý do:** Với list, `insert(0, value)` phải dời các phần tử hiện có sang phải nên tốn O(n). Với linked list, thêm đầu chỉ tạo node và đổi con trỏ head nên O(1). Ngược lại, list truy cập trực tiếp bằng chỉ số O(1), còn linked list phải đi qua từng node từ head đến vị trí i nên O(n).

## 4. Đo thực nghiệm

Bảng kết quả được tạo khi chạy lựa chọn 4 trên máy thực hiện bài. Số liệu phụ thuộc CPU, phiên bản Python và tải hệ thống; không nên lấy số liệu minh họa trong đề làm kết quả máy của mình.

| n | list (ms) | danh sách liên kết (ms) |
|---:|---:|---:|
| 10.000 | … | … |
| 20.000 | … | … |
| 40.000 | … | … |

Khi n gấp đôi, thao tác thêm đầu của list có xu hướng tăng gần 4 lần do tổng số lần dời phần tử tăng theo n²; linked list có xu hướng tăng gần 2 lần vì mỗi lần thêm là O(1), tổng n lần là O(n).

| n | list (ms) | danh sách liên kết (ms) |
|---:|---:|---:|
| 2.000 | … | … |
| 4.000 | … | … |
| 8.000 | … | … |

Đọc 200 vị trí trên list gần như không tăng đáng kể theo n vì mỗi lần truy cập là O(1). Trên linked list, thời gian tăng gần tỷ lệ với n vì mỗi lần đọc phải đi qua các node. Sai khác nhỏ do chi phí đo và tải máy.

## 5. Kết luận cho Tiki

Nếu màn hình thường xuyên thêm thông báo mới nhất ở đầu, danh sách liên kết đơn phù hợp hơn vì thao tác thêm đầu O(1), không phải dời hàng chục nghìn phần tử. Nếu màn hình chủ yếu cho người dùng nhảy trực tiếp đến thông báo thứ i, Python list phù hợp hơn vì đọc theo chỉ số O(1). Với luồng thông báo của Tiki, thao tác thêm mới ở đầu là trọng tâm nên có thể chọn linked list; cần cân nhắc cấu trúc khác hoặc chỉ mục phụ nếu việc truy cập ngẫu nhiên theo thứ tự cũng diễn ra thường xuyên.
