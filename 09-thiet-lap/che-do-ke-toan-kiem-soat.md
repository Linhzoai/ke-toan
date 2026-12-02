# Tab 1: Chế độ Kế toán & Kiểm soát

Tab **Chế độ Kế toán & Kiểm soát** là công tắc tổng quan trọng nhất của phân hệ Kế toán: quyết định bộ Thông tư áp dụng, quy tắc kiểm soát nội bộ và ngưỡng cảnh báo thuế tiền mặt.

---

## 1. Hiểu nhanh các lựa chọn trên màn hình

### A. Chế độ Kế toán (TT99 vs TT133)
- **Thông tư 99/2025/TT-BTC (`TT99`)**: Chế độ kế toán Doanh nghiệp vừa & lớn (áp dụng từ 2026) — dùng đầy đủ đầu tài khoản `621`, `622`, `627`, `641`, `642`...
- **Thông tư 133/2016/TT-BTC (`TT133`)**: Chế độ kế toán Doanh nghiệp nhỏ & vừa (SME) — chi phí sản xuất gom qua `154`, chi phí bán hàng/quản lý dùng `6421`, `6422`...

### B. Ngưỡng Thuế & Kiểm soát nội bộ
- **Tháng bắt đầu năm tài chính**: thông thường là `1` (tháng 1 đến tháng 12).
- **Ngưỡng thanh toán không dùng tiền mặt (VNĐ)**: mặc định `5.000.000đ` (5 triệu đồng). Phiếu chi tiền mặt nào đạt hoặc vượt mức này sẽ bị hệ thống bật cảnh báo và đưa vào danh sách loại trừ thuế B4.
- **Công tắc Người lập ≠ Người ghi sổ (Maker–Checker)**:
  - Khi **Bật** (khuyên dùng): người tạo phiếu chỉ được *Lưu nháp*, bắt buộc có một người khác kiểm tra rồi bấm *Ghi sổ cái*.
  - Khi **Tắt**: người có quyền ghi sổ có thể bấm *Lưu & Ghi sổ* ngay lập tức lúc tạo phiếu.
- **Ngưỡng cảnh báo chi không hóa đơn (Mức vừa / Mức lớn)**: mặc định `500.000đ` và `2.000.000đ` để phân cấp cảnh báo kiểm soát nội bộ.
- **Tài khoản mặc định**: `TK Quỹ tiền mặt` (`1111`), `TK Tiền gửi NH` (`1121`), `TK Thuế GTGT đầu vào` (`1331`), `TK Thuế GTGT đầu ra` (`33311`).

### C. Khởi tạo dữ liệu kế toán chuẩn & Số dư đầu kỳ
- **Khởi tạo dữ liệu kế toán chuẩn (Seed)**: bấm nút này khi doanh nghiệp mới thiết lập lần đầu để hệ thống tự nạp sẵn Hệ thống tài khoản chuẩn theo Thông tư đã chọn, Khoản mục chi phí và các Mẫu định khoản nhanh phổ biến.
- **Số dư đầu kỳ**: lối tắt mở nhanh bảng nhập Số dư đầu kỳ (giống nút ở Trang 5).

---

## 2. Lưu ý & lỗi thường gặp

- Nếu bạn không thấy nút Lưu sáng lên, hãy kiểm tra xem tài khoản của bạn có được cấp quyền **Quản lý cài đặt tài chính** (`finance_setting:manage`) hay không.
- Đổi Thông tư (`TT99` ↔ `TT133`) chỉ nên thực hiện ở thời điểm **đầu năm tài chính hoặc lúc mới khởi tạo**, tránh đổi giữa chừng khi đã phát sinh nhiều chứng từ.

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance_setting:manage` để chỉnh sửa cấu hình và khởi tạo dữ liệu mẫu.*
