# Tab 6: Quỹ TK 1111 & Ngân hàng

Tab **Quỹ TK 1111 & Ngân hàng** giải thích nguyên tắc Quỹ tiền mặt duy nhất của hệ thống và là nơi khai báo danh sách **Tài khoản ngân hàng công ty** để sử dụng ở Trang 3 (Ngân hàng).

---

## 1. Hiểu nhanh về 1 Quỹ Tiền mặt chung (TK 1111)

- Hệ thống áp dụng **1 Quỹ Tiền mặt hợp nhất** gắn với `TK 1111 — Tiền Việt Nam` theo đúng chuẩn Thông tư 99/133 (không tách nhiều két rời rạc).
- Mọi phiếu thu/chi tiền mặt đều chạy vào chung một **Sổ quỹ S07-DN**. Việc tách bạch chi phí hợp lệ thuế hay chi phí không hóa đơn được xử lý tự động qua nhãn *Có HĐ GTGT* và *Chỉ tiêu B4*, vừa đơn giản khi kiểm kê két, vừa đúng chuẩn thuế.

---

## 2. Quản lý danh sách Tài khoản Ngân hàng công ty

1. Bấm **+ Thêm TK Ngân hàng** để khai báo tài khoản mới:
   - Mã viết tắt (VD `VCB-01`, `MB-CTY`), Tên ngân hàng (`Vietcombank`, `MBBank`...), Số tài khoản, Chủ tài khoản, Chi nhánh.
   - Gắn Tài khoản kế toán (mặc định `1121`) và trạng thái đang sử dụng.
2. **Tìm kiếm**: tìm theo mã, số tài khoản, tên ngân hàng hoặc chủ tài khoản.
3. **Sửa / Xóa**: cập nhật thông tin tài khoản ngân hàng hoặc xóa tài khoản chưa phát sinh chứng từ.

---

## 3. Lưu ý & lỗi thường gặp

- Nếu bạn mới vào [Trang 3: Ngân hàng](../03-ngan-hang/README.md) mà thấy thông báo *"Chưa có tài khoản ngân hàng nào"*, hãy vào tab này thêm ít nhất 1 tài khoản ngân hàng trước.
- Với **Số dư đầu kỳ** của từng tài khoản ngân hàng, bạn nhập tại bảng **Số dư đầu kỳ** (chọn dòng `TK 1121` và gắn đúng Tài khoản ngân hàng tương ứng).

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem), `finance_setting:manage` (thêm, sửa, xóa tài khoản ngân hàng).*
