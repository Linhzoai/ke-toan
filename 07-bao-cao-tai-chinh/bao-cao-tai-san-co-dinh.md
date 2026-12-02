# Tab 5: Tài sản cố định (Sổ, Khấu hao, Đối soát)

Tab **Tài sản cố định** trong trang Báo cáo tài chính là nơi tra cứu, in sổ sách và kiểm tra đối soát toàn bộ máy móc, thiết bị, xe cộ, phần mềm của công ty.

> **Phân biệt nhanh:**
> - Khai báo mới, sửa, điều chỉnh nguyên giá hay thanh lý tài sản → làm ở [Trang 9 → Tài sản cố định](../09-thiet-lap/tai-san-co-dinh.md).
> - Chạy tính khấu hao hàng tháng → làm ở [Trang 5 → Khấu hao TSCĐ](../05-tong-hop-khoa-so/khau-hao-tscd.md).
> - Xem Sổ TSCĐ, Bảng tính khấu hao nhiều tháng và Đối soát số liệu → xem tại tab này!

---

## 1. Cấu trúc 3 tab con bên trong

Bên trong tab này có 3 mục nhỏ:

1. **Sổ TSCĐ**:
   - Liệt kê tất cả Tài sản cố định tính đến ngày kết thúc của bộ lọc (`Đến ngày`).
   - Có thể lọc theo **Nhóm tài sản** và bật/tắt công tắc **Gồm tài sản đã thanh lý**.
   - Bấm vào từng dòng tài sản để mở ngăn kéo **Chi tiết Tài sản cố định** (xem nguyên giá, hao mòn lũy kế, giá trị còn lại, lịch sử điều chỉnh/khấu hao).
   - Nút **Xuất Excel Sổ TSCĐ** tải về file `.xlsx`.
2. **Bảng tính khấu hao**:
   - Hiển thị số tiền khấu hao của từng tài sản qua nhiều tháng liên tiếp (tối đa theo giới hạn tháng quy định của hệ thống; nếu bạn chọn khoảng ngày dài hơn ở đầu trang, hệ thống tự giới hạn lại trong số tháng tối đa tính ngược từ ngày kết thúc).
   - Nút **Xuất Excel Bảng khấu hao** tải về file `.xlsx`.
3. **Đối soát**:
   - Tự động so sánh tổng **Nguyên giá** và **Hao mòn lũy kế** trên Sổ tài sản với số dư Sổ cái `TK 211` (Nguyên giá) và `TK 214` (Hao mòn), giúp kế toán phát hiện ngay nếu có bút toán nhập tay vào `211/214` mà quên khai báo thẻ tài sản.

---

## 2. Lưu ý & lỗi thường gặp

- **Phát hiện lệch khi Đối soát `211 / 214`:** Thường xảy ra khi kế toán mới nhập Số dư đầu kỳ của `TK 211 / 214` nhưng chưa khai báo danh sách từng tài sản tương ứng (hoặc ngược lại). Hãy kiểm tra lại bảng khai báo tài sản và chứng từ Số dư đầu kỳ.

---
*Ghi chú phân quyền kỹ thuật: Cần quyền `finance:read` để xem báo cáo, đối soát và xuất Excel Tài sản cố định.*
