Phân tích và thiết kế: dọn danh sách đơn tại chỗ

1. Input / Output
- Hàm : remove_cancelled
Đầu vào (kiểu dữ liệu) : List các tuple (mã, trạng thái)
Trả về khi hợp lệ : Số đơn hủy đã xóa
Trả về trong các bẫy : Không có đơn hủy hoặc list rỗng trả 0; toàn bộ hủy trả n

- Hàm : keep_last
Đầu vào (kiểu dữ liệu) : orders (list), k (int)
Trả về khi hợp lệ : Số đơn cũ đã bỏ
Trả về trong các bẫy : k ≥ n trả 0; k ≤ 0 xóa hết, trả n

- Hàm : cleanup_message
Đầu vào (kiểu dữ liệu) : orders (list), k (int)
Trả về khi hợp lệ : Chuỗi thông báo kết quả dọn đơn
Trả về trong các bẫy : Thông báo đúng số lượng kể cả list rỗng

2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch
- Xóa GF2 làm GF3 dịch sang trái, vòng lặp tăng chỉ số nên bỏ sót GF3
- Xóa GF2 dịch 5 tham chiếu, xóa GF6 dịch 1 tham chiếu
- Tổng: 6 tham chiếu

3. Cách dọn một lượt; chạy tay ví dụ
- Bước: 1 – Giữ GF1
Chỉ số đọc: 0
Chỉ số ghi: 0 -> 1
List: [GF1, GF2, GF3, GF4, GF5, GF6, GF7]

- Bước: 2 – Bỏ qua GF2
Chỉ số đọc: 1
Chỉ số ghi: 1
List: [GF1, GF2, GF3, GF4, GF5, GF6, GF7]

- Bước: 3 – Bỏ qua GF3
Chỉ số đọc: 2
Chỉ số ghi: 1
List: [GF1, GF2, GF3, GF4, GF5, GF6, GF7]

- Bước: 4 – Ghi GF4 vào vị trí 1
Chỉ số đọc: 3
Chỉ số ghi: 1 -> 2
List: [GF1, GF4, GF3, GF4, GF5, GF6, GF7]

- Bước: 5 – Ghi GF5 vào vị trí 2
Chỉ số đọc: 4
Chỉ số ghi: 2 -> 3
List: [GF1, GF4, GF5, GF4, GF5, GF6, GF7]

- Bước: 6 – Bỏ qua GF6
Chỉ số đọc: 5
Chỉ số ghi: 3
List: [GF1, GF4, GF5, GF4, GF5, GF6, GF7]

- Bước: 7 – Ghi GF7 vào vị trí 3
Chỉ số đọc: 6
Chỉ số ghi: 3 -> 4

List: [GF1, GF4, GF5, GF7, GF5, GF6, GF7]
- Xóa đuôi: del orders[4:]
- Kết quả: [GF1, GF4, GF5, GF7]
- Số đơn đã xóa: 7 - 4 = 3
- Chi phí xóa đuôi: 3 tham chiếu, không làm thay đổi Big-O O(n)
- List comprehension tạo list mới nên không sửa tại chỗ; so sánh list mới với list gốc bằng is trả về False

4. keep_last có ghi đè không
- Không, vì ghi từ trái sang phải, vị trí ghi luôn trước vị trí đọc
- Dời k đơn cuối lên đầu rồi xóa đuôi thừa

5. Bộ dữ liệu thử
- Dữ liệu: 7 đơn mẫu, GF2 và GF3 hủy liền nhau
Kết quả mong đợi: Xóa 3 đơn, còn GF1, GF4, GF5, GF7
Kết quả chạy thật: Đúng

- Dữ liệu: Danh sách không có đơn hủy
Kết quả mong đợi: Trả 0, giữ nguyên list
Kết quả chạy thật: Đạt

- Dữ liệu: Toàn bộ đơn đều hủy
Kết quả mong đợi: Xóa hết, trả số đơn ban đầu
Kết quả chạy thật: Đạt

- Dữ liệu: k >= n
Kết quả mong đợi: Trả 0, giữ nguyên list
Kết quả chạy thật: Đạt

- Dữ liệu: k <= 0
Kết quả mong đợi: Xóa hết, trả n
Kết quả chạy thật: Đạt

- Dữ liệu: Kiểm tra sửa tại chỗ bằng is
Kết quả mong đợi: True
Kết quả chạy thật: True

- Dữ liệu: 200.000 đơn, k = 1000
Kết quả mong đợi: Xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn
Kết quả chạy thật: Đúng, đơn đầu GF198500

6. Độ phức tạp
- Cách : Bản cũ
Thời gian : O(n^2)
Bộ nhớ phụ : O(1)

- Cách : remove_cancelled	
Thời gian : O(n)
Bộ nhớ phụ : O(1)

- Cách : keep_last	
Thời gian : O(n), O(1) nếu k >= n
Bộ nhớ phụ : O(1)
		