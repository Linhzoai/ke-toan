# Tab 3: Biên bản kiểm kê quỹ

Tab **Biên bản kiểm kê quỹ** dùng để đếm tiền mặt thực tế trong két theo từng tờ tiền mệnh giá Việt Nam (từ `500.000đ` đến `500đ`), so sánh với số dư trên Sổ Quỹ `TK 1111`, và lập phiếu xử lý nếu phát hiện thừa hoặc thiếu tiền.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Cuối tháng (hoặc kiểm tra đột xuất), thủ quỹ mở két sắt ra đếm:
- Có bao nhiêu tờ `500.000đ`, bao nhiêu tờ `200.000đ`, bao nhiêu tờ `100.000đ`...
- Cộng lại tổng tiền mặt thực tế đang cầm trên tay là `25.400.000đ`.
- Nhưng trên phần mềm (Sổ Quỹ) lại ghi tồn `25.500.000đ` → Vậy đang **thiếu `100.000đ`** (hoặc ngược lại **thừa** tiền).

Tab này giúp bạn ghi lại bảng kiểm đếm đó thành **Biên bản kiểm kê chính thức**, lưu tên người kiểm/người chứng kiến, ghi lý do chênh lệch và tự động sinh phiếu điều chỉnh (thu thừa hoặc chi thiếu) nếu cần.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Định kỳ cuối tháng trước khi khóa sổ, hoặc khi bàn giao ca/bàn giao két thủ quỹ.
- **Ai được dùng:** Thủ quỹ, Kế toán, Quản lý có quyền tạo/sửa chứng từ.

---

## 3. Các nút & thao tác từng bước trên màn hình

### Bước 1: Lập biên bản kiểm kê mới
1. Bấm nút **Lập biên bản kiểm kê** ở góc phải.
2. Chọn **Ngày kiểm kê**.
3. Nhập số lượng tờ tiền thực đếm vào từng dòng mệnh giá (`500.000`, `200.000`, `100.000`, `50.000`, `20.000`, `10.000`, `5.000`, `2.000`, `1.000`, `500`).
4. Hệ thống tự nhân và hiển thị **Tổng tiền thực tế** và ước tính **Chênh lệch** so với số dư sổ sách.
5. Chọn nhân sự tham gia: **Thủ quỹ**, **Kế toán**, và nhập **Người chứng kiến** (nếu có).
6. Nếu có chênh lệch thừa/thiếu, nhập **Nguyên nhân chênh lệch**.
7. Bấm lưu → Biên bản mới tạo có trạng thái **Bản nháp**.

### Bước 2: Xác nhận & Xử lý chênh lệch
Trên bảng danh sách biên bản (có thể tìm theo số biên bản hoặc lọc theo trạng thái `Bản nháp` / `Đã xác nhận` / `Đã hủy` và ngày kiểm kê):
- **Xác nhận**: chốt biên bản từ *Bản nháp* sang **Đã xác nhận** (lúc này hệ thống chốt số liệu sổ sách tại thời điểm kiểm kê).
- **Tạo phiếu điều chỉnh** *(khi biên bản đã xác nhận và có chênh lệch khác 0)*: hệ thống tự động tạo ra một **Phiếu Thu / Phiếu Chi nháp** đúng bằng số tiền thừa/thiếu để kế toán kiểm tra và ghi sổ, giúp số sổ sách khớp lại với két thực tế.
- **Hủy biên bản**: nếu lập nhầm, bấm hủy và nhập lý do để chuyển biên bản sang trạng thái **Đã hủy**.

---

## 4. Lưu ý & lỗi thường gặp

- **Nên ghi sổ hết các phiếu nháp trong ngày trước khi lập biên bản kiểm kê** để số dư sổ sách phản ánh chính xác nhất, tránh báo lệch ảo.
- Phiếu xử lý chênh lệch do hệ thống tạo ra ban đầu ở trạng thái **Nháp** — bạn cần vào tab [Phiếu Thu / Chi Tiền mặt](phieu-thu-chi.md) để kiểm tra định khoản (ví dụ `1381` / `3381`) rồi bấm **Ghi sổ**.

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem danh sách), `finance_voucher:create` (lập biên bản, xác nhận, tạo phiếu điều chỉnh), `finance_voucher:update` (hủy biên bản).*
