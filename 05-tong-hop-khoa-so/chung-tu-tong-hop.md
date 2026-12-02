# Tab 1: Chứng từ Tổng hợp (PKT) & Giá thành

Tab này lưu trữ các chứng từ kế toán nội bộ không phải phiếu thu/chi tiền (gọi tắt là **PKT — Phiếu kế toán**), đồng thời là nơi bạn mở bảng **Nhập Số dư đầu kỳ** khi mới đưa phần mềm vào sử dụng.

---

## 1. Hiểu nhanh bằng ngôn ngữ đời thường

Ngoài việc thu tiền và chi tiền, doanh nghiệp có rất nhiều nghiệp vụ "chuyển sổ" không có tiền mặt hay chuyển khoản chạy qua vào lúc đó:
- Nhân viên đi công tác mang hóa đơn về **quyết toán hoàn ứng** (trừ vào tiền tạm ứng `141` đã nhận trước đó).
- Bút toán ghi nhận **doanh thu nghiệm thu công trình** (khách chưa trả tiền, ghi tăng nợ `131`).
- Bút toán **tính lương phải trả**, **bù trừ công nợ**, **kết chuyển giá vốn**.
- Chứng từ **Số dư đầu kỳ** (tiền mặt, ngân hàng, công nợ, tài sản còn tồn từ trước khi dùng XTTech).

Tất cả những chứng từ đó được quản lý tại tab này!

---

## 2. Khi nào dùng & Ai được dùng?

- **Khi nào dùng:** Khi mới bắt đầu dùng hệ thống (nhập Số dư đầu kỳ), khi phát sinh nghiệp vụ bù trừ/quyết toán không dùng tiền, hoặc khi kiểm tra giá thành tổng hợp.
- **Ai được dùng:** Kế toán tổng hợp, Kế toán trưởng.

---

## 3. Các nút & thao tác từng bước trên màn hình

### A. Nhập Số dư đầu kỳ
1. Bấm nút **Số dư đầu kỳ** ngay trên thanh công cụ của tab.
2. Chọn **Ngày hiệu lực** (thường là ngày đầu năm tài chính hoặc ngày bắt đầu sử dụng hệ thống).
3. Nhập số dư **Nợ** hoặc **Có** cho từng tài khoản Bảng cân đối (Loại `1, 2, 3, 4` — Tài sản, Nợ phải trả, Vốn chủ sở hữu). Nếu tài khoản có theo dõi chi tiết (ví dụ `131` theo Khách hàng, `331` theo Nhà cung cấp, `1121` theo Ngân hàng, `141` theo Nhân viên, `154` theo Công trình), bạn có thể thêm nhiều dòng để tách riêng từng đối tượng.
4. Kiểm tra dòng tổng ở cuối bảng sao cho **Tổng Dư Nợ = Tổng Dư Có** (chênh lệch = `0`).
5. Bấm lưu → Hệ thống tạo ra chứng từ loại `Số dư đầu kỳ` để làm gốc cho toàn bộ sổ sách.

### B. Tạo & Quản lý Chứng từ Tổng hợp (PKT)
- Bấm **+ Chứng từ Kế toán** ở góc trên bên phải trang để lập bút toán `Chứng từ nghiệp vụ khác` ở *Chế độ Kế toán*.
- **Tìm kiếm & Lọc**: lọc theo loại chứng từ (`Bút toán tổng hợp PKT`, `Bút toán kết chuyển 911 → 4212`, `Chứng từ số dư đầu kỳ`), trạng thái (`Nháp` / `Đã ghi sổ` / `Đã hủy`), tính hợp lệ thuế (`Được trừ thuế` / `Không được trừ B4`) và khoảng ngày.
- **Xuất Excel / Nhập Excel / Xóa hàng loạt**: hỗ trợ nhập/xuất hàng loạt chứng từ PKT giống các trang tiền mặt và ngân hàng.
- Bấm vào từng dòng để **In**, **Ghi sổ**, **Bỏ ghi sổ** (nhập lý do), **Sửa** hoặc **Hủy**.

---

## 4. Lưu ý & lỗi thường gặp

- **Số dư đầu kỳ bị lệch (Tổng Nợ ≠ Tổng Có):** Theo nguyên tắc kế toán kép (*Tổng Tài sản = Tổng Nguồn vốn*), bảng Số dư đầu kỳ bắt buộc phải cân bằng `Nợ = Có`. Nếu đang thiếu một bên, kiểm tra lại vốn chủ sở hữu (`411`) hoặc lợi nhuận chưa phân phối (`421`).
- Nếu chứng từ tổng hợp là **Chi phí không có hóa đơn**, hệ thống vẫn ghi sổ giá thành thực tế của công trình nhưng sẽ đánh dấu loại trừ thuế **B4** tương ứng.

---
*Ghi chú phân quyền kỹ thuật: `finance:read` (xem/xuất), `finance_voucher:create` (tạo/nhập Excel/nhập số dư đầu kỳ), `finance_voucher:post` (ghi sổ), `finance_voucher:unpost` (bỏ ghi sổ), `finance_voucher:delete` (xóa nháp).*
