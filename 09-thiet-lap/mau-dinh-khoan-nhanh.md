# Tab 5: Mẫu Định khoản Nhanh

Tab **Mẫu Định khoản Nhanh** là nơi cài đặt các **"Lý do Thu / Chi thường gặp"** để nhân viên xưởng hoặc người không biết kế toán có thể lập phiếu thu/chi chỉ bằng cách chọn tên lý do, không cần nhớ `Nợ TK nào / Có TK nào`.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Thay vì bắt anh quản đốc xưởng nhớ *"Mua phụ kiện công trình không hóa đơn là Nợ 154 / Có 1111"*, kế toán cài sẵn một mẫu tên là **"Chi mua phụ kiện công trình (Tiền mặt)"** gắn sẵn `Nợ 154 / Có 1111` và bật công tắc **Hiện ở Chế độ Xưởng**.
Từ đó trở đi, nhân viên xưởng chỉ cần chọn đúng dòng chữ tiếng Việt quen thuộc đó và nhập số tiền là xong!

---

## 2. Các nút & thao tác trên màn hình

- **Tìm kiếm & Bộ lọc**: tìm theo mã mẫu, tên nghiệp vụ, số hiệu TK Nợ/Có; lọc theo *Loại chứng từ*, *Chế độ (TT99 / TT133)* và *Chế độ Xưởng* (`Hiện ở Chế độ Xưởng` / `Chỉ Chế độ Kế toán`).
- **+ Thêm mẫu định khoản** (hoặc **Sửa / Xóa** mẫu có sẵn):
  - *Mã & Tên nghiệp vụ* (viết thật dễ hiểu cho người dùng cuối)
  - *Loại chứng từ* (`Phiếu thu`, `Phiếu chi`, `Báo Có`, `Ủy nhiệm chi`, `PKT`) & *Chế độ kế toán*
  - *TK Nợ mặc định*, *TK Có mặc định*, *Khoản mục chi phí mặc định*
  - *Mặc định Có HĐ GTGT hay Không HĐ (B4)*
  - *Bắt buộc gắn Công trình?* (nếu bật, người lập phiếu ở Chế độ Xưởng sẽ được nhắc chọn công trình)
  - *Hiện ở Chế độ Xưởng* & *Thứ tự sắp xếp*.

---

## 3. Lưu ý & lỗi thường gặp

- **"Ở Chế độ Xưởng khi tạo Phiếu Thu/Chi không thấy lý do tôi vừa tạo?"**
  Kiểm tra 3 điểm trên mẫu đó: (1) Mẫu có đang ở trạng thái **Đang dùng** (`isActive`) không? (2) Công tắc **Hiện ở Chế độ Xưởng** đã bật chưa? (3) Loại chứng từ của mẫu có khớp với loại phiếu đang lập (`cash_receipt` / `cash_payment`) không?

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem), `finance_setting:manage` (thêm, sửa, xóa mẫu định khoản nhanh).*
