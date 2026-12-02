# Tab 9: Nhật ký Kiểm toán (Audit Log)

Tab **Nhật ký Kiểm toán** là "hộp đen máy bay" của phân hệ Kế toán: tự động ghi lại không thể xóa sửa mọi thao tác quan trọng hoặc nhạy cảm mà người dùng đã thực hiện trên sổ sách.

---

## 1. Hiểu nhanh hệ thống ghi lại những gì?

Bất kỳ ai thực hiện các hành động nhạy cảm dưới đây đều bị hệ thống lưu vết gồm **Thời điểm**, **Người thực hiện**, **Hành động**, **Đối tượng / ID**, và **Lý do & Chi tiết**:

- **Bỏ ghi sổ chứng từ** *(ai đã mở lại phiếu đã chốt và vì sao?)*
- **Mở khóa kỳ kế toán** *(ai mở khóa tháng đã đóng và lý do gì?)*
- **Khóa cứng nộp tờ khai thuế**
- **Phân quyền tài chính**
- **Đổi tiêu thức phân bổ 627** *(ai đổi tiêu thức tính giá thành giữa năm?)*
- **Khai báo / Sửa / Xóa / Điều chỉnh / Thanh lý / Hủy thanh lý TSCĐ**
- **Chạy khấu hao / Hủy kỳ khấu hao TSCĐ**
- **Xóa hàng loạt** & **Nhập Excel**

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Khi chủ doanh nghiệp hoặc Kế toán trưởng muốn kiểm tra lại lịch sử: *"Tại sao số liệu tháng trước tự dưng thay đổi? Ai đã bỏ ghi sổ phiếu PC-012?"*.
- **Ai được dùng:** Quản trị hệ thống, Kế toán trưởng, Chủ doanh nghiệp có quyền quản trị thiết lập tài chính.

---

## 3. Các nút & thao tác trên màn hình

1. **Tìm kiếm**: gõ từ khóa về lý do, mã chứng từ hoặc kỳ kế toán.
2. **Bộ lọc (FilterDrawer)**: lọc theo **Đối tượng** (`Hóa đơn GTGT`, `Chứng từ`, `Kỳ kế toán`, `Phân quyền & Thiết lập`, `Cấu hình năm tài chính`, `Tài sản cố định`, `Kỳ khấu hao TSCĐ`) và **Hành động** cụ thể.
3. Bấm **Làm mới** để tải các bản ghi mới nhất.

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance_setting:manage` để mở trang Thiết lập và xem Nhật ký Kiểm toán.*
