# Tab 1: Báo Có / Ủy nhiệm chi

Tab này là nơi quản lý toàn bộ chứng từ giao dịch qua tài khoản ngân hàng của doanh nghiệp.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Ngân hàng có 2 loại giấy tờ điện tử cơ bản:
- **Báo Có NH (Thu tiền gửi)**: Khách hàng chuyển khoản trả tiền công trình, hoặc ngân hàng trả lãi tiền gửi → **Tiền trong tài khoản tăng lên**.
- **Ủy nhiệm chi / Báo Nợ (Chi tiền gửi)**: Công ty chuyển khoản trả tiền mua nhôm/kính cho nhà cung cấp, đóng thuế, trả lương nhân viên qua ngân hàng → **Tiền trong tài khoản giảm đi**.

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Hàng ngày khi kiểm tra biến động số dư / sao kê ngân hàng (tiền khách vừa chuyển tới hoặc kế toán vừa làm lệnh chuyển khoản thanh toán).
- **Ai được dùng:** Kế toán thanh toán, Kế toán trưởng, Chủ doanh nghiệp có quyền tạo/sửa/ghi sổ chứng từ.

---

## 3. Các nút & thao tác từng bước trên màn hình

### Bước 1: Tạo giao dịch Báo Có hoặc Ủy nhiệm chi
Bạn có 2 cách mở form tạo phiếu:
- Cách 1: Bấm nút **Báo Có** hoặc **Ủy nhiệm chi** ngay trên thẻ tài khoản ngân hàng ở trên (hệ thống tự điền sẵn tài khoản ngân hàng đó).
- Cách 2: Bấm nút **+ Báo Có NH** hoặc **+ Ủy nhiệm chi** ở thanh công cụ phía trên bảng danh sách chứng từ.

Trong cửa sổ lập chứng từ (mặc định mở ở **Chế độ Kế toán**):
1. Kiểm tra **Loại chứng từ** (`Thu tiền gửi (Báo Có)` hoặc `Chi tiền gửi (UNC / Báo Nợ)`), **Tài khoản ngân hàng**, **Ngày chứng từ / Ngày ghi sổ**.
2. Chọn **Mẫu định khoản nhanh** (nếu có) hoặc tự chọn dòng định khoản (`TK Nợ`, `TK Có`, `Số tiền`, `Công trình`, `Khoản mục chi phí`).
3. Chọn **Đối tượng** (Khách hàng / Nhà cung cấp / Nhân viên) để hệ thống theo dõi đúng công nợ `131` / `331` / `141`.
4. Nếu có hóa đơn GTGT: tích **Có Hóa đơn GTGT**, sang tab **Hóa đơn GTGT** bên trong form để chọn hóa đơn đã nhập (hoặc tải file XML tạo mới ngay tại chỗ) và bấm tạo dòng thuế `1331` / `33311`.
5. Bấm **Lưu nháp** (hoặc **Lưu & Ghi sổ**).

### Bước 2: Tìm kiếm, Lọc, Nhập/Xuất Excel & Ghi sổ
- **Ô tìm kiếm & Bộ lọc**: tìm theo số chứng từ, diễn giải, đối tượng; lọc theo *Loại giao dịch* (`Báo Có NH` / `Ủy nhiệm chi`), *TK Ngân hàng*, *Trạng thái* (`Nháp` / `Đã ghi sổ` / `Đã hủy`), *Hóa đơn GTGT*, *Thuế (B4)* và *Khoảng ngày*.
- **Xuất Excel / Nhập Excel / Xóa hàng loạt**: hoạt động tương tự trang Quỹ tiền mặt — hỗ trợ nhập hàng loạt sao kê/giao dịch từ file `.xlsx` mẫu, kiểm tra lỗi trực tiếp trước khi duyệt thành phiếu Nháp.
- **Chi tiết chứng từ**: bấm vào một dòng bất kỳ để **In chứng từ**, **Sửa**, **Ghi sổ cái**, **Bỏ ghi sổ** (nhập lý do), **Duyệt nội bộ** (nếu không HĐ) hoặc **Hủy phiếu**.

---

## 4. Lưu ý & lỗi thường gặp

- **"Chưa thấy thẻ tài khoản ngân hàng nào để chọn khi lập Ủy nhiệm chi?"**
  Bạn cần vào [Trang 9: Thiết lập → Quỹ TK 1111 & Ngân hàng](../09-thiet-lap/quy-1111-va-ngan-hang.md) để thêm tài khoản ngân hàng của công ty trước.
- **Phí chuyển khoản ngân hàng**: Khi chuyển tiền trả nhà cung cấp mà ngân hàng thu thêm `11.000đ` phí chuyển khoản (có VAT `1.000đ`), bạn có thể thêm dòng định khoản phí ngân hàng (`TK 642...`) ngay trên cùng chứng từ Ủy nhiệm chi hoặc lập riêng 1 phiếu theo giấy báo nợ của ngân hàng.

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem/xuất), `finance_voucher:create` (tạo/nhập Excel), `finance_voucher:update` (sửa/hủy), `finance_voucher:delete` (xóa nháp), `finance_voucher:post` (ghi sổ), `finance_voucher:unpost` (bỏ ghi sổ).*
